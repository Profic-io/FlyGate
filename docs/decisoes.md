# Decisões de arquitetura — FlyGate

Registro das decisões técnicas do FlyGate, com o **motivo** de cada uma e as **alternativas descartadas**. O objetivo é que ninguém — pessoa ou IA — reproponha daqui a seis meses algo que já foi analisado e rejeitado.

> **Origem:** conversa exploratória fundador × IA em **2026-09-06**, revisada e ampliada em **2026-09-07**. Nada foi implementado ainda. As decisões de **produto** que motivaram estas escolhas vivem no repositório privado `Profic-io/proficio-webapp`, em `phases/p6-presenca-digital-flygate.md`; a numeração `D-n` é **compartilhada entre os dois arquivos** — `D-21` significa a mesma decisão nos dois lados.

> **`[!]` Numeração a conferir:** `D-32` a `D-46` foram atribuídos a partir do maior número em uso **neste** arquivo. Antes de considerar definitivos, verificar o maior `D-n` em uso em `Profic-io/proficio-webapp` e renumerar se houver colisão.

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

## Fonte de verdade e replicação

### `D-32` `[F]` — O FlyGate é réplica; a plataforma é a fonte de verdade

Fonte de verdade é **a cópia que ganha quando duas discordam**. Ela fica na plataforma consumidora — no banco dela, no armazenamento de objeto dela. O que existe no domínio do cliente é **réplica**, alimentada por replicação a partir da plataforma.

O FlyGate **nunca é promovido a primário**. Não existe emancipação, não existe resolução de conflito: a plataforma sempre ganha. Cliente que deixa de usar a plataforma atual precisa apontar **outra** — ou software próprio — para a mesma instância.

Isso divide o dado em três classes, e a divisão atravessa todo o resto:

| Classe | Verdade em | Exemplos |
|---|---|---|
| **Replicado** | plataforma | catálogo, textos, preço, configuração, mídia |
| **Nativo** | FlyGate | refresh token do Google, log de auditoria, fila, artefato de build |
| **Ao vivo** | plataforma, nunca gravado | estoque, disponibilidade, consulta de CEP |

A classe do meio é a que costuma ser esquecida: **o refresh token não é réplica de nada** — nasce e morre no domínio do cliente. É o único dado onde o FlyGate é a fonte de verdade, e é justamente o mais sensível. Isso dá uma propriedade operacional boa: réplica corrompida se resolve com ressincronização, então backup e cuidado se concentram num conjunto pequeno.

**O que acontece se a plataforma sair de cena:** o site continua no ar servindo a última publicação — é estático, não depende de ninguém. O proxy do Google continua respondendo. Mas nada é editado até que outra plataforma seja pareada. É esse o significado exato da soberania aqui.

**Alternativa descartada — promoção de réplica a primária.** Daria autonomia total ao cliente, ao custo de resolução de conflito, modo duplo de escrita e um painel de edição completo dentro do FlyGate. Rejeitada: dobra a superfície do software para um cenário de exceção, e o antilock-in sai mais barato por `D-40` (ler a réplica de volta faz parte da spec) e `D-41` (o pareamento é ato do dono, local).

### `D-33` `[F]` — Regra de classificação do dado

Aplicada nesta ordem:

1. **Dado pessoal de quem não é o dono do negócio → nunca replicado.** Aluno, comprador, profissional autônomo de entrega. Vale acima de todas as outras.
2. **Alimenta SEO, dado estruturado ou Merchant → replicado, sempre.** Preço nunca é ao vivo (`D-26`).
3. **Muda mais rápido que o ciclo de publicação → ao vivo**, com cache, TTL e resposta degradada — último valor conhecido em vez de erro.
4. **Nasce de ação do visitante → não repousa no FlyGate** (`D-37`).
5. **Segredo operacional da instância → nativo, nunca sobe.**

A regra 1 não é preciosismo jurídico. O FlyGate roda em hospedagem compartilhada paga pelo lojista: replicar para lá o cadastro de profissionais autônomos que atendem várias empresas faria o lojista virar controlador de dado pessoal de terceiro sem base legal, e espalharia esse cadastro por N servidores que ninguém audita. Esse dado fica na plataforma; o site no máximo pergunta *"entrega disponível nesse CEP?"*.

Aplicada a um catálogo típico de comércio local e escola:

