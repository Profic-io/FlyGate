# Decisões de arquitetura — FlyGate

Registro das decisões técnicas do FlyGate, com o **motivo** de cada uma e as **alternativas descartadas**. O objetivo é que ninguém — pessoa ou IA — reproponha daqui a seis meses algo que já foi analisado e rejeitado.

> **Origem:** conversa exploratória fundador × IA em **2026-09-06**. Nada foi implementado ainda. As decisões de **produto** que motivaram estas escolhas vivem no repositório privado `Profic-io/proficio-webapp`, em `phases/p6-presenca-digital-flygate.md`; a numeração `D-n` é **compartilhada entre os dois arquivos** — `D-21` significa a mesma decisão nos dois lados.

## Marcação

- **`[F]`** — decisão do fundador. Está valendo.
- **`[P]`** — proposta ainda **pendente de aceite**. Não tratar como decidido.
- **`[?]`** — premissa a confirmar antes de construir em cima.

---

## O que é o FlyGate

Framework PHP para rodar em **hospedagem compartilhada barata**. Hospeda o site/conteúdo da empresa e serve de **proxy first-party**: as credenciais ficam no domínio do cliente, e as chamadas às APIs do Google saem de lá.

**Modelo de posse `[F]`:** a empresa adquire domínio e hospedagem, instala o FlyGate, e a plataforma consumidora **apenas gerencia aquela instância** — lê dados, analisa, propõe ações. Qualquer outra plataforma que fale o protocolo pode fazer o mesmo, inclusive software local rodando no PC do dono, sem nuvem no meio.

Duas consequências que atravessam todo o resto:

1. **É software distribuído, não serviço.** Instalado em N servidores que ninguém controla, sem atualização forçada. Versões antigas rodarão por anos.
2. **Ele custodia refresh token OAuth de negócios reais.** A superfície de segurança não é "site fora do ar", é "credencial do Perfil da Empresa exfiltrada".

---

## Hospedagem e renderização

### O acerto de base: PHP para multi-tenancy densa

PHP-FPM é *shared-nothing* e request-scoped — um site parado consome ~0 de RAM, o processo nem existe entre requisições. Node mantém um processo vivo por app: 500 sites parados custam 25–40 GB de RAM sem ninguém acessando nada.

Para multi-tenancy de altíssima densidade e baixo tráfego por tenant — o perfil exato de site de pequeno comércio — o modelo de processo do PHP é objetivamente o certo. Não é nostalgia; é o motivo de hospedagem compartilhada ter cara de PHP há 25 anos.

### `D-20` `[P]` — O site publicado é artefato de build estático

Conteúdo na fonte de verdade → builder renderiza HTML → servido por nginx/armazenamento de objeto + CDN.

Por quê:

- **Custo por tenant ~zero**, superfície de ataque ~zero.
- **Core Web Vitals excelentes.** Isso não é detalhe: o produto que consome o FlyGate vende otimização de presença digital, e Core Web Vitals é sinal de ranqueamento. Entregar site lento contradiz a proposta (ver `P-4`).
- **O motor de template roda uma vez por publicação**, não por visitante — o que dissolve a discussão de performance de template (ver `P-2`).
- **Publicar vira deploy:** histórico e **rollback de graça**. O guarda-corpo de "desfazer" passa a existir sem código extra.

O PHP não desaparece — fica onde é bom: **builder e proxy, centralizados**, em vez de N runtimes replicados por tenant.

**`[?]`** Confirmar se o FlyGate atual consegue gerar e publicar estático ou se só serve em tempo de requisição. Se conseguir, a transição é quase de graça.

### `D-21` `[P]` — Template e componente são declarativos, nunca código arbitrário

A ideia original era permitir classes PHP (escritas por script, por IA ou por devs terceiros) no estilo de componentes React, para comportamentos de exibição.

**O risco é maior do que parece neste modelo:** o FlyGate custodia o refresh token do Google do cliente. Um componente malicioso ou apenas mal escrito não derruba um site — **exfiltra a credencial do Perfil da Empresa, do Analytics e do Ads daquele negócio.** Componente gerado por IA executando no mesmo processo que guarda OAuth é uma combinação a evitar por completo.

