---
layout: post
image: assets/images/blueprint/toggle/capa-toggles.png
author: matheus
featured: false
published: true
categories: [ blueprint ]
title: Blueprint - Control-Plane e Data-Plane Bidirecional de Feature Toggles
---

Boa parte da complexidade na construção de uma plataforma de feature toggles não está no cadastro ou na persistência das configurações, mas na forma como conseguimos **distribuir um determinado estado entre centenas ou milhares de instâncias de uma aplicação sem criar uma dependência de disponibilidade entre elas e a plataforma que as gerencia**. Imagine, por exemplo, que durante um incidente precisamos desabilitar uma funcionalidade de checkout em todas as instâncias de um serviço. Além de conseguir propagar essa mudança rapidamente, precisamos ter alguma forma de compreender quais instâncias efetivamente a receberam e se foram capazes de aplicá-la.

Neste artigo, vamos explorar a construção de um blueprint baseado na segregação entre **Control Plane e Data Plane**, utilizando streams bidirecionais de gRPC como mecanismo de distribuição e confirmação de estado. A ideia é aproveitar alguns dos conceitos presentes no protocolo xDS do Envoy e adaptar a sua semântica para um sistema de feature toggles. Construí uma implementação de referência em Go, utilizando PostgreSQL como mecanismo de persistência e coordenação entre réplicas, que servirá de base para explorarmos as decisões de arquitetura, os mecanismos de resiliência e os resultados dos experimentos realizados.

<br>

## Propagação de Feature Toggles

Antes de discutirmos a arquitetura, precisamos compreender a natureza da carga que estamos tentando atender. Uma feature toggle pode ser alterada poucas vezes ao dia e consultada milhares de vezes por segundo por uma mesma aplicação. Existe, portanto, uma diferença bastante significativa entre a frequência com que produzimos uma mudança de estado e a frequência com que consumimos esse estado para tomar decisões de negócio.

Uma das estratégias mais simples seria consultar o valor da toggle através de uma API síncrona sempre que a aplicação precisasse avaliá-la. O problema dessa abordagem é que, além de introduzirmos uma latência adicional na operação de negócio, passamos a condicionar a disponibilidade da aplicação à disponibilidade do serviço de toggles. Uma funcionalidade cujo objetivo era justamente nos ajudar a controlar o comportamento de um sistema durante um incidente passa a representar mais uma dependência em seu caminho crítico.

Uma evolução natural seria manter uma cópia das configurações em memória e realizar consultas periódicas (polling) para atualizá-la. Desta forma, o volume de requisições deixa de ser proporcional ao tráfego de negócio e passa a depender da quantidade de instâncias e do intervalo de atualização. Imagine um polling configurado para 30 segundos. Assumindo que as mudanças ocorram de maneira uniforme ao longo do intervalo, uma alteração levaria em média 15 segundos para ser percebida por uma instância, podendo aguardar praticamente os 30 segundos até a próxima consulta, além do tempo de processamento e rede. Diminuir esse intervalo para melhorar a latência significa aumentar a quantidade de consultas realizadas, inclusive quando não existe nenhuma mudança a ser consumida.

A terceira estratégia consiste em inverter essa dinâmica. Ao invés de cada instância consultar o estado repetidamente, mantemos uma conexão com o serviço responsável por gerenciá-lo, através da qual as mudanças são propagadas de forma reativa (push). Conseguimos preservar a avaliação local das toggles e reduzir o atraso de propagação, mas precisamos lidar com o ciclo de vida de milhares de conexões, falhas de comunicação, consumidores lentos e diferenças entre o estado desejado e o estado efetivamente aplicado em cada instância.

| Característica | Consulta síncrona | Polling | Push reativo |
|---|---|---|---|
| Rede no caminho crítico | Sim | Não | Não |
| Atraso de atualização em condições normais | Latência da consulta | Até um intervalo, mais a latência da consulta | Latência de propagação |
| Carga de distribuição | Proporcional às avaliações | Proporcional aos clientes e à frequência de consulta | Proporcional às mudanças e ao número de clientes |
| Indisponibilidade do serviço de toggles | Falha na consulta ou uso de valor padrão | Último estado conhecido | Último estado conhecido |
| Estado de distribuição no servidor | Não exige sessões persistentes | Não exige sessões persistentes | Conexões e sessões |

<br>

A abordagem que utilizaremos neste blueprint é uma combinação entre push e pull. O push será nosso mecanismo primário de distribuição, enquanto os mecanismos periódicos de sincronização servirão para recompor o estado quando uma mudança deixar de ser propagada pelo fluxo convencional.

<br>

### Near Real-Time e Consistência Eventual

É importante estabelecer o que estamos chamando de propagação near real-time. Em condições normais, esperamos que uma alteração seja distribuída em uma ordem de grandeza de milissegundos. Essa latência contempla a requisição de escrita, o commit da transação, a notificação das réplicas, a leitura do novo estado, a construção da mensagem e o seu envio e aplicação no data plane.

Caso o fluxo reativo falhe, temos duas oportunidades adicionais de convergência: o próximo ciclo de envio periódico do servidor (`PUSH_INTERVAL`) ou o próximo ciclo de consulta do cliente (`PULL_INTERVAL`). Ambos dependem da capacidade de comunicação entre os componentes e da disponibilidade do banco. Uma instância desconectada, por sua vez, precisará restabelecer a conexão para receber o estado atual.

Estamos trabalhando com um **modelo de consistência eventual entre os data planes**, e não com uma operação distribuída que garante a ativação simultânea de uma configuração. Durante uma janela de propagação, duas instâncias podem avaliar a mesma toggle de formas diferentes. Os intervalos de sincronização são parâmetros para reduzir essa janela em cenários de falha, não garantias de um limite absoluto de defasagem.

Outro ponto importante é que estamos distribuindo estado, e não um histórico de eventos. Se uma configuração transitar pelas revisões 1, 2 e 3, interessa-nos que os consumidores convirjam para o estado representado pela revisão 3, ainda que não tenham observado a revisão 2. Essa premissa também pode ser útil na distribuição de rotas, limites de rate limiting e políticas que possuam características semelhantes. Para operações em que cada transição possui significado próprio, como eventos de pedidos ou pagamentos, precisamos de mecanismos de [mensageria e streaming](/mensageria-eventos-streaming/) com outras garantias de entrega e retenção.

<br>

## Control Plane e Data Plane

A segregação entre control plane e data plane é um conceito bastante difundido no contexto de redes, Kubernetes e [service meshes](/service-mesh/). Podemos interpretar o control plane como o componente responsável por gerenciar o estado desejado de um sistema, enquanto o data plane executa suas operações utilizando as configurações disponibilizadas por ele.

```mermaid
flowchart LR
    OP([Operador, Frontend ou Pipeline]) -->|REST| CP[Control plane<br/>estado desejado]
    CP <-->|stream gRPC| DP1[Data plane 1<br/>cópia em memória]
    CP <-->|stream gRPC| DP2[Data plane 2<br/>cópia em memória]
    CP <-->|stream gRPC| DPN[Data plane N<br/>cópia em memória]
```

No nosso cenário, **o control plane concentra as operações de cadastro, alteração, persistência e distribuição das toggles**. **Cada data plane mantém uma representação local das configurações de que necessita**, e as avaliações realizadas durante o processamento de uma requisição de negócio são feitas diretamente sobre essa representação.

Isso nos permite estabelecer requisitos não funcionais distintos para os dois planos. **O control plane precisa preservar a consistência das operações de gerenciamento e escalar de acordo com a quantidade de conexões e mudanças distribuídas**. O data plane, por outro lado, **precisa priorizar disponibilidade e latência de avaliação, independentemente do volume de requisições direcionadas ao control plane**.

Uma propriedade arquitetural interessante desse desenho é o conceito de **Static Stability**, descrito pela AWS na Builders' Library. **Se perdermos a capacidade de gerenciar ou distribuir configurações, os componentes que já possuem uma cópia válida conseguem continuar operando com o último estado conhecido.** Estamos deliberadamente **aceitando uma degradação na capacidade de alterar o comportamento do sistema para preservar sua capacidade de atender tráfego.**