| O quê | Classe | Como chega ao visitante |
|---|---|---|
| Artigo, post, página, landing page | replicado | HTML estático |
| Produto: ficha, preço, foto | replicado | HTML estático (`D-26`) |
| Estoque e disponibilidade | ao vivo | ilha, servida pelo FlyGate |
| Carrinho, pedido, pagamento | na plataforma | `D-37` |
| Profissional autônomo de entrega | nunca replicado | consulta ao vivo, se necessário |
| Curso: ementa e ordem das aulas | replicado | HTML estático |
| Vídeo público | só a referência | embed com fachada |
| Vídeo restrito | nunca no FlyGate | URL assinada emitida pela plataforma |
| Aluno, matrícula, progresso | nunca replicado | área logada na plataforma |
| Refresh token do Google | nativo | — |

### `D-34` `[F]` — Réplica precisa de reconciliação, não só de push

Réplica alimentada apenas por push **diverge**. Não é hipótese: o push se perde quando o servidor está fora, quando a hospedagem suspende por inadimplência, quando o DNS mudou, quando um erro de PHP engole a requisição.

Três mecanismos, obrigatórios desde o início:

- **Sequência por entidade.** Duas edições podem chegar fora de ordem e a antiga sobrescrever a nova. O FlyGate rejeita o que trouxer sequência menor que a que ele já tem.
- **Tombstone para deleção.** Produto apagado na plataforma cujo aviso se perdeu fica vivo no site para sempre. Ou o delete replica explicitamente, ou a ressincronização compara conjuntos inteiros.
- **Resumo periódico.** A plataforma manda contagem e digest por coleção; o FlyGate compara e pede ressincronização se diferir. Custa quase nada e é o que impede um site de ficar meses errado sem ninguém notar.

---

## Hospedagem e renderização

### O acerto de base: PHP para multi-tenancy densa

PHP-FPM é *shared-nothing* e request-scoped — um site parado consome ~0 de RAM, o processo nem existe entre requisições. Node mantém um processo vivo por app: 500 sites parados custam 25–40 GB de RAM sem ninguém acessando nada.

Para multi-tenancy de altíssima densidade e baixo tráfego por tenant — o perfil exato de site de pequeno comércio — o modelo de processo do PHP é objetivamente o certo. Não é nostalgia; é o motivo de hospedagem compartilhada ter cara de PHP há 25 anos.

Um esclarecimento que evita leitura errada do resto do documento: essa densidade é a visão do **hospedeiro**, que roda N instalações independentes no mesmo servidor. Dentro de uma instalação, tenant é sempre 1 — cada FlyGate atende uma empresa (`D-32`).

### `D-20` `[F]` — O site publicado é artefato de build estático

Conteúdo na fonte de verdade → builder renderiza HTML → servido por nginx/armazenamento de objeto + CDN.

Por quê:

- **Custo por tenant ~zero**, superfície de ataque ~zero.
- **Core Web Vitals excelentes.** Isso não é detalhe: o produto que consome o FlyGate vende otimização de presença digital, e Core Web Vitals é sinal de ranqueamento. Entregar site lento contradiz a proposta (ver `P-4`).
- **O motor de template roda uma vez por publicação**, não por visitante — o que dissolve a discussão de performance de template (ver `P-2`).
- **Publicar vira deploy:** histórico e **rollback de graça**. O guarda-corpo de "desfazer" passa a existir sem código extra.

O PHP não desaparece — fica onde é bom: **builder e proxy**, um de cada por instalação, em vez de um runtime por página servida. Nada disso é centralizado: os dois rodam no domínio do cliente.

**`[?]`** Confirmar se o FlyGate atual consegue gerar e publicar estático ou se só serve em tempo de requisição. Se conseguir, a transição é quase de graça.

### `D-35` `[F]` — Builder e runtime são dois programas com orçamentos opostos

`D-20` parte o FlyGate em duas aplicações que só compartilham o modelo de dados:

| | Builder | Runtime |
|---|---|---|
| Quando roda | uma vez por publicação | por requisição de ilha ou de proxy |
| Pode custar | segundos, dezenas de MB, motor de template completo | bootstrap próximo de zero |
| Entrada | dado replicado, confiável | internet aberta |

Tratar os dois com o mesmo framework é o erro clássico: ou o build fica anêmico, ou o proxy carrega um container de injeção de dependência inteiro para responder a uma consulta de estoque.