Meio-termo que preserva a intenção: o componente declara **o que exibir, com qual dado, em qual layout**. Continua parecendo componente para quem cria, continua permitindo geração por IA, e não é execução de código. Lógica real vem de **biblioteca do próprio FlyGate, invocada por nome** — nunca escrita pelo autor do template.

---

## Dados

### `D-22` `[P]` — SQLite por tenant, não flat file nem MySQL compartilhado

O instinto original estava certo em duas coisas: banco de hospedagem compartilhada é ruim mesmo (superlotado, sem tuning, disputado), e array PHP em arquivo é rápido por causa do **OPcache** — compilado uma vez, servido de memória compartilhada.

A nuance que costuma passar batido: **o OPcache guarda o bytecode compilado, mas o array literal é reconstruído no heap a cada requisição.** Num arquivo com 10 mil produtos, esse custo é pago sempre, mesmo com cache quente.

Somando os problemas de flat file:

| Problema | Efeito |
|---|---|
| Sem índice | filtrar vira varredura completa |
| Escrita concorrente | exige `flock` + rename atômico |
| Reconstrução do array | custo por requisição proporcional ao tamanho |
| Fragmentação em muitos arquivos | esbarra em limite de inodes da hospedagem |

No conjunto, seria escrever um banco de dados — mal, e de novo.

**SQLite resolve os quatro de uma vez:** é **um arquivo só** (um inode), tem índice e transação de verdade, e em disco local é dramaticamente mais rápido que MySQL compartilhado — sem rede, sem socket, sem vizinho disputando. Catálogo por tenant é muita leitura e pouca escrita: quase o caso de uso ideal.

Com `D-20`, o SQLite nem entra no caminho da requisição — vira insumo do build.

**`[?]`** Verificar confiabilidade do locking do SQLite se o storage da hospedagem alvo for NFS.

---

## Domínio e DNS

### `D-24` `[P]` — Nunca ser o registrador

Domínio no nome do cliente, na conta dele, no cartão dele. Ser registrador é outro negócio — renovação, inadimplência, credenciamento — e um domínio que cai por falta de pagamento vira problema de quem hospeda.

### `D-25` `[P]` — DNS em duas etapas

**Etapa 1 — um registro só.** O proxy first-party precisa de um hostname no domínio do cliente (ex. `s.loja.com.br`). É *um* CNAME, não a zona inteira. Reversível, não encosta em e-mail, e já entrega o benefício técnico de first-party.

**Etapa 2 — assumir a zona, só com importação obrigatória.** Antes de qualquer troca de nameserver: ler a zona atual inteira, importar MX/SPF/DKIM/DMARC/subdomínios, exibir **diff antes-e-depois** ao cliente, e **bloquear a operação se não houver MX no destino**.

Reduzir o TTL 24h antes transforma um erro de 48 horas num erro de 5 minutos.

O motivo de a etapa 2 existir está em `P-3`: não gerenciar DNS **não** elimina o risco, apenas o transfere para quem não tem validação nem log.

### `D-23` `[P]` — Nunca rodar servidor de e-mail

Deliverability é especialidade em tempo integral. MX aponta para Google Workspace/Zoho e o FlyGate fica de fora. A obrigação dele é **preservar** o MX, não operá-lo.

Isso não é preferência: em hospedagem compartilhada, um tenant comprometido mandando spam coloca o bloco de IP em listas de bloqueio e **derruba o e-mail de todos os clientes do mesmo servidor**.

---

## Conteúdo, produtos e vendas

Princípio: **fonte de verdade num lugar; o site publicado é artefato de build.**

```
Painel de gestão            →  build  →  HTML estático + CDN
      ↑ fonte de verdade                      ↓
 catálogo, textos, preços          ilhas dinâmicas → API no FlyGate
                                                ↓
                                  checkout hospedado (gateway externo)
```

### `D-26` `[P]` — Preço vai no HTML estático, não no JavaScript

É o que alimenta dado estruturado de produto, rich results e o feed do Merchant Center — os três sofrem se o preço só chega por JS. Trocou preço, republica; publicação é barata (`D-20`).

Só o que é intrinsecamente dinâmico vira **ilha**: estoque em tempo real, carrinho, busca. Isso é pouco PHP no FlyGate, não um CMS inteiro.

### `D-27` `[P]` — Nunca tocar em dado de cartão