Essa propriedade possui uma restrição importante na implementação atual: o estado local é volátil. Se um data plane reiniciar durante uma indisponibilidade do control plane, ele não terá acesso às configurações anteriormente recebidas. Voltaremos a essa limitação ao discutir resiliência.

<br>

### Componentes da Arquitetura

Podemos ter múltiplas réplicas do control plane atendendo tanto operações administrativas via REST quanto conexões de longa duração via gRPC. Os clientes se conectam a uma dessas réplicas e assinam um namespace, que funciona como unidade lógica de organização e distribuição das toggles. As réplicas não precisam estabelecer conexões entre si: o PostgreSQL é responsável pela persistência e pela sinalização das alterações entre elas.

```mermaid
flowchart TB
    OP([Operador]) -->|navegador| FE[Frontend]
    FE -->|REST| CP1
    FE -->|REST| CP2
    subgraph control[Control plane]
        CP1[Réplica 1]
        CP2[Réplica 2]
    end
    DB[(PostgreSQL)]
    CP1 -->|escrita e NOTIFY| DB
    CP2 -->|escrita e NOTIFY| DB
    DB -.->|LISTEN| CP1
    DB -.->|LISTEN| CP2
    subgraph data[Data planes]
        A[checkout-00]
        B[checkout-01]
        P[payments-00]
    end
    CP1 <-->|stream gRPC| A
    CP2 <-->|stream gRPC| B
    CP2 <-->|stream gRPC| P
```

Internamente, cada réplica é composta por quatro componentes:

```mermaid
flowchart LR
    REST[API REST] -->|grava| STORE[Store]
    STORE -->|namespace mudou| Control-Plane[Control Plane<br/>um tópico por namespace]
    Control-Plane -->|lê o estado atual| STORE
    Control-Plane -->|snapshot pendente| S1[Sessão 1]
    Control-Plane -->|snapshot pendente| SN[Sessão N]
    S1 --> G[Servidor gRPC]
    SN --> G
    G -->|ACK e NACK| S1
```

- **API REST:** interface administrativa responsável pela validação e persistência das operações sobre namespaces e toggles.
- **Store:** abstração de armazenamento que também expõe um mecanismo de notificação de mudanças.
- **Control Plane:** componente responsável por gerenciar os tópicos por namespace, agrupar as demandas de leitura e disponibilizar o estado para as sessões conectadas.
- **Servidor gRPC:** interface responsável pelo ciclo de vida das sessões e pela comunicação bidirecional com os data planes.

Uma decisão que tomei na implementação foi não acoplar a API REST diretamente ao Control Plane. Tanto uma escrita realizada na própria réplica quanto uma escrita realizada em outra instância passam pelo mesmo mecanismo de notificação do store. Desta forma, o fluxo responsável pela distribuição não precisa conhecer a origem da alteração, o que simplifica a evolução da arquitetura de uma instalação local para uma topologia com múltiplas réplicas.

<br>

## Modelagem de Estado e Coordenação entre Réplicas

### Versionamento por Namespace

Para conseguirmos identificar se um data plane está atualizado, precisamos de uma representação do estado que possa ser comparada entre produtor e consumidor. Neste blueprint, cada namespace possui um contador incremental denominado `revision`. Toda operação que altera seu estado, inclusive a remoção de uma toggle, incrementa a revisão na mesma transação em que a mudança é persistida. Cada toggle também armazena a revisão na qual foi modificada.

```mermaid
erDiagram
    NAMESPACES ||--o{ TOGGLES : contem
    NAMESPACES {
        text name PK
        bigint revision
    }
    TOGGLES {
        text namespace PK, FK
        text key PK
        text type
        json value
        text description
        bigint revision
        timestamptz updated_at
    }
```

Com essa modelagem, o control plane consegue identificar clientes defasados comparando a revisão desejada com a última revisão confirmada por eles. Também conseguimos calcular as diferenças entre dois snapshots, utilizando as revisões individuais das toggles para identificar alterações e comparando as chaves para identificar remoções.

Um detalhe importante é que não basta gerar identificadores incrementais: precisamos garantir que a ordem em que as revisões se tornam visíveis seja coerente com a ordem das alterações persistidas. Imagine duas transações concorrentes que obtêm as revisões 7 e 8 de uma sequence. Caso a transação 8 realize seu commit primeiro, um consumidor pode observar a revisão 8 sem ter acesso à alteração representada pela revisão 7. A conclusão posterior dessa transação comprometeria a interpretação da revisão como representação do estado já observado.

Para resolver esse problema, utilizo o próprio registro do namespace como unidade de serialização das escritas:

```sql
INSERT INTO namespaces (name, revision) VALUES ($1, 1)
ON CONFLICT (name) DO UPDATE SET revision = namespaces.revision + 1
RETURNING revision
```

O `INSERT ... ON CONFLICT DO UPDATE` adquire um lock sobre o registro durante a transação. Desta forma, outra escrita concorrente no mesmo namespace precisa aguardar sua conclusão antes de incrementar a revisão. Se uma transação sofrer rollback, o incremento também será revertido.

O trade-off está na capacidade de escrita concorrente dentro de um mesmo namespace. Ao invés de tentarmos eliminar qualquer tipo de contenção, estamos explorando uma característica do domínio: o volume de alterações das toggles tende a ser pequeno em relação ao volume de leituras. Namespaces diferentes não precisam disputar o mesmo lock de linha, embora continuem compartilhando os recursos do banco. A leitura do snapshot, por sua vez, precisa observar as toggles e a revisão de maneira consistente para que o contrato de versionamento seja preservado.

### Distribuição de Mudanças com PostgreSQL LISTEN/NOTIFY

Imagine que um operador altere uma toggle através da réplica A do control plane, enquanto parte dos data planes esteja conectada à réplica B. Persistir a alteração corretamente resolve apenas parte do problema. Precisamos sinalizar à réplica B que o estado do namespace mudou e que os clientes sob sua responsabilidade precisam ser atualizados.

Uma alternativa seria introduzir um broker, como Redis Pub/Sub, NATS ou Kafka, para distribuir essas notificações. Embora seja uma estratégia válida, uma implementação que grave no banco e publique diretamente no broker passa a lidar com o problema de **Dual Write**. Uma falha entre as duas operações pode fazer com que a alteração seja persistida sem que sua notificação seja publicada. Poderíamos tratar isso com mecanismos como Transactional Outbox, mas estaríamos introduzindo uma complexidade operacional que, para a natureza da carga deste blueprint, pode ser evitada.

O PostgreSQL possui um mecanismo nativo de sinalização entre sessões denominado `LISTEN/NOTIFY`. As notificações emitidas dentro de uma transação são entregues somente após seu commit. Podemos, portanto, incrementar a revisão, persistir a alteração e registrar a notificação dentro da mesma unidade transacional:

```go
err := tx.QueryRow(ctx, `
    INSERT INTO namespaces (name, revision) VALUES ($1, 1)
    ON CONFLICT (name) DO UPDATE SET revision = namespaces.revision + 1
    RETURNING revision`, namespace).Scan(&revision)
// ... grava a toggle com a nova revisão ...
_, err = tx.Exec(ctx, `SELECT pg_notify($1, $2)`, channel, namespace)
```

O payload da notificação contém apenas o nome do namespace. Cada réplica que estiver escutando o canal relê o estado desejado no banco e o distribui para seus clientes. Não utilizamos o `NOTIFY` como armazenamento de eventos, mas como um mecanismo de sinalização de que existe um estado potencialmente diferente a ser consultado.

Do lado de quem escuta, cada réplica mantém uma conexão dedicada e repassa o nome do namespace ao Control Plane, representado aqui pela função `fn`:

```go
if _, err := conn.Exec(ctx, `LISTEN `+channel); err != nil {
    return err
}
fn("") // sem LISTEN, avisos podem ter sido perdidos: relê todos os tópicos
for {
    n, err := conn.WaitForNotification(ctx)
    if err != nil {
        return err // quem chamou reconecta após 1 s
    }
    fn(n.Payload)
}
```