Consequência prática: o builder precisa ser **incremental e retomável**. Hospedagem compartilhada mata processo por `max_execution_time`, e um catálogo grande não constrói em 30 segundos — o build é fatiado numa fila (`D-36`) drenada por cron, com tarefa idempotente, porque cron em hospedagem barata dispara duas vezes.

### `D-21` `[F]` — Template e componente são declarativos, nunca código arbitrário

A ideia original era permitir classes PHP (escritas por script, por IA ou por devs terceiros) no estilo de componentes React, para comportamentos de exibição.

**O risco é maior do que parece neste modelo:** o FlyGate custodia o refresh token do Google do cliente. Um componente malicioso ou apenas mal escrito não derruba um site — **exfiltra a credencial do Perfil da Empresa, do Analytics e do Ads daquele negócio.** Componente gerado por IA executando no mesmo processo que guarda OAuth é uma combinação a evitar por completo.

Meio-termo que preserva a intenção: o componente declara **o que exibir, com qual dado, em qual layout**. Continua parecendo componente para quem cria, continua permitindo geração por IA, e não é execução de código. Lógica real vem de **biblioteca do próprio FlyGate, invocada por nome** — nunca escrita pelo autor do template.

O mecanismo: o template é uma **árvore declarativa interpretada**, e cada capacidade que ele invoca por nome vive num **registro em allowlist**. Três regras decorrem daí e não têm exceção: nada de `eval`, nada de `unserialize` sobre dado vindo de template, e nenhuma string de template virando `callable`.

O sandbox do motor de template **não** substitui isso: os do mercado já tiveram escapes, e o que está do outro lado aqui é o refresh token do cliente. Motor expressivo (Twig) fica para tema de primeira parte, onde o autor é o próprio projeto.

---

## Dados

### `D-22` `[F]` — SQLite por instalação, não flat file nem MySQL compartilhado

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

**SQLite resolve os quatro de uma vez:** é **um arquivo só** (um inode), tem índice e transação de verdade, e em disco local é dramaticamente mais rápido que MySQL compartilhado — sem rede, sem socket, sem vizinho disputando. Catálogo é muita leitura e pouca escrita: quase o caso de uso ideal.

Com `D-20`, o SQLite nem entra no caminho da requisição — vira insumo do build.

**`[?]`** Verificar confiabilidade do locking do SQLite se o storage da hospedagem alvo for NFS.

### `D-36` `[F]` — SQLite para tudo, com duas exceções que não são por desempenho

Refina `D-22`, que tratava só do catálogo. A pergunta ressurgiu para configuração e cache — casos em que array PHP com **OPcache** parecia ganhar — e a resposta é não.

Com `D-20`, quem responde ao visitante é HTML estático servido pelo servidor web: **nem SQLite nem arquivo PHP estão no caminho da requisição** de artigo, landing page ou ficha de produto. O armazenamento só aparece no caminho quente das ilhas e do proxy do Google, onde a diferença é fração de milissegundo.

Fica **SQLite para tudo**. Fora dele, apenas:

- **Arquivo de ignição**, fora do webroot: caminho do banco, chave de cifra, identificação da instância. É o que se precisa para *abrir* o banco cifrado — ovo e galinha, não otimização.
- **Log de auditoria em JSONL append-only**, porque o valor dele é sobreviver inclusive a um SQLite corrompido.

Ganho colateral que decidiu a questão: some a necessidade de contornar o `OPcache`. Ele serve bytecode velho por até `revalidate_freq` e, com `opcache.validate_timestamps=0`, para sempre — e `opcache_invalidate()` costuma estar desabilitado em hospedagem compartilhada. Contornar isso exigiria gravar `config.7.php` e mover ponteiro a cada escrita. **Num software que custodia OAuth, remover um mecanismo inteiro vale mais que a fração de milissegundo que ele economizaria.**

Três notas que importam mais que a escolha do formato:

- **Separar em poucos arquivos** — `content`, `runtime` (token e fila), `cache`. O lock do SQLite é por arquivo: um build longo escrevendo catálogo não pode travar o proxy lendo token.
- **`busy_timeout` definido**, senão escrita concorrente estoura `SQLITE_BUSY` de imediato.
- **Modo WAL** depende da verificação de NFS já listada.

O refresh token, mesmo em SQLite, é **cifrado em repouso por envelope**: cada segredo é cifrado com uma chave de dados, e a chave de dados é cifrada pela chave mestra que vive no arquivo de ignição. É isso que permite **rotacionar a chave mestra sem reescrever todo o conteúdo cifrado** — e rotação é requisito, não luxo, num parque que roda por anos.