Checkout hospedado do gateway (Mercado Pago / Stripe / PagSeguro): redireciona e volta, PCI é problema deles. **Pix é obrigatório** no mercado brasileiro.

### `D-28` `[P]` — Não construir e-commerce completo

Carrinho, estoque, frete (CEP, correios, transportadora), cupom, devolução é ano de produto — e no Brasil existem Nuvemshop e Loja Integrada baratos. O diferencial do produto é inteligência de presença digital, não engine de loja.

- **Quem já tem loja:** integrar — ler o catálogo, gerar o feed do Merchant, otimizar.
- **Quem não tem:** catálogo estático + botão de Pix ou pedido por WhatsApp.

Isso entrega a maior parte do valor com uma fração do trabalho — e para boa parte do comércio local brasileiro converte melhor que carrinho, porque o cliente quer falar com alguém antes de comprar.

---

## Credencial Google — o ponto mais delicado do desenho

O modelo `[F]` é: **um projeto Google Cloud e um client ID por cliente**, credencial dele, chamada saindo do servidor dele. Nesse desenho a cota é dele, o IP é dele, e o Google vê N desenvolvedores independentes — que é o que de fato são.

**Onde esse modelo ganha:**

- **Raio de explosão.** Num modelo centralizado, uma suspensão do projeto da plataforma mata **todos** os clientes num dia. Aqui, cada um é independente.
- **Soberania real.** A plataforma some, o cliente continua funcionando.
- **Sem teto de cota agregada.** N projetos, N cotas.
- **Privacidade mais limpa** — a plataforma nunca custodia o dado Google do cliente.
- **O FlyGate vira protocolo, não prisão.**

**O gargalo real não é cota, é habilitação `[?]`:**

| Porta | Problema em escala |
|---|---|
| **Tela de consentimento OAuth** | Projeto de conta `@gmail.com` só pode ser "Externo". Em modo *Testing*, o **refresh token expira em 7 dias** — o dono reautorizaria toda semana. Publicar sem verificação exibe tela de "app não verificado" e impõe limite de usuários. Verificar exige política de privacidade, verificação de marca, vídeo e — em escopos restritos — avaliação de segurança anual paga |
| **API do Perfil da Empresa** | Allowlist **por projeto**, com revisão manual. Milhares de aprovações individuais não acontecem. O padrão que o Google espera é o oposto: **uma plataforma aprovada** atendendo muitos negócios |
| **Google Ads** | Developer token vinculado a conta de administrador, com aprovação e revisão de compliance. Mesmo problema |

Há ainda o atrito de onboarding: pedir a um comerciante que crie projeto no Google Cloud, ative APIs, configure tela de consentimento e gere credenciais é o fluxo mais técnico possível — justamente para o público que não domina isso.

### `D-31` `[P]` — Credencial híbrida

Mesmo caminho de código; muda só de onde vem o client ID.

| Modo | Credencial | Quando |
|---|---|---|
| **Padrão** | Projeto verificado e aprovado **da plataforma** | onboarding de um clique |
| **BYO** | Credencial **do próprio cliente** | soberania total, cota própria, exigência de porte |

Divisível por API: **Search Console e GA4** são viáveis em BYO (sem allowlist); **Perfil da Empresa e Ads** praticamente exigem o modelo de plataforma aprovada.

O FlyGate deve suportar os dois modos desde o início — é o que mantém a promessa de soberania sem exigir que todo comerciante vire desenvolvedor Google.

---

## Repositório e protocolo

### `D-29` `[P]` — Repositório separado do monorepo da plataforma

Motivo decisivo, e é de produto, não de ferramenta: **o FlyGate foi declarado um protocolo que terceiros implementam** `[F]`. Um componente que mora dentro do repositório de um dos seus consumidores não é padrão — é detalhe interno de implementação daquele consumidor, por mais que a documentação diga o contrário.

Reforços:

- **Ciclo de vida oposto.** A plataforma deploya no merge, uma instância, sob controle. O FlyGate é instalado em N servidores de cliente e **não pode ser atualizado à força**.
- **Devs terceiros** criando template não podem receber acesso ao código comercial da plataforma.
- **Abertura.** Para virar padrão, precisa ser ao menos source-available — e abrir subdiretório de monorepo privado é dor permanente. *(Resolvido: Apache 2.0, repositório público.)*
- **Segurança.** Custodia refresh token; auditoria e divulgação de vulnerabilidade são processos próprios.