```mermaid
flowchart TB
    admin["Frontend / API REST"]

    subgraph cp["Control plane"]
        cp1["Réplica 1"]
        cp2["Réplica 2"]
    end

    subgraph pg["Postgres"]
        db[("Tabelas<br/>namespaces e toggles")]
        ch{{"toggle_changes"}}
    end

    subgraph dp["Data planes"]
        dpa["checkout-a"]
        dpb["checkout-b"]
    end

    admin -->|"1. altera a flag"| cp1
    cp1 -->|"2. grava a flag e chama pg_notify<br/>na mesma transação"| db
    db -->|"3. COMMIT libera o aviso"| ch
    ch -.->|"4. NOTIFY: checkout"| cp1
    ch -.->|"4. NOTIFY: checkout"| cp2
    cp1 <-->|"5. relê o snapshot"| db
    cp2 <-->|"5. relê o snapshot"| db
    cp1 ==>|"6. stream gRPC"| dpa
    cp2 ==>|"6. stream gRPC"| dpb
```

Existem algumas restrições relevantes nessa escolha. O PostgreSQL não mantém um histórico de notificações para consumidores desconectados, razão pela qual uma réplica precisa reler seus namespaces ativos quando restabelece a sessão de `LISTEN`. Além disso, transações que utilizam `NOTIFY` disputam um lock global durante o commit, uma característica explorada no artigo da Recall.ai listado nas referências. Embora nossa serialização por namespace ocorra em registros distintos, a etapa de notificação pode introduzir contenção global entre essas transações. Por fim, o `LISTEN` exige uma conexão dedicada à sessão, não sendo compatível com o modo de transaction pooling do PgBouncer.

#### Sequência de um update de flag

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant CP1 as Control plane 1
    participant PG as Postgres
    participant CP2 as Control plane 2
    participant DPA as Data plane A
    participant DPB as Data plane B

    Note over CP1,CP2: Cada réplica mantém uma conexão dedicada com LISTEN toggle_changes

    U->>CP1: Altera a flag (REST)
    rect rgba(120, 160, 220, 0.15)
        Note over CP1,PG: Transação única
        CP1->>PG: Incrementa a revisão do namespace
        CP1->>PG: Grava a flag
        CP1->>PG: pg_notify(toggle_changes, checkout)
        CP1->>PG: COMMIT
    end
    CP1-->>U: Alteração confirmada

    par Réplica 1
        PG-->>CP1: Aviso: checkout mudou
        CP1->>PG: Lê o snapshot atual
        PG-->>CP1: Flags e revisão
        CP1->>DPA: Envia o snapshot (gRPC)
        DPA-->>CP1: ACK da revisão
    and Réplica 2
        PG-->>CP2: Aviso: checkout mudou
        CP2->>PG: Lê o snapshot atual
        PG-->>CP2: Flags e revisão
        CP2->>DPB: Envia o snapshot (gRPC)
        DPB-->>CP2: ACK da revisão
    end

    Note over CP1,DPB: Se um aviso se perder, a releitura na reconexão e o reenvio periódico corrigem o estado
```

<br>

A escolha pelo PostgreSQL não deve ser interpretada como uma recomendação genérica para implementar sistemas de mensageria sobre bancos relacionais. Ela está diretamente relacionada ao baixo volume esperado de escritas e à possibilidade de recuperar o estado através de uma nova leitura. Se uma notificação for perdida, ainda temos mecanismos de reconciliação que exploraremos adiante.



<br>

## Protocolo de Distribuição Bidirecional com gRPC

### Referência Conceitual: xDS do Envoy

O xDS do Envoy é um conjunto de APIs de descoberta que permite a um control plane distribuir dinamicamente configurações de listeners, rotas, clusters e endpoints. Existe uma semelhança bastante interessante entre o problema resolvido por ele e o problema que estamos discutindo: **uma população de instâncias precisa receber atualizações de configuração sem interromper a operação que realiza no data plane.**

No xDS, podemos trabalhar com a distribuição do estado completo (*State of the World*) ou com uma representação incremental das alterações (*Delta xDS*), utilizando streams separados por tipo de recurso ou um stream agregado (ADS). Também existe uma semântica de confirmação e rejeição das configurações, que permite ao servidor compreender se determinado recurso foi aceito pelo consumidor.

**Utilizei esses conceitos como referência para desenhar um protocolo mais restrito ao domínio das feature toggles**. Não estamos implementando um servidor xDS compatível com Envoy, mas reaproveitando parte de sua lógica de distribuição e confirmação de estado.

| Conceito no xDS | Neste blueprint |
|---|---|
| `DiscoveryRequest` com os recursos desejados | `Subscribe` com um namespace |
| State of the World e incremental, em variantes separadas | `Snapshot` e `Delta` no mesmo stream |
| `version_info` | Revisão do namespace |
| `response_nonce` associa a confirmação à resposta | A própria revisão identifica a mensagem |
| ACK | `Ack(revisão)` |
| NACK com `error_detail` | `Nack(revisão, motivo)` |
| `removed_resources` | `removed_keys` no delta |
| Sem equivalente direto | `Pull`, para pedir o estado completo a qualquer momento |
| `initial_resource_versions` ao reconectar | Não há: toda reconexão recebe o estado completo |

Uma simplificação importante é que cada stream assina exatamente um namespace, sem alterar sua assinatura durante a sessão. Utilizamos a revisão como referência da confirmação, em vez de um nonce específico por resposta. Isso reduz a complexidade do protocolo, mas também limita sua capacidade de correlacionar envios distintos que carreguem a mesma revisão, algo que precisaria ser revisto caso evoluíssemos a semântica de confirmações.

### Contrato do Protocolo

```protobuf
service ToggleDiscoveryService {
  rpc StreamToggles(stream StreamTogglesRequest) returns (stream StreamTogglesResponse);
}
message StreamTogglesRequest {
  oneof message {
    Subscribe subscribe = 1;
    Ack ack = 2;
    Nack nack = 3;
    Pull pull = 4;
  }
}
message StreamTogglesResponse {
  string namespace = 1;
  oneof message {
    Snapshot snapshot = 2;
    Delta delta = 3;
  }
}
```

O RPC `StreamToggles` permite que cliente e servidor troquem mensagens de maneira independente dentro de uma mesma conexão. O servidor não precisa aguardar uma requisição a cada alteração, e o cliente pode informar o resultado de uma aplicação ou solicitar uma sincronização sem estabelecer outra conexão.

No servidor, uma goroutine trata as mensagens recebidas enquanto o loop principal realiza os envios. Com essa separação, um `Send` bloqueado pelo controle de fluxo não impede a leitura das confirmações:

```go
acks := make(chan error, 1)
go func() { acks <- s.receive(ctx, session, log, incoming, recvErr) }()