A renovação do token acontece **dentro de transação, usando o próprio SQLite como mutex**. Dois processos renovando o mesmo token concorrentemente invalidam um ao outro: é o defeito clássico de proxy OAuth, não aparece em teste e só se manifesta em produção sob concorrência.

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

O enquadramento que sustenta esta decisão: **a engine de loja é da plataforma; o FlyGate é vitrine.** Compra e área logada acontecem lá (`D-37`), e logística — incluindo os profissionais autônomos de entrega — nunca é replicada para o domínio do cliente (`D-33`, regra 1).

### `D-37` `[F]` — Compra e área logada acontecem na plataforma

Carrinho, checkout, matrícula e aula restrita são área logada. Nada disso mora no domínio do cliente: acontece na plataforma, exposta como `loja.cliente.com.br` apontando por CNAME para a infraestrutura dela — mesmo mecanismo da etapa 1 de `D-25`, reversível e sem encostar em e-mail.

O visitante continua na marca; o cookie de sessão fica escopado nesse host e é servido pela plataforma; o FlyGate nunca o enxerga.

**Por quê, e é o ganho mais importante do desenho todo:** sem pedido, o FlyGate fica **somente-leitura para o público**. O único caminho de escrita vindo da internet aberta passa a ser o encaminhamento de medição, que não grava nada. Um servidor que custodia refresh token e não aceita escrita de visitante é dramaticamente mais fácil de defender — e não guarda dado pessoal, o que retira do lojista a obrigação de proteger endereço de comprador em hospedagem compartilhada.

Some junto a **fila de subida** que o desenho anterior previa: sem pedido nascendo aqui, nenhum dado precisa ser encaminhado de forma assíncrona e durável da instância para a plataforma. A fila continua existindo, mas só para trabalho interno — fatiar build (`D-35`) e renovar token.

**Alternativa descartada — área logada no domínio do cliente consumindo a API da plataforma.** O visitante não sairia do domínio principal, mas o cookie de sessão passaria a existir lá e o FlyGate ficaria no caminho do dado pessoal em trânsito. Não atinge o objetivo.

Sem custo de SEO: as páginas que ranqueiam continuam estáticas no domínio principal, e carrinho e checkout são `noindex` de qualquer forma. Puxa junto a emissão de certificado para o subdomínio — já listada nas verificações.

Vídeo restrito segue o mesmo princípio: o FlyGate nunca guarda nem proxia os bytes; a plataforma emite URL assinada de curta duração e o navegador busca direto. É uma exceção deliberada ao first-party — ele importa para dado e medição, não para bytes de mídia, e proxiar vídeo mataria a hospedagem compartilhada.

Formulário de contato, se existir, posta no FlyGate, que encaminha pelo lado servidor e **não grava em caso de sucesso**.

---

## Credencial Google — o ponto mais delicado do desenho

O modelo `[F]` é: **um projeto Google Cloud e um client ID por cliente**, credencial dele, chamada saindo do servidor dele. Nesse desenho a cota é dele, o IP é dele, e o Google vê N desenvolvedores independentes — que é o que de fato são.

**Onde esse modelo ganha:**

- **Raio de explosão.** Num modelo centralizado, uma suspensão do projeto da plataforma mata **todos** os clientes num dia. Aqui, cada um é independente.
- **Soberania real.** O cliente não fica refém de uma plataforma: domínio, hospedagem, credencial do Google e uma réplica completa dos dados são dele, e ele pode apontar outra plataforma — ou software próprio — para a mesma instância. O que ele **não** pode é operar sem plataforma nenhuma: sem uma, o site continua no ar servindo a última publicação, mas nada é editado. Ver `D-32`.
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

**Portabilidade `[?]` — os dois modos diferem em algo que a tabela acima não diz.** O refresh token é emitido para um client ID específico. No **modo padrão**, sair da plataforma **invalida a credencial**: a plataforma nova não tem o segredo do cliente OAuth da anterior, e o dono precisa refazer toda a autorização. No **modo BYO** a credencial sobrevive à troca. Isso interage direto com `D-32`, onde trocar de plataforma é a única saída do cliente.