O argumento contrário quase não existia: os benefícios do monorepo da plataforma são todos em formato TypeScript (pnpm workspaces, turbo, Biome, tipo compartilhado) e nenhum alcança PHP.

### `D-30` `[P]` — A especificação do protocolo mora aqui

O FlyGate é quem define o protocolo; cada consumidor gera seu cliente a partir da spec e vira só mais um consumidor.

Enquanto o contrato mudar toda semana, **não montar infraestrutura de pacote**: o consumidor copia o tipo gerado com um script de regeneração. Fronteira certa desde o dia 1, overhead quase zero.

---

## Premissas corrigidas

Registradas para **não voltarem**. Sem esta seção, a próxima pessoa (ou IA) reproõe alegremente o que já foi descartado.

### `P-1` — "Pulverizar IP através dos FlyGates evita limite de cota do Google"

A cota do Google é por **projeto / client ID**, não por IP. Num modelo centralizado, sair de 10 mil IPs não muda um número — e simular partes independentes seria evasão de cota, com risco de suspensão do projeto.

**Mas isso não se aplica ao modelo adotado:** com credencial por cliente, cada um tem cota própria e a questão não existe. A crítica valia para a suposição errada de um único client ID compartilhado.

### `P-2` — "Twig derruba o desempenho"

Falso. Twig compila para PHP nativo e guarda em cache; em produção um template compilado é essencialmente PHP puro, e o parse é pago uma vez. O que custa numa renderização PHP é bootstrap/autoload por requisição, N+1 no acesso a dados e não cachear a saída — nenhum deles é o motor de template.

Foi essa premissa que empurrou o desenho para classes PHP arbitrárias, que é o risco tratado em `D-21`. E com `D-20` (build estático) a questão é irrelevante: pode-se usar o motor mais expressivo disponível, porque ele roda uma vez por publicação.

### `P-3` — "Não encostar em DNS é mais seguro"

Falso-seguro. Se o FlyGate não gerencia DNS, alguém vai mexer na zona de qualquer jeito — o dono, um parente, o suporte da hospedagem antiga — **sem validação de MX, sem log e sem aviso**. O risco não desaparece: sai de onde há rede de proteção e vai para onde não há. Assumir o DNS com guarda-corpos (`D-25`) é mais seguro que deixar o leigo fazer sozinho.

### `P-4` — "Hospedagem compartilhada barata serve para quem vende SEO"

IP compartilhado com vizinho ruim **não** atrapalha ranqueamento — isso é mito já desmentido pelo Google. **Desempenho atrapalha:** Core Web Vitals é sinal de ranqueamento, e hospedagem compartilhada superlotada entrega TTFB ruim. Não é coerente entregar site lento e vender consultoria de otimização; o próprio diagnóstico acusaria o próprio servidor. Resolvido por `D-20`.

---

## A verificar antes de construir `[?]`

Nada aqui deve ser tratado como fato — políticas do Google mudam, e o conhecimento da IA que levantou estes pontos tem corte em maio/2026.

- **Verificação de app OAuth:** expiração de refresh token em modo *Testing*, limite de usuários para app não verificado, escopos que exigem avaliação de segurança paga.
- **Allowlist da API do Perfil da Empresa:** processo, prazo e se existe programa de parceiro/plataforma.
- **Developer token do Google Ads:** requisitos, níveis de acesso, prazo de aprovação.
- **SQLite sobre NFS** na hospedagem alvo — confiabilidade do locking.
- **Emissão de certificado SSL** para N domínios customizados — limites e automação.
- **Capacidade atual do FlyGate** de gerar e publicar estático.

---

## Em aberto

- **Quem instala o FlyGate no servidor do cliente?** Se houver um profissional certificado no meio, boa parte do atrito do modo BYO (`D-31`) deixa de ser problema.
- **Governança do projeto:** aceita contribuição externa? Como funciona o ecossistema de templates — repositório central, registro, ou livre?
- **Política de compatibilidade:** por quanto tempo uma versão instalada continua sendo suportada pelo protocolo?