for {
    select {
    case <-s.Control Plane.Done():
        return errShutdown
    case err := <-acks:
        return err
    case <-session.Ready():
        push, ok := session.Take() // decide entre snapshot, delta ou nada
        if !ok {
            continue
        }
        if err := stream.Send(encode(push)); err != nil {
            return err
        }
    }
}
```

| Direção | Mensagem | Significado |
|---|---|---|
| Cliente para servidor | `Subscribe` | "Quero este namespace", sempre a primeira mensagem |
| Cliente para servidor | `Ack` | "Meu estado corresponde a esta revisão" |
| Cliente para servidor | `Nack` | "Recusei esta revisão e mantive a anterior" |
| Cliente para servidor | `Pull` | "Envie o estado completo e atual" |
| Servidor para cliente | `Snapshot` | Estado completo, que substitui tudo |
| Servidor para cliente | `Delta` | Mudanças de uma revisão para outra |

<br>

Um stream unidirecional do servidor para o cliente seria suficiente se o nosso único objetivo fosse entregar valores. A bidirecionalidade passa a ser interessante quando precisamos distinguir uma configuração persistida de uma configuração efetivamente aplicada. Imagine que desabilitamos uma funcionalidade durante um incidente. Receber um HTTP 200 da API administrativa não nos permite concluir que todas as instâncias pararam de executá-la.

Através dos ACKs e NACKs, conseguimos expor a revisão confirmada por cada cliente e identificar divergências entre o estado desejado e o estado aplicado. A implementação possui um endpoint que exemplifica essa consulta:

```bash
curl localhost:8081/v1/namespaces/checkout/clients
```

```json
{
  "namespace": "checkout",
  "revision": 5,
  "clients": [
    { "client_id": "checkout-a", "replica_id": "control-plane-1", "acked_revision": 5, "status": "IN_SYNC" },
    { "client_id": "checkout-b", "replica_id": "control-plane-2", "acked_revision": 5, "status": "IN_SYNC" }
  ]
}
```

> Resposta da prova de conceito, com alguns campos omitidos.

O status `IN_SYNC` indica que a revisão confirmada pelo cliente corresponde à revisão desejada apresentada pela API. A interpretação dessa informação depende também da capacidade de identificar sessões ativas; um ACK anterior, por si só, não comprova que a instância continua conectada ou sequer disponível.

### Snapshot Inicial e Reconexão

```mermaid
sequenceDiagram
    participant DP as Data plane
    participant G as Servidor gRPC
    participant H as Control Plane
    participant DB as Store
    DP->>G: Subscribe(checkout, checkout-a)
    G->>H: registra a sessão
    H->>H: acorda o tópico
    H->>DB: lê o snapshot
    DB-->>H: revisão 5 e toggles
    H-->>G: snapshot pendente
    G->>DP: Snapshot INITIAL, revisão 5
    DP->>DP: substitui o estado local
    DP->>G: Ack(5)
```

Ao iniciar um stream, o data plane envia um `Subscribe` contendo o namespace e seu identificador. O servidor registra a sessão no Control Plane e disponibiliza um snapshot completo das configurações daquele namespace, incluindo sua revisão. O cliente valida o conteúdo, substitui seu estado local e confirma a revisão recebida.

Existe uma condição de corrida que precisamos evitar nesse processo. Se realizarmos a leitura do snapshot antes de registrar o cliente como interessado nas alterações do namespace, uma escrita pode ocorrer entre essas duas operações. A alteração não estará presente no snapshot lido e sua notificação poderá não alcançar aquela sessão. Por isso, registramos a sessão antes de disparar a leitura, permitindo que alterações concorrentes sejam contempladas pela própria consulta ou por uma nova sinalização pendente.

Um namespace ainda não cadastrado é representado por um snapshot vazio na revisão 0. Essa decisão permite que uma aplicação seja implantada antes que suas primeiras toggles sejam registradas.

Utilizamos a mesma estratégia durante reconexões. Ao invés de solicitar um histórico das mudanças ocorridas durante a ausência do cliente, o servidor disponibiliza novamente o estado completo. Existe um custo adicional de banda se compararmos com uma sincronização incremental, mas eliminamos a necessidade de manter um histórico de revisões ou confiar no estado informado por uma sessão anterior.

### Propagação Incremental


```mermaid
sequenceDiagram
    actor OP as Operador
    participant R1 as Réplica 1
    participant PG as PostgreSQL
    participant R2 as Réplica 2
    participant A as checkout-a
    participant B as checkout-b
    OP->>R1: PUT new-cart = false
    R1->>PG: BEGIN, revisão 6 para 7, UPDATE, pg_notify
    R1->>PG: COMMIT
    R1-->>OP: 200
    par Réplica 1
        PG-->>R1: NOTIFY checkout
        R1->>PG: lê o snapshot
        R1->>A: Delta de 6 para 7
        A->>R1: Ack(7)
    and Réplica 2
        PG-->>R2: NOTIFY checkout
        R2->>PG: lê o snapshot
        R2->>B: Delta de 6 para 7
        B->>R2: Ack(7)
    end
```

No fluxo convencional de uma alteração, as réplicas recebem a notificação do PostgreSQL, consultam o snapshot atualizado e calculam as diferenças necessárias para suas sessões. O delta representa a transição entre duas revisões e contém somente as toggles alteradas ou removidas.

![Delta](/assets/images/blueprint/toggle/toggle-delta.png)

O cálculo compara a revisão de cada toggle nos dois snapshots. As chaves que restam em `prev` ao final existiam apenas no estado anterior e, portanto, foram removidas:

```go
prev := make(map[string]int64, len(old.Toggles))
for _, t := range old.Toggles {
    prev[t.Key] = t.Revision
}
for _, t := range new.Toggles {
    if rev, ok := prev[t.Key]; !ok || rev != t.Revision {
        upserted = append(upserted, t)
    }
    delete(prev, t.Key)
}
```

Em um namespace com 50 toggles booleanas, observei mensagens de aproximadamente 70 bytes para uma alteração individual, em comparação com cerca de 2,4 KB de um snapshot completo. Essa redução se torna relevante quando precisamos distribuir a mesma mudança para milhares de conexões. Ainda assim, a leitura realizada pelo Control Plane continua sendo do namespace completo: a otimização acontece principalmente no tráfego entre o control plane e os data planes.


<br>

### ACK, NACK e Aplicação Atômica

Um aspecto importante na evolução de contratos de configuração é que podemos ter versões diferentes de uma aplicação consumindo o mesmo namespace durante um rollout. Uma instância pode receber um tipo de toggle que ainda não conhece ou um valor que não consegue interpretar. Se aceitarmos uma parte da mensagem e descartarmos outra, a revisão armazenada pelo cliente deixa de representar com precisão o estado que ele possui.

Neste blueprint, a validação e a aplicação de uma mensagem são tratadas como uma unidade atômica do ponto de vista do consumidor. Um snapshot substitui o estado local somente após ser validado integralmente. Um delta, além de passar pela validação de conteúdo, precisa partir exatamente da revisão local. Caso alguma dessas condições não seja satisfeita, o cliente mantém a configuração anterior e responde com um NACK contendo o motivo da rejeição.

No tratamento de um delta, as duas verificações acontecem antes de qualquer alteração no mapa local. Um erro retornado aqui é convertido em NACK:

```go
if d.FromRevision != c.revision {
    return d.ToRevision, fmt.Errorf("delta parte da revisão %d, mas o estado local está na %d", d.FromRevision, c.revision)
}
if err := c.validate(d.Upserted); err != nil {
    return d.ToRevision, err
}
for _, t := range d.Upserted {
    c.toggles[t.Key] = t
}
for _, k := range d.RemovedKeys {
    delete(c.toggles, k)
}
c.revision = d.ToRevision
```

```mermaid
sequenceDiagram
    participant CP as Control plane
    participant DP as Data plane
    CP->>DP: Delta de 7 para 8
    DP->>DP: validação falha, nada é aplicado
    DP->>CP: Nack(8, motivo)
    Note over CP: status NACKED na API
    Note over CP: não reenvia de imediato
    CP->>DP: próximo envio, com o estado completo
    DP->>CP: Ack ou Nack