Há um segundo lado, mais delicado: para renovar o token localmente o FlyGate precisa do `client_secret`. No modo padrão, isso significaria **distribuir o segredo OAuth da plataforma para centenas de servidores de cliente** — um único install comprometido vazaria a credencial de toda a plataforma. Saídas possíveis: renovar do lado da plataforma e entregar ao FlyGate apenas access token de curta duração, ou usar um tipo de cliente OAuth que dispense segredo. Verificar contra a política atual do Google antes de construir.

---

## Arquitetura interna

### `D-38` `[F]` — Portas e adaptadores; sem framework full-stack

O domínio não conhece Google, SQLite nem HTTP. Portas mínimas: `ContentRepository`, `TokenStore`, `CredentialProvider`, `GoogleClient` (uma por API), `Publisher`, `DnsProvider`, `Clock`, `AuditLog`.

Três forças concretas justificam, e nenhuma é pureza:

- **As APIs do Google mudam sem consultar ninguém.** Uma camada anticorrupção por API concentra a quebra num adaptador, e o domínio continua falando `Avaliacao`, `Local`, `Metrica`.
- **`D-31` já é uma Strategy.** "Mesmo caminho de código, muda só de onde vem o client ID" é a descrição de um `CredentialProvider` com duas implementações. Se isso vazar para o domínio, o modo BYO vira condicional espalhada por dezenas de arquivos.
- **Testabilidade sem rede.** Um framework que custodia OAuth precisa de suíte que roda offline, ou ninguém testa o caminho de erro.

**Sem framework full-stack** (Laravel, Symfony completo): peso de bootstrap no runtime e uma árvore de dependências que contradiz a regra de avaliar cada dependência num processo que guarda refresh token. Componentes avulsos e interfaces PSR, sim; PDO direto, sem ORM.

**Descartados junto:** DDD com agregado e evento, CQRS e event sourcing — cerimônia desproporcional ao tamanho do software; o que se quer de fato é log de auditoria append-only (`D-36`), que é outra coisa e muito mais barata. E Active Record, que acopla domínio a armazenamento justo onde builder e runtime leem o mesmo dado com necessidades opostas.

### `D-39` `[F]` — Plan/apply para toda operação mutante

`D-25` já descreve isso para DNS: ler o estado atual, exibir diff antes-e-depois, bloquear se faltar MX. Vale generalizar — a plataforma pede um **plano**, recebe o diff, e aplica citando o identificador do plano.

Dá de graça pré-visualização, auditoria e idempotência, e vale igual para publicar, trocar preço em lote e assumir zona. Aplicar o mesmo plano duas vezes não produz efeito duas vezes.

### `D-45` `[F]` — Estrutura interna: pipeline no builder, front controller no runtime

Fecha os dois últimos padrões do desenho que apareciam em [`arquitetura.md`](./arquitetura.md) sem decisão escrita.

**Builder — pipes and filters.** O build é uma sequência de estágios sobre a réplica: normalizar → resolver referência → renderizar → otimizar ativo → emitir. Cada estágio recebe e devolve dado, sem estado compartilhado. É o que torna o build **fatiável e retomável** (`D-35`): a fila guarda em que estágio parou, e o cron seguinte continua dali em vez de recomeçar.

**Runtime — front controller + middleware.** Um ponto de entrada só, com uma cadeia PSR-15 curta: autenticar → limitar taxa → rotear → despachar. São poucas rotas (protocolo, ilhas, medição, painel), e concentrar a entrada num lugar é o que permite garantir de forma auditável que **nenhuma delas grava dado de visitante** (`D-37`).

Sem framework HTTP completo: as interfaces PSR bastam, e a razão é a de sempre em `D-38` — árvore de dependência num processo que guarda refresh token.

### `D-44` `[F]` — Proteção de cota: balde de fichas e disjuntor, em SQLite

O risco de estourar cota não é receber `429` e tentar de novo. É **suspensão do projeto** — e no modo padrão de `D-31` um projeto suspenso derruba de uma vez todos os clientes que usam a credencial da plataforma.

Não há Redis na hospedagem alvo, então os dois mecanismos moram na base `runtime` do SQLite (`D-36`):

- **Balde de fichas por API**, para não estourar o limite quando a plataforma pede uma rajada de sincronização.
- **Disjuntor por API**: depois de N falhas consecutivas, para de chamar por um intervalo e responde com o último valor conhecido (`D-33`, regra 3). Sem ele, uma indisponibilidade do Google vira milhares de chamadas inúteis que contam contra a cota e atrasam a própria recuperação.

