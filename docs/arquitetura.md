# Arquitetura do FlyGate

> Este documento descreve **o que o FlyGate é e como as partes se encaixam**.
> O **porquê** de cada escolha, com as alternativas descartadas, está em
> [`decisoes.md`](./decisoes.md) — toda caixa deste desenho que existe por causa de
> uma decisão aparece citada como `D-n`.
>
> **Estado: pré-implementação.** Isto é o desenho alvo, não a descrição de um código existente.

Segue o modelo **[C4](https://c4model.com)**: contexto → contêiner → componente. O quarto
nível (código) fica de fora de propósito: envelhece rápido, e ainda não há código.

---

## Nível 1 — Contexto

Quem fala com quem, sem nenhum detalhe interno.

```mermaid
flowchart TB
    dono(["👤 Dono do negócio"])
    visitante(["👤 Visitante do site"])

    plat["🏢 <b>Plataforma consumidora</b><br/>qualquer uma que fale o protocolo<br/><i>fonte de verdade dos dados</i>"]
    google["☁️ <b>APIs do Google</b><br/>Perfil da Empresa · Search Console<br/>GA4 · Merchant · Ads"]
    gw["💳 <b>Gateway de pagamento</b><br/>checkout hospedado"]

    fly["⭐ <b>FlyGate</b><br/>domínio e hospedagem do cliente<br/>réplica + proxy first-party"]

    dono -->|"configura conteúdo,<br/>catálogo e campanhas"| plat
    dono -->|"opera: publica, rollback,<br/>credencial, pareamento"| fly

    plat -->|"replica conteúdo,<br/>dispara publicação"| fly
    fly -->|"consulta ao vivo ·<br/>entrega a réplica de volta"| plat

    visitante -->|"site estático + ilhas"| fly
    visitante -->|"área logada e compra"| plat
    plat --> gw

    fly -->|"credencial do cliente,<br/>IP do cliente"| google

    style fly stroke-width:3px
```

O desenho de contexto já revela as três coisas que definem o resto:

- 🔁 **A plataforma é a fonte de verdade; o FlyGate é réplica** (`D-32`). Não há promoção a primário: a saída do cliente é apontar **outra** plataforma para a mesma instância, e é por isso que ler a réplica de volta faz parte do protocolo (`D-40`).
- 🛡️ **As chamadas ao Google saem do servidor do cliente**, com a credencial dele. É a definição de proxy first-party e a razão de o projeto existir — e também o motivo de tudo aqui ser conservador: o que está em jogo é credencial de Perfil da Empresa, Analytics e Ads.
- 🔒 **Compra e área logada não passam pelo FlyGate** (`D-37`). Sem elas, o FlyGate fica **somente-leitura para o público**, e nenhum dado pessoal repousa na hospedagem do lojista.

---

## Nível 2 — Contêiner

O que roda dentro da instalação.

```mermaid
flowchart TB
    plat["🏢 Plataforma consumidora"]
    visitante(["👤 Visitante"])
    dono(["👤 Dono"])
    google["☁️ APIs do Google"]

    subgraph fg ["FlyGate — hospedagem compartilhada do cliente"]
        direction TB
        web["🌐 <b>Servidor web</b><br/>nginx/Apache"]
        rt["⚙️ <b>Runtime</b> · PHP-FPM<br/>protocolo · ilhas · proxy<br/><i>bootstrap ~0</i>"]
        bld["🏗️ <b>Builder</b> · PHP CLI por cron<br/>renderiza o site<br/><i>incremental e retomável</i>"]
        pnl["🎛️ <b>Painel local</b><br/>operacional + pareamento"]

        estatico["📄 <b>Site publicado</b><br/>diretórios por conteúdo + ponteiro"]
        content[("📚 content.sqlite<br/><i>réplica</i>")]
        runtimedb[("🔐 runtime.sqlite<br/><i>token cifrado · fila</i>")]
        cache[("⚡ cache.sqlite<br/><i>descartável</i>")]
        log["📜 auditoria.jsonl"]
        ign["🔑 ignição<br/><i>fora do webroot</i>"]
    end

    plat ==>|"protocolo: replica e dispara"| rt
    rt ==> content
    rt -->|"enfileira o build"| runtimedb
    rt --> cache
    rt --> log

    bld -->|"consome a fila"| runtimedb
    bld -->|"lê a réplica"| content
    bld ==>|"grava e move o ponteiro"| estatico

    dono --> pnl
    pnl --> runtimedb

    visitante ==> web
    web ==>|"páginas"| estatico
    web -->|"ilhas e medição"| rt

    rt -->|"token do cliente"| google
    rt -->|"consulta ao vivo"| plat
    rt -.->|"abre o banco cifrado"| ign

    style rt stroke-width:3px
    style estatico stroke-width:3px
```

| Contêiner | O que é | Quando roda | Decisão |
|---|---|---|---|
| 🏗️ **Builder** | Renderiza a réplica em HTML estático | uma vez por publicação, fatiado por cron | `D-20`, `D-35` |
| ⚙️ **Runtime** | Recebe o protocolo, serve ilhas, proxia o Google | por requisição, bootstrap próximo de zero | `D-35` |
| 🎛️ **Painel local** | Status, publicar, rollback, credencial, **pareamento** | sob demanda | `D-41` |
| 📄 **Site publicado** | Diretórios endereçados por conteúdo + um ponteiro | servido direto pelo servidor web | `D-20`, `D-43` |
| 📚 `content.sqlite` | Réplica do conteúdo e do catálogo | lido pelo builder | `D-32`, `D-36` |
| 🔐 `runtime.sqlite` | Token cifrado, fila, balde de fichas, disjuntor | caminho quente | `D-36`, `D-44` |
| ⚡ `cache.sqlite` | Resultado de consulta ao vivo, com TTL | caminho quente | `D-33` |
| 📜 `auditoria.jsonl` | Append-only, sobrevive a banco corrompido | toda operação sensível | `D-36` |
| 🔑 Ignição | Caminho do banco, chave mestra, id da instância | no bootstrap | `D-36` |

### Como uma requisição é resolvida

O servidor web tenta o disco primeiro; só o que não existe como arquivo chega ao PHP (`D-50`).

| Rota | Quem responde |
|---|---|
| `/`, `/produtos/{slug}/` | 📄 arquivo estático |
| `/produtos/pagina/2/` | 📄 arquivo estático pré-gerado |
| `/busca?q=…`, filtros | ⚙️ ilha no runtime, `noindex` |
| `/api/…` — estoque, CEP | ⚙️ ilha no runtime |
| `POST /formulario/…` | ⚙️ runtime: encaminha, não grava |
| `/s/…` | ⚙️ proxy de medição |

A esmagadora maioria do tráfego nunca toca PHP — é o que torna a densidade da hospedagem
compartilhada possível e o que mantém a superfície de ataque pequena.

**Por que builder e runtime são separados** (`D-35`): têm orçamentos opostos. O builder pode
custar segundos e dezenas de MB, roda offline sobre dado confiável. O runtime responde à
internet aberta e precisa bootar em quase nada. Tratar os dois com o mesmo framework
resulta ou num build anêmico, ou num proxy que carrega um container de injeção de
dependência inteiro para responder uma consulta de estoque.

**Bases separadas, e não uma só** (`D-36`): o lock do SQLite é por arquivo. Um build longo
escrevendo catálogo não pode travar o proxy lendo token.

---

## Nível 3 — Componente

Ports & Adapters dentro do runtime (`D-38`). O núcleo não conhece Google, SQLite nem HTTP.

```mermaid
flowchart LR
    subgraph ent ["🚪 Entrada"]
        direction TB
        http["Front controller<br/>+ middleware PSR-15"]
        cli["CLI / cron"]
    end

    subgraph core ["🧠 Núcleo — sem dependência de infraestrutura"]
        direction TB
        uc["<b>Casos de uso</b><br/>Sincronizar · Planejar · Aplicar<br/>Publicar · Parear · Consultar métrica"]
        mod["<b>Modelo</b><br/>Local · Avaliação · Métrica<br/>Produto · Plano · Capacidade"]
    end

    subgraph ports ["🔌 Portas"]
        direction TB
        p1["ContentRepository"]
        p2["TokenStore"]
        p3["CredentialProvider"]
        p4["GoogleClient"]
        p5["Publisher"]
        p6["AuditLog"]
        p7["Clock"]
    end

    subgraph adap ["🔧 Adaptadores"]
        direction TB
        a1["SQLite"]
        a2["Envelope + SQLite"]
        a3["Plataforma ou BYO"]
        a4["ACL por API<br/><i>Perfil · GSC · GA4 · Ads</i>"]
        a5["Filesystem + ponteiro"]
        a6["JSONL"]
        a7["Relógio do sistema"]
    end

    ent --> uc
    uc --- mod
    uc --> ports
    p1 --> a1
    p2 --> a2
    p3 --> a3
    p4 --> a4
    p5 --> a5
    p6 --> a6
    p7 --> a7
```

As três forças que pagam essa indireção, e nenhuma é pureza:

- 🌩️ **As APIs do Google mudam sem avisar.** Uma camada anticorrupção por API concentra a quebra num adaptador; o núcleo continua falando `Avaliação`, `Local`, `Métrica`.
- 🔀 **`D-31` já é uma Strategy.** "Mesmo caminho de código, muda só de onde vem o client ID" é literalmente um `CredentialProvider` com duas implementações. Sem a porta, o modo BYO vira condicional espalhada por dezenas de arquivos.
- 🧪 **Teste sem rede.** Um software que custodia OAuth precisa de suíte que roda offline, ou ninguém testa o caminho de erro.

---

## Fluxos principais

### 📤 Publicar

```mermaid
sequenceDiagram
    participant P as Plataforma
    participant R as Runtime
    participant C as content.sqlite
    participant F as fila
    participant B as Builder
    participant E as Site publicado

    P->>R: escreve conteúdo (com sequência por entidade)
    R->>R: rejeita sequência menor que a atual
    R->>C: grava a réplica
    R->>F: enfileira build
    Note over F,B: cron dispara o tick
    B->>F: pega a próxima fatia
    B->>C: lê
    B->>E: grava diretório novo endereçado por conteúdo
    B->>E: move o ponteiro
    Note over E: rollback = mover o ponteiro de volta
```

Fatiar não é preciosismo: hospedagem compartilhada mata processo por `max_execution_time`,
e um catálogo grande não constrói em 30 segundos (`D-35`). Toda tarefa é idempotente porque
cron em hospedagem barata dispara duas vezes.

### 🔑 Proxy do Google

```mermaid
sequenceDiagram
    participant P as Plataforma
    participant R as Runtime
    participant T as runtime.sqlite
    participant G as API do Google

    P->>R: pede métrica (autenticado)
    R->>T: lê o token, decifra pelo envelope
    alt token expirado
        R->>T: BEGIN — trava a linha
        R->>G: renova
        G-->>R: token novo
        R->>T: grava e COMMIT
    end
    R->>T: consome ficha do balde
    alt disjuntor aberto
        R-->>P: último valor conhecido
    else
        R->>G: chama com a credencial do cliente
        G-->>R: resposta
        R-->>P: resposta
    end
```

A transação em volta da renovação **é** o mutex (`D-36`). Sem ela, dois processos renovando o
mesmo token invalidam um ao outro — defeito clássico de proxy OAuth, que não aparece em
teste e só se manifesta em produção sob concorrência. O balde de fichas e o disjuntor
(`D-44`) existem porque estourar cota não gera um `429` educado: gera **suspensão do projeto**.

---

## 🚧 Limites de confiança

O desenho inteiro se organiza em volta de uma pergunta: *quem consegue chegar até o refresh token?*

| Fronteira | Quem atravessa | O que é permitido |
|---|---|---|
| 🌍 Internet → site publicado | qualquer um | só leitura de arquivo estático; nenhum PHP envolvido |
| 🌍 Internet → runtime | qualquer um | ilhas de leitura e encaminhamento de medição — **nenhuma escrita persistente** (`D-37`) |
| 🏢 Plataforma → runtime | pareada e autenticada | escreve a réplica, dispara plano; **nunca fornece código** (`D-42`) |
| 👤 Dono → painel local | local | opera e **decide o pareamento** — a plataforma atual não pode vetar a própria saída (`D-41`) |
| 🎨 Template → runtime | autor de tema | só nomes num registro em allowlist; sem `eval`, sem `unserialize`, sem `callable` (`D-21`) |
| 🔐 Runtime → token | núcleo | decifra pelo envelope, com a chave mestra fora do webroot (`D-36`) |

Duas invariantes que não se negociam:

1. **Nenhum código de terceiro executa no processo que guarda o token** (`D-21`).
2. **A plataforma consumidora dispara atualização, jamais fornece o pacote** (`D-42`). Se ela pudesse empurrar código, seria execução remota por desenho — e criaria um consumidor privilegiado, quebrando `D-30`.

---

## 🗺️ Onde cada decisão aparece no desenho

| Decisão | Onde se vê |
|---|---|
| `D-20` build estático · `D-43` publicação | Nível 2: **Site publicado** e o fluxo de publicar |
| `D-21` template declarativo | Nível 3: registro em allowlist · limites de confiança |
| `D-32` réplica · `D-34` reconciliação | Nível 1: direção das setas · sequência no fluxo de publicar |
| `D-33` classificação do dado | Nível 2: `content` × `cache` × o que não existe aqui |
| `D-35` builder × runtime | Nível 2: dois contêineres |
| `D-36` SQLite + envelope + mutex | Nível 2: as três bases · fluxo do proxy |
| `D-37` compra na plataforma | Nível 1: seta do visitante para a plataforma |
| `D-38` portas e adaptadores | Nível 3 inteiro |
| `D-39` plan/apply | Nível 3: casos de uso Planejar e Aplicar |
| `D-40` protocolo bidirecional | Nível 1: seta de volta ao lado da seta de ida |
| `D-41` painel local | Nível 2: contêiner do painel |
| `D-42` atualização assinada | Limites de confiança |
| `D-44` cota | Fluxo do proxy: balde e disjuntor |