```

O servidor não tenta reenviar a configuração imediatamente após um NACK. Caso a rejeição seja causada por uma incompatibilidade persistente, poderíamos introduzir um loop contínuo de envio e rejeição. A próxima oportunidade de distribuição, seja uma mudança, um ciclo periódico ou um pull, disponibiliza um snapshot completo para recompor a sessão, sem depender da aplicação da revisão anteriormente recusada. A sincronização só será concluída se o cliente conseguir aceitar esse novo estado.

Diferentemente do xDS, no qual um NACK não implica necessariamente a rejeição de todos os recursos da resposta, a revisão confirmada neste blueprint representa o conjunto integral das configurações aceitas pelo cliente.

<br>

## Mecanismos de Resiliência e Reconciliação de Estado

Até aqui, discutimos como uma alteração percorre o sistema quando todos os componentes estão operando normalmente. Entretanto, se a nossa arquitetura depender exclusivamente de uma notificação do PostgreSQL para manter os data planes atualizados, teremos criado um mecanismo de distribuição que não consegue se recuperar autonomamente da perda de uma mensagem. Precisamos estabelecer estratégias de reconciliação que não dependam da chegada da próxima alteração para corrigir uma divergência.

### Push e Pull Reativos e Proativos

Podemos analisar o fluxo de propagação em dois trechos: a comunicação entre o mecanismo de persistência e as réplicas do control plane e a comunicação entre cada réplica e seus data planes. Em ambos, combinamos mecanismos de notificação e consulta, acionados por eventos ou por intervalos de tempo.

| | Reativo, por evento | Proativo, por tempo |
|---|---|---|
| **Push** | O banco emite `NOTIFY`; o control plane envia o `Delta` | O control plane envia o `Snapshot` completo a cada `PUSH_INTERVAL` |
| **Pull** | O control plane relê o banco após um aviso; o data plane pede o estado ao conectar ou reconectar | O control plane relê o banco a cada `PUSH_INTERVAL`; cada data plane pede o estado a cada `PULL_INTERVAL` |

```mermaid
flowchart LR
    DB[(PostgreSQL)]
    CP[Control plane]
    DP[Data plane]
    DB -.->|push reativo: NOTIFY| CP
    CP -->|pull reativo: relê após o aviso| DB
    CP -->|pull proativo: relê a cada intervalo| DB
    CP ==>|push reativo: Delta| DP
    CP ==>|push proativo: Snapshot periódico| DP
    DP -->|pull reativo: Subscribe ao reconectar| CP
    DP -->|pull proativo: Pull a cada intervalo| CP
```

O mecanismo reativo é responsável pela baixa latência em condições normais. Os mecanismos proativos, por sua vez, nos dão oportunidades recorrentes de corrigir divergências. Não são caminhos completamente independentes, uma vez que compartilham o banco, o Control Plane e, no caso dos clientes conectados, o próprio stream. A combinação protege contra a perda de determinados sinais, mas não elimina a necessidade de restabelecer esses componentes quando eles falham.

### Coalescing de Notificações e Pull Reativo


Uma das decisões de design mais relevantes dessa arquitetura é a de não transportar o valor da toggle através da notificação do PostgreSQL. Imagine que sejam realizadas três alterações consecutivas em um namespace. Se cada mensagem contiver uma atualização que precise ser aplicada individualmente, teremos que lidar com a ordenação das mensagens, a deduplicação e a recuperação de mudanças perdidas.

Como nossa fonte de verdade é o banco, podemos tratar cada notificação apenas como um indicativo de que existe um estado potencialmente novo a ser consultado. **Receber uma notificação duplicada pode provocar uma leitura desnecessária, mas não muda a semântica da atualização**. Receber notificações fora de ordem também **não significa aplicar estados fora de ordem, pois a consulta busca o estado atual**. Se perdermos uma notificação, **uma leitura posterior pode recompor a configuração integralmente**.

Na implementação em Go, cada tópico possui um canal com capacidade para um único sinal. Se uma notificação já estiver pendente, não precisamos enfileirar mais uma para representar o mesmo namespace:

```go
// notify nunca bloqueia: um aviso já pendente cobre o atual.
func (t *topic) notify() {
    select {
    case t.wake <- struct{}{}:
    default:
    }
}
```

Essa estratégia é conhecida como **coalescing**. Alterações ocorridas antes de uma mesma leitura podem ser contempladas por ela, reduzindo a quantidade de operações no banco em situações de rajada. Uma alteração realizada durante o processamento de uma leitura pode deixar um novo sinal pendente para o próximo ciclo.

Cada tópico possui uma goroutine responsável por centralizar as solicitações de leitura. Novas conexões, notificações, pulls dos clientes, novas tentativas após uma falha e ciclos periódicos são tratados através de um mesmo loop. Abaixo, uma representação simplificada do mecanismo:

```go
for {
    select {
    case <-ctx.Done():
        return
    case <-t.wake:   // nova conexão, mudança ou pull
    case <-retry:    // a leitura anterior falhou
    case <-ticker.C: // ciclo periódico
        full = true
    }
    snap, err := h.loader.Snapshot(ctx, t.namespace)
    if err != nil {
        retry = time.After(loadRetry)
        continue
    }
    for s := range t.sessions {
        s.offer(snap, full)
    }
    retry, full = nil, false
}
```

Ao invés de disparar uma leitura no PostgreSQL para cada cliente interessado, podemos **compartilhar o snapshot produzido entre as sessões de um mesmo namespace na réplica**. **Mil clientes conectados não implicam, necessariamente, mil consultas por alteração.** A quantidade de leituras dependerá da frequência dos sinais e da capacidade de agrupá-los enquanto o control-plane estiver processando outras solicitações.

O principal trade-off é que o Control Plane precisa consultar o namespace inteiro mesmo quando uma única toggle é alterada. Essa estratégia é interessante enquanto os namespaces possuem uma quantidade relativamente pequena de configurações. Caso passemos a distribuir dezenas de milhares de recursos em um único namespace, o custo de leitura e serialização dos snapshots precisa ser considerado no desenho da arquitetura.

### Push Proativo

A cada `PUSH_INTERVAL`, o Control Plane realiza uma nova leitura do namespace e disponibiliza um snapshot completo para todas as sessões conectadas, independentemente de a revisão ter mudado. O objetivo desse mecanismo é corrigir tanto uma notificação perdida quanto possíveis divergências na representação local do estado, sem depender da ocorrência de uma nova escrita.

```mermaid
sequenceDiagram
    participant DB as Store
    participant H as Control Plane
    participant A as checkout-a
    participant B as checkout-b
    loop a cada PUSH_INTERVAL em cada réplica
        H->>DB: lê o snapshot
        alt leitura concluída
            DB-->>H: revisão e toggles
            par para cada sessão do namespace
                H->>A: Snapshot PERIODIC
                A->>H: Ack
            and
                H->>B: Snapshot PERIODIC
                B->>H: Ack
            end
        else falha na leitura
            DB--xH: erro ou timeout
            Note over A,B: mantêm o último estado
            Note over H: nova tentativa após 1 s
        end
    end
```

Podemos dimensionar o intervalo a partir do tempo de defasagem que estamos dispostos a tolerar quando o fluxo reativo falhar, considerando também o volume de dados a ser distribuído. Um intervalo muito pequeno pode transformar a distribuição periódica no principal componente de custo da plataforma, mesmo em períodos em que nenhuma toggle é alterada.

![Push](/assets/images/blueprint/toggle/toggle-snapshot.png)

Caso a leitura do PostgreSQL falhe, o ciclo não produz um novo snapshot. Os data planes permanecem utilizando o estado que já possuem até que o control plane consiga consultar novamente a fonte de verdade.

### Pull Proativo

Além de depender do mecanismo periódico do servidor, cada data plane pode iniciar seu próprio ciclo de sincronização através do `PULL_INTERVAL`. A cada intervalo, ele envia uma mensagem `Pull` dentro do stream já estabelecido e solicita um snapshot atualizado do namespace.

```mermaid
sequenceDiagram
    participant DP as Data plane
    participant H as Control Plane
    participant DB as Store
    participant N as Outros clientes
    loop a cada PULL_INTERVAL de cada instância
        DP->>H: Pull
        H->>DB: lê o snapshot
        DB-->>H: revisão e toggles
        H->>DP: Snapshot PULL
        DP->>H: Ack
        opt a leitura revelou uma revisão nova
            H->>N: Delta
        end
    end
