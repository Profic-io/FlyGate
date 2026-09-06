# AGENTS.md — FlyGate

Framework PHP para hospedar o site de uma empresa e servir de **proxy first-party** entre plataformas externas e as APIs do Google (Perfil da Empresa, Search Console, Analytics, Merchant Center, Ads).

> **Estado: pré-implementação.** Não existe código ainda. Este repositório hoje contém apenas o registro de decisões de arquitetura: **[`docs/decisoes.md`](./docs/decisoes.md)** — leia antes de escrever qualquer linha.

---

## Três coisas que definem tudo aqui

### 1. O FlyGate roda no servidor do cliente, não no da plataforma

A empresa adquire domínio e hospedagem, instala o FlyGate e **é dona dele**. Quem consome (a Proficio ou qualquer outro) apenas *gerencia* aquela instância remotamente.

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

O esquema de numeração é **compartilhado entre os dois repositórios**: `D-21` significa a mesma decisão nos dois lados. Ao criar uma decisão nova, verifique o maior número em uso nos dois arquivos.

## Marcação das decisões

- **`[F]`** — decisão do fundador. Está valendo.
- **`[P]`** — proposta ainda **pendente de aceite**. Não trate como decidido, não construa em cima sem confirmar.
- **`[?]`** — premissa a confirmar antes de construir.
