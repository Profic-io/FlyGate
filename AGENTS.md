# AGENTS.md — FlyGate

Protocolo, com duas implementações oficiais (**PHP** e **Cloudflare**, `D-57`), para servir o site de uma empresa e ser **proxy first-party** entre plataformas externas e as APIs do Google (Perfil da Empresa, Search Console, Analytics, Merchant Center, Ads). O site chega pronto da plataforma (`D-58`).

> **Estado: pré-implementação.** Não existe código ainda. O que este repositório contém é o desenho:
>
> - **[`docs/arquitetura.md`](./docs/arquitetura.md)** — o que é e como se encaixa (C4, níveis 1 a 3). **Comece por aqui.**
> - **[`docs/decisoes.md`](./docs/decisoes.md)** — por que assim, com as alternativas descartadas. **Leia antes de escrever qualquer linha.**
> - **[`docs/processo.md`](./docs/processo.md)** — como o desenho foi feito, incluindo os erros de raciocínio corrigidos.
>
> Ao propor algo, verifique se já foi analisado e rejeitado — e cite a decisão pelo código (`D-21`).

---

## Três coisas que definem tudo aqui

### 1. O FlyGate roda na infraestrutura do cliente, não na da plataforma

A empresa adquire domínio e hospedagem (ou usa a própria conta Cloudflare), instala o FlyGate e **é dona dele**. Quem consome (a Proficio ou qualquer outro) apenas *gerencia* aquela instância remotamente.

Consequência prática: **é software distribuído, não serviço.** Não existe "deploy" — existe release que N clientes instalam quando quiserem, e versões antigas vão rodar por anos. Nunca assuma que o parque está atualizado, e nunca escreva migração que só funcione partindo da versão anterior.

### 2. Ele custodia credencial do Google do cliente

O FlyGate guarda refresh token de OAuth do negócio. Isso rebaixa o risco de *"site fora do ar"* para *"credencial do Perfil da Empresa, do Analytics e do Ads exfiltrada"*.

Por isso — e isso não é negociável:

- **Nada de execução de código arbitrário de terceiro no processo.** Template e componente são **declarativos**; lógica vem de biblioteca do próprio FlyGate, invocada por nome. Ver `D-21`.
- Toda dependência nova passa por avaliação, não por conveniência.
- Nenhum log, mensagem de erro ou telemetria pode conter token, nem parcialmente.

### 3. É um protocolo, não um módulo da Proficio

Qualquer plataforma que fale o protocolo serve — inclusive software local rodando no PC do dono, sem intermediário. A Proficio é a **primeira consumidora**, não a dona.

Na prática: não codifique premissa de que quem chama é a Proficio, não use endpoint nem formato específico dela, e mantenha a especificação (`docs/protocolo/`) como contrato público. Ver `D-29` e `D-30`.

---

---

## Quem consome, e o que isso exige do protocolo

A **Proficio** (`proficio.com.br`) é um marketplace brasileiro de serviços locais que conecta clientes a profissionais, e está construindo um módulo de gestão para empresas. Dentro dele existe um módulo de **presença digital**: analisa a situação de um negócio no Google, explica o que está errado e ajuda o dono a corrigir.

O FlyGate é a peça que roda **do lado do cliente** nesse desenho. A Proficio é a primeira plataforma a consumi-lo — não a dona (ver invariante 3).

Duas decisões de produto dela impõem requisitos ao protocolo. Elas não são negociáveis do lado de cá porque outras plataformas terão a mesma necessidade:

**1. Toda operação de escrita precisa de uma contraparte que não escreve.**
O modelo é *propor → o dono entende e aprova → aplicar*, nunca automático. Então cada operação que altera algo no Google precisa existir também em modo **preview**: recebe a mudança pretendida, devolve o diff antes/depois, e **não aplica nada**. Sem isso a plataforma não tem o que mostrar na tela de aprovação.

**2. Toda operação precisa ser auditável e reversível.**
Quem aprovou, quando, o que mudou, e como desfazer. O dono do negócio tem que conseguir ver o que foi feito na conta dele — inclusive por um consultor terceiro agindo em nome da empresa.

Some-se um requisito de segurança que nasce daqui: operações perigosas (mudar nome/endereço/categoria no Perfil da Empresa, trocar nameserver, excluir propriedade do Analytics) precisam ser **identificáveis pelo protocolo**, para que o consumidor consiga avisar antes de agir. A avaliação de risco é determinística, por tabela — nunca julgamento de modelo.

---

## Repositório público — Apache 2.0

Tudo aqui é lido por qualquer pessoa. **Não coloque neste repositório:** preço, margem, percentual de comissão, modelo comercial, dado de cliente, credencial, nome de cliente real, ou qualquer coisa de roadmap interno da plataforma consumidora. Esse material vive no repositório privado da Proficio.

Quando precisar referenciar uma decisão de produto que mora lá, cite a decisão pelo código (`D-14`) sem reproduzir o conteúdo.

---

## Convenções

- **PHP.** Deps por Composer. Lint/format e análise estática a definir (Pint/PHP-CS-Fixer + PHPStan são os candidatos).
- **Line endings LF** (`.gitattributes`). Sem isso, no Windows/WSL o formatador local acusa todo arquivo como sujo enquanto o CI passa limpo.
- **Branch:** `main` é a linha estável. **Release é tag semver**, porque o que importa para o cliente é a versão instalada, não o último commit. Não replicar o fluxo `develop`→`main` da Proficio: lá `main` deploya produção, aqui não existe deploy.
- **Compatibilidade:** mudança que quebra instalação existente é *major*. Trate o parque instalado como público que você não controla.

---

## Links entre repositórios

O contexto da Proficio **não** é visível a partir deste diretório. Referência cruzada usa **URL completa**, nunca caminho relativo:

- Decisões de produto (repo privado): `Profic-io/proficio-webapp` → `phases/p6-presenca-digital-flygate.md`

O esquema de numeração é **compartilhado entre os dois repositórios**: `D-21` significa a mesma decisão nos dois lados, e o número é globalmente único.

Para que continue assim sem exigir coordenação, cada lado tem uma **faixa reservada**:

| Faixa | Quem aloca |
|---|---|
| `D-1` a `D-31` | legado compartilhado — significam o mesmo nos dois lados, não realocar |
| `D-32` em diante | **FlyGate** (este repositório) |
| `D-1000` em diante | plataforma consumidora, para decisões novas dela |

Ao criar uma decisão aqui, use o próximo número livre a partir de `D-32` — sem precisar consultar o outro repositório. Para citar uma decisão de produto da plataforma, use o código (`D-1042`) **sem reproduzir o conteúdo**.

A faixa existe porque a checagem é assimétrica: do lado da plataforma dá para ler este repositório, que é público; o contrário não é verdade.

## Marcação das decisões

- **`[F]`** — decisão do fundador. Está valendo.
- **`[P]`** — proposta ainda **pendente de aceite**. Não trate como decidido, não construa em cima sem confirmar.
- **`[?]`** — premissa a confirmar antes de construir.