```

A leitura provocada por um cliente também pode beneficiar os demais. Caso o Control Plane identifique uma revisão diferente durante a consulta, ele disponibiliza a alteração para as outras sessões do namespace conectadas à mesma réplica. O cliente que solicitou a sincronização recebe o snapshot completo; as demais sessões podem receber apenas o delta necessário.

Manter o pull dentro do mesmo stream simplifica a ordenação das mensagens enviadas ao consumidor. Se utilizássemos uma API síncrona independente para buscar o snapshot, precisaríamos lidar com a possibilidade de uma resposta antiga chegar depois da aplicação de um delta mais recente. O gRPC preserva a ordem das mensagens enviadas em uma mesma direção do stream, o que, associado à serialização dos envios por sessão, permite centralizar esse controle.

Também precisamos evitar que instâncias implantadas simultaneamente realizem suas consultas no mesmo instante. Por isso, o primeiro pull de cada cliente é distribuído aleatoriamente dentro do intervalo configurado. Quando um pull não é respondido, o cliente registra a ocorrência, mantém seu estado atual e realiza uma nova tentativa no próximo ciclo, sem necessariamente encerrar o stream.

```go
pull := time.After(rand.N(c.PullInterval)) // fase inicial aleatória
waiting := false
for {
    select {
    case <-pull:
        pull = time.After(c.PullInterval)
        if waiting {
            c.Log.Warn("pull anterior sem resposta; mantendo último estado")
        }
        waiting = true
        // ... envia Pull pelo stream
    case in := <-messages:
        if in.msg.GetSnapshot() != nil {
            waiting = false
        }
        // ... aplica a mensagem e responde com Ack ou Nack
    }
}
```

Para validar esse mecanismo, alterei o estado de uma toggle diretamente no PostgreSQL, sem emitir o `NOTIFY`, e configurei o push periódico para uma hora. Um dos clientes, configurado com pull a cada 3 segundos, recebeu a alteração após 2,9 segundos. Outro cliente, com o pull desabilitado e conectado à mesma réplica, recebeu a alteração no mesmo momento. O experimento demonstra como uma leitura iniciada por uma sessão consegue restabelecer o fluxo de distribuição daquele namespace mesmo quando a notificação original não ocorre.

### Estratégia de Sincronização por Sessão

Embora o Control Plane trabalhe com um snapshot compartilhado, cada sessão pode estar em uma revisão diferente ou ter solicitado uma sincronização completa. A decisão entre enviar um delta, um snapshot ou não realizar um envio é tomada individualmente, considerando o contexto do stream.

```mermaid
flowchart TD
    I[Snapshot pendente] --> A{Já enviou algo<br/>neste stream?}
    A -->|não| INI[Snapshot INITIAL]
    A -->|sim| P{Há um pull<br/>pendente?}
    P -->|sim| PUL[Snapshot PULL]
    P -->|não| B{Ciclo periódico?}
    B -->|sim| PER[Snapshot PERIODIC]
    B -->|não| C{Mesma revisão?}
    C -->|sim| N[Não envia]
    C -->|não| D{Houve NACK ou a<br/>revisão regrediu?}
    D -->|sim| RES[Snapshot RESYNC]
    D -->|não| DEL[Delta]
```

O snapshot completo é utilizado na conexão inicial, em resposta a um pull, nos ciclos periódicos e na ressincronização de clientes que rejeitaram uma atualização. O delta é utilizado quando podemos representar a transição a partir do estado anteriormente enviado à sessão. O cliente continua responsável por validar se a revisão de origem corresponde à revisão que efetivamente aplicou.

Existe ainda um cenário em que o próprio contador de revisões pode regredir, como na restauração do banco a partir de um backup. A implementação identifica a regressão observada e utiliza um snapshot completo. Essa estratégia ajuda a recuperar a sessão quando a revisão diminui, mas não resolve, por si só, todas as ambiguidades possíveis de uma restauração. Caso revisões antigas sejam reutilizadas para representar conteúdos diferentes, seria necessário distinguir também a geração do estado, e não apenas seu número de revisão.

### Backpressure e Consumidores Lentos

Quando trabalhamos com milhares de conexões persistentes, precisamos assumir que nem todos os consumidores conseguirão receber e processar as mensagens com a mesma velocidade. Uma estratégia que distribua as atualizações de forma bloqueante pode fazer com que uma única conexão lenta interfira na propagação para as demais. Por outro lado, manter uma fila ilimitada de mensagens por sessão transfere o problema para o consumo de memória do control plane.

Podemos explorar novamente a semântica de distribuição de estado. Ao invés de enfileirar todas as atualizações para uma sessão, mantemos apenas uma referência para o snapshot pendente mais recente. Quando um novo snapshot é disponibilizado, ele substitui o anterior, preservando a necessidade de envio completo caso ela já tenha sido sinalizada.

```go
func (s *Session) offer(snap *toggle.Snapshot, full bool) {
    s.mu.Lock()
    s.pending = snap
    s.full = s.full || full
    s.mu.Unlock()
    select {
    case s.ready <- struct{}{}:
    default:
    }
}
```

Imagine um cliente que tenha recebido a revisão 1 e cuja conexão esteja congestionada enquanto produzimos as revisões 2 e 3. Se ambas ainda estiverem pendentes, podemos descartar a revisão 2 e, quando a sessão estiver disponível para um novo envio, calcular um delta da revisão 1 diretamente para a revisão 3. O delta precisa contemplar todas as alterações e remoções entre esses dois estados, e não apenas as operações que deram origem à última revisão.

O benefício é que o backlog pendente por sessão não cresce proporcionalmente à quantidade de escritas realizadas enquanto o cliente estiver lento. Não estamos garantindo a entrega de todas as transições intermediárias, mas limitando o acúmulo de trabalho enquanto preservamos a capacidade de convergir para o estado atual. Essa estratégia seria inadequada em um sistema no qual cada mensagem representa uma operação que precisa ser processada individualmente, como um evento financeiro.

### Retry, Exponential Backoff e Keepalive

Precisamos tratar as falhas de comunicação nos diferentes níveis da arquitetura. Uma falha no stream gRPC não possui necessariamente a mesma causa de uma falha de conexão com o PostgreSQL, e aplicar uma política única de retry para todos esses cenários pode introduzir carga justamente nos componentes que estão tentando se recuperar.

| Onde | O que falhou | Espera entre tentativas |
|---|---|---|
| Data plane, stream | Stream encerrado ou recusado | Exponencial de 500 ms a 10 s, com jitter |
| Data plane, canal gRPC | Conexão TCP | Exponencial, limitada a 5 s |
| Control plane, `LISTEN` | Conexão de avisos com o banco | 1 s |
| Control plane, leitura | Snapshot do namespace, com limite de 5 s por leitura | 1 s |
| Data plane, pull | Pull sem resposta | Próximo `PULL_INTERVAL` |
| Control plane, NACK | Cliente recusou a revisão | Nenhum reenvio imediato; aguarda o próximo envio |

As novas tentativas de estabelecimento do stream utilizam exponential backoff com jitter. Imagine que uma réplica do control plane seja encerrada e milhares de clientes percam suas conexões simultaneamente. Se todas as instâncias realizarem novas tentativas seguindo exatamente o mesmo intervalo, podemos concentrar milhares de conexões nas réplicas restantes em um curto espaço de tempo, um comportamento conhecido como *thundering herd*.

```go
wait := rand.N(backoff)
select {
case <-ctx.Done():
case <-time.After(wait):
}
backoff = min(backoff*2, maxBackoff)
```

A aleatoriedade distribui as tentativas de reconexão ao longo da janela de backoff, que cresce de 500 ms até o limite configurado de 10 segundos. A espera retorna ao valor inicial após um stream que tenha conseguido entregar ao menos uma mensagem.

Existe um detalhe na utilização do gRPC em Go: o canal subjacente também possui sua própria política de reconexão, cujo backoff máximo padrão é de 120 segundos. Configurar o retry do stream sem considerar o comportamento do canal pode fazer com que o tempo real de recuperação seja superior ao esperado. Por isso, a implementação limita o backoff do canal a 5 segundos.

Também precisamos considerar falhas em que a conexão deixa de funcionar sem que haja um encerramento explícito do outro lado. Configurei o keepalive do gRPC para enviar um ping após 20 segundos de inatividade e encerrar a conexão caso não haja resposta em 10 segundos. Na sessão de `LISTEN` do PostgreSQL, uma verificação é realizada após 15 segundos sem notificações. Esses parâmetros permitem detectar falhas silenciosas, embora o tempo efetivo de detecção ainda dependa das condições da conexão.

As operações administrativas via REST não possuem retry automático na implementação. Repetir um `PUT` antigo após uma indisponibilidade pode sobrescrever uma decisão mais recente de outro operador. Para que esse tipo de retry seja tratado de maneira segura, precisaríamos estabelecer uma semântica de escrita condicional ou outro controle explícito de concorrência.

### Cache Local e Last Known Good Configuration

O data plane mantém um mapa em memória com as toggles e a revisão do namespace. Em uma aplicação real, esse mapa seria consultado diretamente durante a avaliação de uma feature toggle. Na prova de conceito, o cliente apenas registra os valores recebidos, de forma que os experimentos não representam o custo de execução de uma aplicação de negócio.

O contrato do cache possui três características: a aplicação de uma configuração é atômica, deltas só são aceitos quando partem da revisão local e a perda da conexão não invalida automaticamente os valores recebidos. Desta forma, uma instância pode continuar operando com a última configuração válida, também conhecida como *Last Known Good Configuration*.

```mermaid
stateDiagram-v2
    [*] --> Conectando
    Conectando --> Sincronizado: Snapshot aceito
    Conectando --> Rejeitando: Snapshot recusado
    Sincronizado --> Sincronizado: mudança aplicada, Ack
    Sincronizado --> Rejeitando: mudança recusada, Nack
    Rejeitando --> Sincronizado: Snapshot aceito
    Sincronizado --> Desconectado: stream cai
    Rejeitando --> Desconectado: stream cai
    Desconectado --> Conectando: espera com jitter
    note right of Desconectado
        O último estado conhecido
        continua em uso
    end note