Ambos são por instalação, que aqui é o mesmo que por cliente (`D-32`).

### `D-46` `[F]` — Auditoria, reversibilidade e classificação determinística de risco

Nasce de requisito de consumidor registrado no [`AGENTS.md`](../AGENTS.md), e vale para qualquer plataforma porque a necessidade é a mesma em todas.

**Toda operação é auditável.** Quem aprovou, quando, o que mudou, como desfazer. O dono do negócio precisa conseguir ver o que foi feito na conta dele — **inclusive por um consultor terceiro agindo em nome da empresa**, que é o caso que mais dói se não houver registro. É o log append-only de `D-36`, com o autor da aprovação junto.

**Toda operação é reversível**, ou declara explicitamente que não é. Publicar já é (`D-43`); operação no Google precisa guardar o estado anterior no momento do apply, porque nem toda API do Google oferece histórico.

**Operação perigosa é identificável pelo protocolo.** Mudar nome, endereço ou categoria no Perfil da Empresa, trocar nameserver, excluir propriedade do Analytics — o protocolo marca essas operações para que o consumidor consiga avisar antes de agir.

A avaliação de risco é **determinística, por tabela — nunca julgamento de modelo.** Duas razões: o consumidor precisa poder confiar que a marcação é a mesma toda vez, e um classificador probabilístico no caminho de uma operação destrutiva é a mesma categoria de erro que `D-21` recusa em outro lugar. A tabela é parte da especificação, não detalhe de implementação.

O modo preview de `D-39` é a outra metade disso: *propor → o dono entende e aprova → aplicar*, nunca automático.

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

### `D-40` `[F]` — O protocolo é bidirecional, e ler a réplica faz parte dele

Além de escrever no FlyGate, a plataforma é **consultada** por ele — estoque, CEP, URL assinada de vídeo. E o FlyGate precisa saber **entregar a réplica de volta**.

Essa segunda parte é o mecanismo antilock-in de `D-32`. Se a plataforma nova só souber escrever, ela começa com banco vazio enquanto o site exibe conteúdo que ninguém mais consegue editar — e a migração passaria a depender de a plataforma antiga exportar os dados, exatamente o refém que `D-32` quer evitar. Com leitura na spec, migrar é apontar a plataforma nova para o domínio e deixá-la se semear sozinha.

Consequência para a especificação: **as duas direções são contrato público**. Se o caminho de volta virar canal específico de um consumidor, `D-29` e `D-30` caem — o FlyGate deixa de ser protocolo e vira módulo daquele consumidor.

Junto com isso, a **suíte de conformidade deixa de ser desejável e vira requisito**: "usar outra plataforma que integre" só existe se um terceiro conseguir implementar lendo a spec, sem ler o código do FlyGate.

E o protocolo é versionado **separado do software**: uma instalação pode ser FlyGate 3.4 falando protocolo 1.2. Sem isso, o parque desatualizado vira o teto de velocidade de todo consumidor.

**Descoberta de capacidade e leitura tolerante.** Como o parque nunca está atualizado (`D-42`), nenhum consumidor pode assumir o que a instância sabe fazer: ela **anuncia** versão do software, versão do protocolo e lista de capacidades, e o consumidor decide a partir disso — nunca a partir da versão que ele espera encontrar. Nas duas pontas vale **leitura tolerante**: ignorar campo desconhecido em vez de falhar. Sem isso, qualquer acréscimo à especificação quebra instalação antiga e vira mudança *major*, o que congela a evolução do protocolo.

---

## Ciclo de vida da instalação

### `D-41` `[F]` — Painel local: operacional, mais o pareamento

O FlyGate tem painel próprio, e ele **não edita conteúdo**. Editar réplica cria divergência que a próxima sincronização apaga em silêncio — o pior tipo de defeito, porque o usuário viu funcionar.

Escopo: estado da sincronização, publicar, rollback, credencial do Google, atualizar a instalação, e **gerenciar o pareamento com a plataforma**.

O pareamento é a única escrita, e é a peça central de `D-32`: quem autoriza trocar de plataforma **não pode ser a plataforma atual**, senão a incumbente veta a própria saída. Revogar e parear é ato do dono, local.

### `D-42` `[F]` — Atualização: muitos gatilhos, uma origem assinada