```

Existe um trade-off importante na decisão de não expirar o cache. Imagine uma toggle utilizada para ativar temporariamente um mecanismo de injeção de falhas. Se a instância perder contato com o control plane enquanto essa configuração estiver habilitada, ela poderá permanecer ativa indefinidamente. Alguns recursos do xDS podem possuir um TTL justamente para tratar configurações que não devem permanecer válidas na ausência de renovação. Essa característica não está contemplada na implementação atual e precisaria ser avaliada de acordo com a natureza das toggles e os riscos associados a cada uma delas.

Outra limitação é que o cache não sobrevive à reinicialização do processo. Para ampliar a propriedade de static stability, uma evolução natural seria persistir o último snapshot válido em disco e recuperá-lo durante a inicialização. Mesmo com essa estratégia, uma primeira execução sem acesso ao control plane ainda depende de valores padrão ou de uma política explícita de inicialização definida pela aplicação.

<br>

## Experimentos de Performance

Para compreender o comportamento da arquitetura conforme aumentamos a quantidade de consumidores, medi a latência de propagação entre o início da requisição HTTP `PUT` e o recebimento da alteração em cada cliente. Essa medição contempla o processamento HTTP, a transação no PostgreSQL, a sinalização das réplicas, a leitura do snapshot, o cálculo do delta e seu envio. Não representa o tempo necessário para receber um ACK de todos os consumidores ou o tempo de avaliação de uma toggle em uma requisição de negócio.

### Ambiente de Testes

Utilizei um MacBook com processador Apple M4 e 16 GB de memória. Todas as réplicas, o banco, o gerador de carga e os clientes foram executados na mesma máquina. O ambiente possuía duas réplicas do control plane, um PostgreSQL 17 executado em contêiner e um namespace com 50 toggles booleanas. Cada cliente possuía sua própria conexão gRPC, distribuída entre as réplicas.

Em cada rodada, realizei 200 escritas com um intervalo de 100 ms, alternando a réplica que recebia a requisição. Configurei o push periódico para uma hora, de forma que os resultados refletissem o fluxo reativo. O pull proativo foi implementado posteriormente e não estava habilitado nesses experimentos.

### Latência de Propagação e Fan-out

Os resultados abaixo representam as faixas observadas em três rodadas para cada volume de clientes:

| Clientes | p50 | p95 | p99 | Máximo | Último cliente a receber (p50) |
|---|---|---|---|---|---|
| 10 | 7,2 a 7,7 ms | 9,3 a 10,9 ms | 11,0 a 19,0 ms | 28,1 ms | 7,3 a 7,8 ms |
| 100 | 8,0 a 8,6 ms | 11,0 a 12,1 ms | 14,4 a 14,6 ms | 27,7 ms | 9,1 a 9,6 ms |
| 1.000 | 13,3 a 13,4 ms | 20,1 a 21,4 ms | 24,3 a 27,8 ms | 49,8 ms | 22,1 a 22,8 ms |
| 5.000 | 26,7 a 31,4 ms | 51,7 a 57,6 ms | 89,1 a 95,0 ms | 336,6 ms | 55,0 a 57,2 ms |

<br>

Além dos percentis individuais de latência, a última coluna representa a mediana do tempo necessário, em cada escrita, para que o último cliente recebesse a mudança. Essa distinção é importante: o p50 agregado de todas as entregas não representa necessariamente o tempo que precisamos aguardar para distribuir uma alteração para toda a população conectada.

Ao evoluirmos de 10 para 5.000 conexões, aumentamos a quantidade de consumidores em 500 vezes, enquanto a mediana da latência de propagação aumentou aproximadamente quatro vezes. Para 1.000 clientes, o p95 ficou entre 20,1 e 21,4 ms. Para 5.000, o p99 ficou entre 89,1 e 95 ms, com um máximo observado de 336,6 ms.

Parte desse comportamento está relacionada ao modelo de fan-out adotado. A leitura do estado no PostgreSQL é compartilhada pelas sessões de um namespace em cada réplica, enquanto o trabalho de distribuição cresce conforme adicionamos clientes. O teste de 5.000 conexões também possui uma restrição relevante: os clientes, o banco e as réplicas disputavam os mesmos dez núcleos da máquina, o que pode ter contribuído para o aumento da latência de cauda.

Para termos uma referência do custo de um modelo baseado exclusivamente em polling, imagine que quiséssemos obter uma mediana de atraso de aproximadamente 29 ms. Assumindo que as mudanças sejam distribuídas uniformemente ao longo do intervalo de consulta e desconsiderando a latência da própria requisição, precisaríamos de um polling a cada 58 ms. Com 5.000 clientes, isso corresponderia a aproximadamente 86 mil requisições por segundo, inclusive nos períodos em que nenhuma toggle fosse alterada.

<br>

### Comportamento sob Rajadas de Escrita

Em um segundo experimento, realizei 2.000 escritas utilizando 20 conexões concorrentes, sem intervalo entre as operações, sobre um mesmo namespace com 100 clientes conectados. Nesse cenário, as réplicas sustentaram entre 442 e 458 escritas por segundo.

Cada cliente recebeu entre 1.167 e 1.187 deltas, uma redução de aproximadamente 41% em relação à quantidade de escritas realizadas. Todos terminaram na revisão final do namespace. A latência, por sua vez, aumentou: o p50 ficou entre 36 e 38 ms e o p99 entre 176 e 188 ms.

Esse experimento ajuda a ilustrar o efeito do coalescing em dois pontos da arquitetura: no agrupamento dos sinais que provocam leituras no Control Plane e na substituição dos snapshots pendentes por sessão. Conseguimos absorver uma rajada sem obrigar cada consumidor a processar todas as alterações intermediárias. Para este domínio, a quantidade de mensagens entregues não precisa corresponder à quantidade de escritas realizadas; a convergência para o estado final é o aspecto relevante.

<br>

### Limitações dos Experimentos

Esses resultados não devem ser interpretados como SLOs de produção ou como o limite de capacidade de uma réplica. Não havia comunicação entre máquinas, zonas de disponibilidade ou regiões, e não realizei testes prolongados para compreender o comportamento de conexões persistentes ao longo de horas. Também não medi isoladamente o consumo de memória por sessão ou o ponto de saturação de cada componente. O objetivo foi avaliar o comportamento do blueprint em um ambiente controlado e identificar a relação entre fan-out, latência e agrupamento de atualizações.

<br>

## Dimensionamento e Trade-offs de Escalabilidade

Para compreendermos o custo operacional da arquitetura, podemos construir um modelo simplificado da carga de uma réplica do control plane. Considere `N` namespaces ativos com `C` clientes conectados por namespace, `T` bytes por snapshot, `D` bytes por delta e `W` escritas por segundo em cada namespace. Considerando intervalos de push e pull em segundos, temos as seguintes aproximações:

```
leituras no banco    ≲ N × (1 / PUSH_INTERVAL + C / PULL_INTERVAL + W)
tráfego periódico    ≈ N × C × T × (1 / PUSH_INTERVAL + 1 / PULL_INTERVAL)
tráfego de mudanças  ≈ N × C × D × W
```

A primeira expressão estima as leituras decorrentes dos ciclos periódicos, das solicitações dos clientes e das notificações de mudança. Ela desconsidera conexões iniciais, reconexões e novas tentativas após falhas. O agrupamento de sinais pode reduzir o volume de leituras efetivamente realizado. A segunda expressão representa o tráfego de snapshots em regime periódico, assumindo que cada solicitação resulte em um envio completo. A terceira estima o tráfego do caminho incremental, considerando um delta de tamanho `D` por escrita e distribuição para todos os clientes. Na prática, o tamanho dos deltas varia e o agrupamento de escritas pode alterar tanto sua quantidade quanto seu tamanho.

O push periódico realiza uma leitura compartilhada por namespace a cada ciclo, enquanto o pull periódico pode provocar até uma leitura por cliente, uma vez que as solicitações são realizadas de maneira independente. Pedidos que coincidam enquanto o Control Plane estiver processando sinais podem ser agrupados.

Considere uma réplica com 5.000 clientes em um namespace, snapshots de 2,4 KB, push a cada 30 segundos e pull a cada 60 segundos. Teríamos aproximadamente 600 KB/s de tráfego periódico e até 83 leituras por segundo provocadas apenas pelo pull. Se aumentarmos o snapshot para 100 KB, mantendo as demais variáveis, o tráfego periódico passa para aproximadamente 25 MB/s, desconsiderando overhead de protocolo e retransmissões.

Isso nos mostra que, em um domínio no qual as escritas são pouco frequentes, os mecanismos de reconciliação podem representar uma parcela maior do custo do que a propagação reativa. Uma possível evolução seria utilizar mensagens periódicas contendo apenas a revisão atual e enviar o snapshot completo quando o cliente identificar uma divergência. Essa otimização reduziria a banda consumida em períodos estáveis, mas a simples comparação de revisões não detectaria uma corrupção do estado local que mantivesse o mesmo número de revisão. A implementação atual prioriza a recomposição integral do estado.

### Escalabilidade Horizontal e Redistribuição de Conexões

Adicionar uma nova réplica do control plane não significa que os clientes já conectados serão imediatamente redistribuídos. Diferentemente de uma API baseada em requisições HTTP independentes, os streams possuem um ciclo de vida potencialmente longo e permanecem associados à réplica que os recebeu.

Utilizo a configuração `MaxConnectionAge` do gRPC, com um valor de 30 minutos, para limitar o tempo de vida das conexões e criar oportunidades para que o balanceador redistribua os clientes durante a reconexão. Essa estratégia ajuda no rebalanceamento após a expansão horizontal, mas também introduz custo de reconexão e de sincronização inicial. A distribuição efetiva depende do comportamento do balanceador e da forma com que os clientes restabelecem suas conexões.

<br>

## Experimentando Cenários de Falha

Além dos testes de performance, provoquei algumas falhas em um ambiente com duas réplicas do control plane e clientes conectados a ambas, com o objetivo de observar o comportamento dos mecanismos de recuperação discutidos anteriormente.

| Falha provocada | O que aconteceu | Como se recuperou |
|---|---|---|
| Réplica encerrada com `SIGTERM` | Streams fechados com `Unavailable`; a réplica sumiu da lista de clientes na hora | Cliente reconectou e recebeu a mudança feita durante a ausência |
| Réplica morta com `SIGKILL` | Seus clientes continuaram na lista por cerca de 15 segundos | A réplica vizinha removeu os registros expirados |
| PostgreSQL parado | Escritas com `500`, `/readyz` com `503`, reenvio periódico pausado | Ao voltar, as réplicas refizeram o `LISTEN` e releram o estado |
| Cliente recusando uma toggle | Status `NACKED` com o motivo, estado anterior mantido | Recebe o estado completo no próximo push |

<br>

Em todos os cenários testados, os data planes que permaneceram em execução preservaram o último estado conhecido enquanto não conseguiam receber ou aplicar uma nova configuração. A falha do PostgreSQL afetou a capacidade de escrita e reconciliação, mas não invalidou os valores que já estavam disponíveis nos consumidores.

O encerramento gracioso de uma réplica exige um cuidado adicional com o ciclo de vida dos streams. O `GracefulStop` do gRPC aguarda a conclusão dos RPCs ativos. Como nossos streams são conexões de longa duração que não possuem um encerramento natural a cada operação, precisamos sinalizar seu término explicitamente antes de aguardar a finalização do servidor. Caso contrário, o processo de shutdown pode ficar bloqueado até o limite de tempo definido pela infraestrutura.

No encerramento abrupto com `SIGKILL`, os registros dos clientes permaneceram visíveis por aproximadamente 15 segundos antes de serem removidos pela réplica vizinha. Essa janela precisa ser considerada ao interpretar as informações da API de acompanhamento dos clientes. Uma instância listada não é necessariamente uma instância que continua conectada naquele momento.

Não realizei um experimento específico de falha silenciosa de rede. Com os parâmetros adotados, a expectativa é que o keepalive do gRPC detecte a perda de comunicação em aproximadamente 30 segundos de inatividade, mas esse comportamento não foi validado nos testes descritos aqui.

<br>

## Considerações Finais

A principal decisão desse blueprint foi trabalhar com a distribuição de estado ao invés da entrega de eventos. Essa distinção nos permite agrupar notificações, compartilhar leituras e descartar snapshots intermediários sem comprometer o contrato de convergência. A baixa latência de propagação obtida nos experimentos é interessante, mas, do ponto de vista arquitetural, considero ainda mais importante que uma falha no mecanismo de distribuição não impeça uma instância já sincronizada de continuar atendendo tráfego.

A aplicação dessa arquitetura faz sentido enquanto preservamos algumas premissas: estados relativamente pequenos, baixa frequência de alterações em relação à frequência de avaliação, tolerância à consistência eventual e ausência de uma necessidade de processar cada transição intermediária. É a partir dessas restrições que conseguimos reduzir o custo e a complexidade operacional do sistema. Se essas premissas mudarem, precisamos reavaliar a modelagem de estado, a coordenação entre réplicas e os mecanismos de distribuição, ao invés de simplesmente aumentar a capacidade da infraestrutura.

<br>

## Referências

[GitControl Plane Repo - Control Plane e Dataplane](https://gitControl Plane.com/msfidelis/feature-toggles-control-plane)

[Feature Toggles (aka Feature Flags) - Pete Hodgson](https://martinfowler.com/articles/feature-toggles.html)

[xDS REST and gRPC protocol - Envoy](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)

[Static stability using Availability Zones - AWS Builders' Library](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)

[Exponential Backoff and Jitter - AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

[NOTIFY - Documentação do PostgreSQL 17](https://www.postgresql.org/docs/17/sql-notify.html)

[Postgres LISTEN/NOTIFY does not scale - Recall.ai](https://www.recall.ai/blog/postgres-listen-notify-does-not-scale)

[PgBouncer features](https://www.pgbouncer.org/features.html)

[Core concepts, architecture and lifecycle - gRPC](https://grpc.io/docs/what-is-grpc/core-concepts/)

[Keepalive - gRPC](https://grpc.io/docs/guides/keepalive/)

[bbolt - etcd-io](https://gitControl Plane.com/etcd-io/bbolt)

[OpenFeature](https://openfeature.dev/)

{% include mermaid.html %}