Disparar a atualização pode vir de vários lugares — painel da plataforma, painel local, cron, envio manual de arquivo. **Fornecer o pacote, não:** só artefato assinado do projeto FlyGate, verificado com chave pública **embutida no código já instalado**, nunca buscada junto com a atualização.

A regra é dura: **a plataforma consumidora dispara, jamais fornece.** Se ela empurra código, vira execução remota por desenho sobre o processo que guarda o refresh token — o risco que `D-21` gastou uma seção fechando — e cria um consumidor privilegiado, quebrando `D-30`.

O mesmo vale para o FlyGate baixar do repositório público: o que protege não é o repositório ser confiável, é a **assinatura**. Com ela, conta comprometida, sequestro de DNS ou espelho hostil não conseguem entregar código válido, e a origem pode até ser configurável. Sem ela, "baixa e desempacota" é porta dos fundos com boa intenção.

**Distribuição:** o servidor alvo normalmente não tem Composer nem SSH. O artefato é pacote com `vendor/` embutido, montado pela integração contínua. Por isso **`composer.lock` é versionado** — sem ele não se responde *"esta vulnerabilidade afetou quais instalações?"*, e `D-29` já assumiu que divulgação de vulnerabilidade é processo próprio daqui.

**Atualização automática só de correção de segurança: opcional, desligada por padrão.** Não contradiz "não pode ser atualizado à força", porque é o dono que liga — e é o que evita um parque de instalações vulneráveis rodando por anos.

### `D-43` `[F]` — Publicação, rollback e migração

Publicar grava um diretório novo endereçado por conteúdo e move um ponteiro; rollback move o ponteiro de volta. É assim que o "rollback de graça" prometido em `D-20` ganha mecanismo em vez de ficar só na intenção.

Aplicar versão nova segue o mesmo princípio: verificar assinatura → conferir compatibilidade → preservar a release anterior → desempacotar em diretório novo → mover ponteiro → migrar → verificar saúde → voltar sozinho se falhar.

Migração é **expand/contract**, em cadeia ordenada e idempotente aplicada a partir da versão que estiver instalada, seja ela qual for. Duas razões, e as duas são obrigatórias: o parque nunca está atualizado, e o rollback só funciona se o código anterior conseguir rodar contra o schema novo. Nunca escrever migração que só funcione partindo da versão imediatamente anterior.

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

### `P-5` — "Arquivo PHP com OPcache é mais rápido que SQLite e ajuda os Web Vitals"

Meia verdade que leva à conclusão errada. O array em arquivo realmente evita abrir banco — mas **com `D-20` nem um nem outro está no caminho do visitante**: a página é HTML estático servido pelo servidor web. A comparação só valeria para ilha e proxy, onde a diferença é fração de milissegundo, e o custo de contornar o `OPcache` supera o ganho. Resolvido por `D-36`.

O que de fato ameaça Web Vitals neste desenho é outra coisa: ilha chamando a plataforma ao vivo sem TTL (`D-33`, regra 3) e embed de vídeo de terceiro, que injeta ~1 MB de JavaScript — daí a fachada, miniatura estática que só carrega o player no clique.

---

## A verificar antes de construir `[?]`

Nada aqui deve ser tratado como fato — políticas do Google mudam, e o conhecimento da IA que levantou estes pontos tem corte em maio/2026.

- **Verificação de app OAuth:** expiração de refresh token em modo *Testing*, limite de usuários para app não verificado, escopos que exigem avaliação de segurança paga.
- **Allowlist da API do Perfil da Empresa:** processo, prazo e se existe programa de parceiro/plataforma.
- **Developer token do Google Ads:** requisitos, níveis de acesso, prazo de aprovação.
- **SQLite sobre NFS** na hospedagem alvo — confiabilidade do locking.
- **Distribuição do `client_secret`** no modo padrão de `D-31`: o que a política do Google permite, e se existe tipo de cliente OAuth sem segredo aplicável ao caso.
- **Emissão de certificado SSL** para N domínios customizados — limites e automação.
- **Capacidade atual do FlyGate** de gerar e publicar estático.

---

## Em aberto

- **Quem instala o FlyGate no servidor do cliente?** Se houver um profissional certificado no meio, boa parte do atrito do modo BYO (`D-31`) deixa de ser problema.
- **Governança do projeto:** aceita contribuição externa? Como funciona o ecossistema de templates — repositório central, registro, ou livre?
- **Política de compatibilidade:** por quanto tempo uma versão instalada continua sendo suportada pelo protocolo?
