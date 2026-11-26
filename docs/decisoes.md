# Decisões de arquitetura — FlyGate

Registro das decisões técnicas do FlyGate, com o **motivo** de cada uma e as **alternativas descartadas**. O objetivo é que ninguém — pessoa ou IA — reproponha daqui a seis meses algo que já foi analisado e rejeitado.

> **Origem:** conversa exploratória fundador × IA em **2026-09-06**, revisada e ampliada em **2026-09-07**. Nada foi implementado ainda. As decisões de **produto** que motivaram estas escolhas vivem no repositório privado `Profic-io/proficio-webapp`, em `phases/p6-presenca-digital-flygate.md`; a numeração `D-n` é **compartilhada entre os dois arquivos** — `D-21` significa a mesma decisão nos dois lados.

> **Faixa de numeração:** `D-1` a `D-31` são legado compartilhado e significam o mesmo nos dois repositórios. De `D-32` em diante a faixa é **deste** repositório; a plataforma aloca a partir de `D-1000`. Assim o número segue globalmente único sem exigir consulta ao outro lado a cada decisão nova. *(Conferido em 2026-09-07: o maior `D-n` na plataforma era `D-31`, sem colisão com `D-32`–`D-56`.)*

## Marcação

- **`[F]`** — decisão do fundador. Está valendo.
- **`[P]`** — proposta ainda **pendente de aceite**. Não tratar como decidido.
- **`[?]`** — premissa a confirmar antes de construir em cima.

---

## O que é o FlyGate

Protocolo com duas implementações (`D-57`): **PHP**, para hospedagem compartilhada barata, e **Cloudflare**, na conta do próprio cliente. Serve o site da empresa, montado pela plataforma (`D-58`), e é **proxy first-party**: as credenciais ficam na infraestrutura do cliente, e as chamadas às APIs do Google saem de lá.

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

> **Revista por `D-58` (2026-11-26):** o builder sai do FlyGate e passa a ser da plataforma. Fica o registro do raciocínio.

`D-20` parte o FlyGate em duas aplicações que só compartilham o modelo de dados:

| | Builder | Runtime |
|---|---|---|
| Quando roda | uma vez por publicação | por requisição de ilha ou de proxy |
| Pode custar | segundos, dezenas de MB, motor de template completo | bootstrap próximo de zero |
| Entrada | dado replicado, confiável | internet aberta |

Tratar os dois com o mesmo framework é o erro clássico: ou o build fica anêmico, ou o proxy carrega um container de injeção de dependência inteiro para responder a uma consulta de estoque.

Consequência prática: o builder precisa ser **incremental e retomável**. Hospedagem compartilhada mata processo por `max_execution_time`, e um catálogo grande não constrói em 30 segundos — o build é fatiado numa fila (`D-36`) drenada por cron, com tarefa idempotente, porque cron em hospedagem barata dispara duas vezes.

E há um **segundo motivo, independente do primeiro**: saber *o que* regerar. Mudou o preço de um produto, regera a ficha dele e as listagens onde aparece; mudou o rodapé, regera tudo. Sem grafo de dependência, "incremental" vira apenas "rebuild completo picotado" — resolve o timeout e não resolve eficiência nenhuma. O grafo sai de graça da declaração `requer:` de `D-48`, que existe por outro motivo.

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

Só o que é intrinsecamente dinâmico vira **ilha**: estoque em tempo real, busca. Isso é pouco PHP no FlyGate, não um CMS inteiro.

O padrão tem nome — *islands architecture*, o mesmo de Astro e Eleventy: página estática com pontos isolados de JavaScript, em vez de um aplicativo inteiro no cliente.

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

## Apresentação, temas e rotas

### `D-47` `[F]` — Quatro níveis de integração, explícitos

A camada de apresentação pode vir de origens muito diferentes — tema escrito para o FlyGate, HTML pronto que o cliente já tinha, build de uma ferramenta externa, ou site que mora fora. Fingir que são equivalentes engana o cliente. São **níveis**, e cada um declara o que garante:

| Nível | O FlyGate recebe | Garante | Não garante |
|---|---|---|---|
| **0 · Só proxy** | nada — o site mora fora | proxy first-party, dados do Google, diagnóstico | nada da apresentação |
| **1 · Estático hospedado** | HTML pronto | publicação, rollback, CDN, Web Vitals | dado não entra no HTML |
| **2 · HTML anotado** | HTML + marcação | catálogo dinâmico, dado estruturado, Merchant | troca de tema é manual |
| **3 · Tema nativo** | árvore declarativa | tudo, incluindo troca de tema e loja | precisa estar no formato |

**O nível 0 existe de propósito.** Hospedar site e proxiar o Google são funções separáveis — a arquitetura já as separa em contêineres distintos (`D-35`). Um cliente pode instalar o FlyGate só pelo proxy e manter o site onde quiser, inclusive numa ferramenta de IA que ele já gosta. Isso derruba a barreira de adoção quase a zero, e reconhece uma realidade: ferramenta de fazer site tem dez concorrentes novos por ano; proxy first-party com credencial do dono não tem.

**Diagnóstico em vez de recusa.** O FlyGate verifica se o conteúdo indexável está no HTML publicado — se o preço não está lá, `D-26` foi quebrado, e com ele dado estruturado, feed do Merchant e ranqueamento. A verificação é determinística: abrir o arquivo e procurar. Quando falha, o FlyGate **aceita e reporta** em vez de bloquear: *"seu site não tem conteúdo no HTML, e isso o torna invisível para o Google"* é exatamente o que a plataforma consumidora existe para dizer.

**Sobre JavaScript de terceiro:** `D-21` **não** o proíbe. `D-21` proíbe código de terceiro no processo que guarda o token. React roda no navegador do visitante. E como `D-37` tirou área logada e dado pessoal do domínio do cliente, não há o que exfiltrar ali. Foi `D-37` que tornou este nível aceitável.

### `D-48` `[F]` — Um contrato, várias superfícies

O que o FlyGate executa é sempre a mesma **árvore declarativa** (`D-21`). O que muda é a superfície em que o autor escreve. Duas, para começar:

**Dialeto nativo** — para quem começa do zero. Parece template comum e compila para a árvore:

```html
<article class="card">
  <h3>{{ produto.nome }}</h3>
  <p class="preco">{{ produto.preco | moeda }}</p>
</article>
```

**HTML anotado** — para quem já tem o site pronto e bonito. Não se converte: **anota-se.**

```html
<div class="grid" data-fg-lista="produtos">
  <article class="card" data-fg-item>
    <h3 data-fg="produto.nome">Disjuntor 20A</h3>
    <p  data-fg="produto.preco|moeda">R$ 24,90</p>
  </article>
</div>
```

O builder toma o primeiro `data-fg-item` como molde, clona por produto e descarta o exemplo. **Todo o resto do HTML passa intacto**, e o conteúdo de exemplo continua servindo de fallback visual. O documento segue sendo HTML válido: abre no navegador, um designer edita, uma IA edita.

`moeda` e `redimensionar` **não são escritos pelo autor** — são nomes do registro em allowlist do FlyGate. O autor invoca, nunca implementa.

**Toda página e componente declara o que consome** (`requer: { produto: Produto }`). A declaração existe por segurança — o template só enxerga o que pediu — e paga uma segunda conta: é o grafo de dependência do build incremental (`D-35`).

**Por que isso funciona para IA, e é o ponto que justifica o formato:** a superfície é **finita e descritível**. "Escreva PHP" é um espaço infinito onde um modelo inventa uma função que não existe e ninguém descobre até produção. "Monte uma árvore com estes nomes" é um espaço fechado, publicado como catálogo legível por máquina, e o validador reprova antes de qualquer coisa rodar. **A segurança não vem de confiar no autor; vem de o artefato ser conferível.** Vale igual para IA e para dev humano cansado — e é a mesma tese de `D-46`.

**O dado nunca é gravado dentro do HTML.** O export externo é entrada, o publicado é saída, e cada publicação reinjeta o dado a partir do `content.sqlite`. Rodar de novo o build externo, trocar de ferramenta ou perder o artefato não perde produto nenhum: ele nunca esteve lá. O que pode quebrar é a anotação, se a marcação mudar — e aí o preview de `D-39` avisa *"0 produtos seriam inseridos"* antes de publicar, não depois.

### `D-49` `[F]` — O modelo é dono da estrutura; o tema é dono da aparência

Consequência que só apareceu quando as rotas entraram na conversa, e é pré-requisito para tudo no nível 3:

> **A URL pertence ao modelo de conteúdo, nunca ao tema.**

Se o tema decidisse os endereços, trocar de template mudaria todas as URLs do site e **destruiria o ranqueamento acumulado do cliente**. Uma loja de temas em que comprar um tema novo custa o SEO não é um produto, é uma armadilha.

Então: o modelo diz que produto mora em `/produtos/{slug}`; o tema diz apenas como a página se parece. Trocar tema muda pixel, nunca endereço.

Três mecanismos que decorrem:

- 🔗 **Slug é dado replicado**, vem da plataforma. Não é derivado do título no build — senão corrigir um erro de digitação no nome mudaria a URL.
- ↩️ **Mudou slug, emite 301.** O FlyGate mantém o mapa de redirecionamento e o materializa no build, em `.htaccess` ou equivalente da hospedagem.
- 🗺️ **Sitemap, canonical e paginação** saem do modelo, não do tema.

O modelo é **versionado**, com um conjunto padrão de **regiões nomeadas**. Tema declara a versão que consome e as regiões que usa; região que o tema novo não conhece degrada em silêncio em vez de perder configuração. É isso que faz a troca ser indolor.

**Troca de tema é plan/apply** (`D-39`) com rollback (`D-43`): pré-visualiza, mostra o diff, aplica, desfaz se ficou feio. O mecanismo já existe.

**Instalação de tema de origem externa** exige validação — componente inexistente, helper fora do registro, capacidade não atendida (tema de loja em instância sem catálogo) reprovam antes de instalar. Nenhuma origem é privilegiada no protocolo (`D-30`).

E o que torna uma loja de temas viável, em uma frase: **`D-21` é o que a permite existir.** Se tema fosse classe PHP, um mercado de temas seria um canal de ataque de cadeia de suprimentos apontado para centenas de credenciais do Google. Tema declarativo não tem onde esconder exfiltração — o pior tema possível faz um site feio.

### `D-50` `[F]` — Roteamento: o arquivo resolve primeiro, o PHP pega o que sobra

> **Alcance (`D-57`):** só a implementação PHP. Na de Cloudflare, o Pages serve o arquivo e o Worker responde ao resto.

O servidor web tenta o disco antes de qualquer coisa; só o que não existe como arquivo chega ao runtime. A esmagadora maioria do tráfego nunca toca PHP.

| Rota | Quem responde |
|---|---|
| `/`, `/produtos/disjuntor-20a/` | arquivo estático |
| `/produtos/pagina/2/` | arquivo estático **pré-gerado** |
| `/busca?q=…`, filtros | ilha, no runtime, `noindex` |
| `/api/…` — estoque, CEP | ilha, no runtime |
| `POST /formulario/…` | runtime: encaminha, não grava |
| `/s/…` | proxy de medição |

**Paginação é pré-gerada; busca e filtro são ilha.** Não é preferência técnica, é SEO: página de paginação é URL legítima, com produtos únicos, que deve existir no disco e se autocanonicalizar. Combinação de filtro, não — geraria explosão de URLs quase idênticas, queimando orçamento de rastreamento e criando conteúdo duplicado.

**Parâmetro de GET nunca muda o arquivo servido.** Se um parâmetro mudaria o conteúdo indexável, ele deveria ser uma rota pré-gerada.

**POST é permitido, e é sempre encaminhamento ou consulta — nunca persistência.** Formulário de contato, CEP, cálculo de frete. Preserva a invariante de `D-37`. Três coisas vêm junto e não são opcionais:

- 🚫 **Sem buffer em caso de falha.** Plataforma fora do ar, o POST devolve erro e o site oferece o caminho de WhatsApp (`D-28`). Bufferizar significaria dado pessoal em repouso aqui, e a invariante *"nenhum dado pessoal repousa no FlyGate"* vale mais que a conveniência — invariante absoluta se audita, invariante com exceção não.
- 🐌 **Limite de taxa obrigatório.** Endpoint POST em site estático é alvo de spam. Os contadores são operacionais, não dado de visitante, e ficam em `runtime.sqlite` junto com os de `D-44`.
- 🛡️ **Verificação de origem** e desafio antisspam fornecido pela plataforma.

**Uma página só, sem rotas, é legítimo** — e o diagnóstico aponta o custo: *"seu site tem 1 URL; seus 40 produtos não têm página própria e não podem ranquear individualmente."*

### `D-51` `[F]` — Fronteira do SEO: estrutural aqui, estratégico na plataforma

| Aqui — o FlyGate **garante** | Na plataforma — ela **decide** |
|---|---|
| URL estável, 301, sitemap, canonical | palavra-chave e intenção |
| paginação, dado estruturado, feed do Merchant | o que escrever, que produto destacar |
| conteúdo presente no HTML, Core Web Vitals | análise de concorrente, calendário |

As duas metades precisam uma da outra e nenhuma substitui a outra. Se o FlyGate opinar sobre conteúdo, vira ferramenta de marketing de um consumidor específico e perde a neutralidade de `D-30`. Se ele não garantir a estrutura, nenhuma estratégia funciona — e o diagnóstico da plataforma acabaria acusando o próprio servidor, que é o problema de `P-4`.

---

## Busca e visibilidade

`D-51` traçou a fronteira: estrutural é garantia do FlyGate, estratégico é decisão da plataforma. Esta seção é o conteúdo do lado de cá.

### `D-52` `[F]` — SEO estrutural é teste de build, não checklist humano

> **Revista por `D-58` (2026-11-26):** o teste passa a ser obrigação do montador da plataforma; o FlyGate confere o manifesto e a assinatura do artefato.

Com build estático (`D-20`), tudo que é estrutural pode ser **emitido e verificado por máquina** antes de o site existir. Deixa de ser lista que alguém confere e vira parte da publicação.

**O que o build emite**, a partir do modelo — nunca do tema (`D-49`):

| Artefato | Observação |
|---|---|
| `<title>` e `meta description` | por página; conteúdo vem do modelo |
| `link rel=canonical` | autocanonical, inclusive nas páginas de paginação |
| Open Graph e Twitter Card | com imagem dimensionada |
| `sitemap.xml` | com `lastmod` **verdadeiro**, do `updated_at` do conteúdo — nunca a data do build |
| `sitemap-imagens.xml` | relevante para comércio com foto de produto |
| `robots.txt` | inclusive as diretivas de rastreador de IA (`D-53`) |
| JSON-LD | `D-52.1` abaixo |
| Mapa de 301 | materializado em `.htaccess` ou equivalente (`D-49`) |
| Feed do Merchant Center | `D-26` |

**O que o build valida**, com o publish avisando ou bloqueando:

- ❌ página sem `title` ou com `title` duplicado
- ❌ página sem `h1`, ou com mais de um
- ❌ imagem sem `alt`, sem `width`/`height`
- ❌ JSON-LD inválido, ou que não satisfaz os campos obrigatórios do tipo
- ❌ link interno quebrado, redirecionamento em cadeia, laço de redirecionamento
- ❌ `canonical` apontando para URL que não existe no build
- ❌ conteúdo indexável ausente do HTML (`D-47`)
- ⚠️ `meta description` faltando, duplicada, ou fora de faixa razoável

**Três defeitos de infraestrutura que site estático produz sozinho** e precisam ser tratados no build, não deixados para o servidor:

- 🚫 **Soft 404.** Página inexistente devolvendo `200` com uma tela bonita é o pior caso: o Google indexa lixo. Precisa devolver `404` de verdade, e `410` para o que foi removido de propósito.
- 🔀 **Canonicalização de host e de barra final.** `www` e sem `www`, `/produtos/x` e `/produtos/x/`, `http` e `https` — escolher uma forma e emitir `301` das outras. Não fazer isso é a origem clássica de conteúdo duplicado.
- 🔒 **HTTPS obrigatório**, com redirecionamento e HSTS.

#### `D-52.1` — Dado estruturado sai do modelo, validado no build

JSON-LD é o mesmo artefato que serve a busca tradicional e a busca generativa (`D-53`): é o dado do negócio em forma legível por máquina. Sai do modelo de conteúdo, nunca do tema, e é validado contra os campos obrigatórios de cada tipo antes de publicar.

Tipos que importam para o público-alvo: `LocalBusiness` (com `NAP` e horário), `Product` com `Offer` e preço, `Article`, `BreadcrumbList`, `FAQPage`, `Organization`.

**Multi-idioma e `hreflang` não estão previstos** e são mudança do modelo de conteúdo, não do tema.

### `D-53` `[F]` — GEO: o que é estrutural, e o que ainda é especulação

Otimização para busca generativa não é campo assentado. A parte estrutural é sólida; o resto circula como boa prática sem evidência forte, e está marcado como tal.

**O que é sólido, e já foi decidido por outro motivo:**

- 📄 **Conteúdo no HTML, sem depender de JavaScript.** Os rastreadores de IA em geral **não executam JS**. A decisão tomada em `D-26` e `D-47` por causa de dado estruturado e Merchant paga de novo aqui, inteira. É a razão mais forte para não aceitar SPA de conteúdo vazio.
- 🧱 **Estrutura semântica de verdade** — hierarquia de cabeçalho correta, lista, tabela. Modelos de linguagem fatiam documento em trechos; documento bem estruturado fatia melhor e é citado com mais precisão.
- 🗂️ **JSON-LD** (`D-52.1`) — é literalmente "dados organizados para a máquina entender rápido".
- 📅 **Autoria e datas reais** — `datePublished`, `dateModified` verdadeiros, autor identificado. São os sinais estruturais de E-E-A-T que dá para garantir; o resto de E-E-A-T é reputação, e reputação não se emite no build.

**Diretiva de rastreador de IA é escolha explícita do dono.** `GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `CCBot`, `Applebot-Extended` e afins entram no `robots.txt` — permitir dá visibilidade em resposta de IA, bloquear protege o conteúdo. Não existe padrão certo: **o FlyGate pergunta e registra**, com o padrão em permitir, porque o cliente deste produto quer ser encontrado.

> ⚠️ **A lista de rastreadores é dado replicado, não código.** Ela muda mais rápido que o ciclo de release, e o parque instalado nunca está atualizado (`D-42`). Vale a regra geral: **o que muda mais rápido que a release é dado, não código** — o mesmo já vale para a tabela de risco de `D-46`.

**Marcado `[?]`, porque pode não sobreviver ao próximo ano:**

- `llms.txt` — convenção emergente, não oficial, adoção incerta. É barato emitir e talvez não sirva para nada.
- Formato de conteúdo "citável" — resposta direta no começo, FAQ, definição de termo. Plausível, sem evidência sólida, e é conteúdo: **decisão da plataforma, não do FlyGate** (`D-51`).
- Menção de marca em múltiplas fontes é off-site por definição — não há nada que o FlyGate emita que produza isso.

### `D-54` `[F]` — Consistência entre o site e o Perfil da Empresa

Este é o único item desta seção que **nenhuma outra ferramenta consegue fazer**, e é consequência direta da arquitetura: o FlyGate constrói o site *e* proxia o Perfil da Empresa. Ele tem os dois lados.

Então ele compara e reporta divergência:

| Compara | Contra |
|---|---|
| `NAP` — nome, endereço, telefone | o cadastro do Perfil da Empresa |
| Horário de funcionamento | idem |
| Categoria e descrição | idem |
| Produtos do catálogo | feed do Merchant e produtos do Perfil |

`NAP` inconsistente é um dos erros mais comuns e mais caros de SEO local — e é exatamente o público deste produto. Um endereço escrito de duas formas diferentes divide sinais entre duas entidades aos olhos do Google.

A comparação é **determinística e reportada, nunca corrigida sozinha**: alterar nome, endereço ou categoria no Perfil da Empresa é operação perigosa por `D-46`, então entra no fluxo *propor → o dono aprova → aplicar*.

### `D-55` `[F]` — Desempenho é responsabilidade do build

> **Revista por `D-58` (2026-11-26):** o build agora é da plataforma, e o orçamento de desempenho vai junto.

Core Web Vitals é sinal de ranqueamento, e `P-4` já registrou que entregar site lento contradiz vender otimização. Com build estático, quase tudo é decidido no build:

- 🖼️ **Imagem** — `width`/`height` explícitos (é a causa dominante de CLS), formato moderno com fallback, `loading="lazy"` fora da primeira dobra e **nunca** na imagem principal, `fetchpriority` na LCP. O helper `redimensionar` de `D-48` emite dimensão junto, para o autor não ter como esquecer.
- 🔤 **Fonte auto-hospedada**, com `preload` e `font-display: swap`. Google Fonts é requisição de terceiro — incoerente num projeto cuja tese é first-party, e um salto de conexão a mais no caminho crítico.
- 🎨 **CSS crítico embutido**, resto adiado. Só é viável porque o build sabe qual página está gerando.
- 📦 **Ativo com nome derivado do conteúdo** e cache imutável; HTML com cache curto. Compressão pré-gerada no build, não por requisição.
- 🚫 **Sem JavaScript de terceiro por padrão.** Cada script externo entra como decisão consciente, com o custo medido.

O orçamento é verificado no build: página que ultrapassa o limite de peso ou de requisição gera aviso no preview.

### `D-56` `[F]` — Publicar notifica quem indexa

A publicação já é um evento com momento definido (`D-43`). Encaixar a notificação de indexação nela é quase de graça, e é precisamente o trabalho repetitivo que ninguém faz à mão:

- 📤 **Sitemap enviado ao Search Console** pela API, na credencial do próprio cliente (`D-31`)
- ⚡ **IndexNow** para os buscadores que o suportam
- 📥 **Leitura de volta**: erro de cobertura, página excluída, problema de dado estruturado — puxados do Search Console e devolvidos à plataforma como diagnóstico

A leitura de volta é o que fecha o laço: o FlyGate publica, pergunta ao Google o que deu errado, e a plataforma transforma isso em tarefa para o dono. Sem ela, a integração com o Search Console é só um envio de sitemap.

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

> **Revista por `D-58` (2026-11-26):** a parte do builder sai do FlyGate. O front controller continua valendo para a implementação PHP (`D-57`).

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

### `D-57` `[F]` — Duas implementações do mesmo protocolo: PHP e Cloudflare

*2026-11-26.* O FlyGate deixa de ser "um framework PHP" e passa a ser **um protocolo com duas implementações oficiais**, as duas mantidas e funcionando: quem tem hospedagem compartilhada usa a de PHP, quem prefere a conta Cloudflare usa a de Cloudflare. Nenhuma substitui a outra.

| | FlyGate para PHP | FlyGate para Cloudflare |
|---|---|---|
| Onde roda | hospedagem compartilhada do cliente | conta Cloudflare do cliente |
| Serve o site | servidor web (Apache/nginx), arquivo estático | Cloudflare Pages |
| Proxy | PHP, front controller PSR-15 (`D-45`) | Worker, com Hono |
| Armazenamento | SQLite por instalação (`D-22`, `D-36`) | SQLite do Durable Object |
| Token cifrado | envelope + SQLite | envelope + Durable Object; chave mestra em Secret do Worker |
| Renovação do token sem corrida | transação no SQLite como trava | o Durable Object atende um pedido por vez |
| Tarefas periódicas | cron | Cron Triggers |

**O que existe uma vez só:** o protocolo (`D-30`), a **suíte de conformidade** e o site publicado (`D-58`). A suíte roda **de fora, pela rede**, contra qualquer implementação: é ela que garante que as duas se comportam igual. Implementação que não passa nela não é FlyGate.

**O que existe duas vezes:** o proxy e o recebimento do site. É a parte pequena. Cada uma segue o mesmo desenho de portas e adaptadores (`D-38`); o núcleo é escrito em cada linguagem, sem tentar compartilhar código entre PHP e TypeScript.

**Nomes.** O projeto e o protocolo são **FlyGate**. As implementações levam o nome de onde rodam: *FlyGate para PHP*, *FlyGate para Cloudflare*. Descartados: "FlyGate Next" (o proxy não é Next, e o nome envelhece se o montador trocar de framework) e "FlyGate Cloud" (soa como serviço hospedado pela plataforma, o contrário do modelo de posse).

**Repositório.** Um só, com pastas por implementação:

```
FlyGate/
├── protocolo/       contrato (hoje em docs/protocolo)
├── conformidade/    testes contra qualquer implementação
├── php/             nucleo/ portas/ adaptadores/ entrada/
├── cloudflare/      nucleo/ portas/ adaptadores/ entrada/
└── docs/            desenho e decisões, comuns às duas
```

Separar em repositórios só se uma das implementações crescer a ponto de justificar.

**Decisões continuam num arquivo só.** Este `decisoes.md` não é dividido por implementação: duas cópias viram duas verdades. O alcance de cada decisão:

| Alcance | Decisões |
|---|---|
| **Todas** | `D-20`, `D-21`, `D-23`–`D-34`, `D-37`, `D-39`–`D-43`, `D-46`–`D-49`, `D-51`–`D-56` |
| **Princípio comum, mecanismo PHP** | `D-22` e `D-36` (SQLite), `D-38` (portas comuns; "PSR, PDO, sem framework full-stack" é PHP), `D-44` (limitador comum; "em SQLite" é PHP), `D-45` (front controller) |
| **Só PHP** | `D-50` (roteamento: o arquivo primeiro, o PHP pega o resto) |
| **Revistas por `D-58`** | `D-35`, `D-45` (parte do builder), `D-52`, `D-55` |

**Por que não Nest (nem framework grande) no Worker.** Depende de APIs do Node que o Worker não tem, estoura o limite de tamanho do plano grátis e pesa na partida, que no Worker se paga a cada pedido frio. É a mesma razão de `D-38`: árvore de dependência no processo que guarda refresh token. Pelo mesmo motivo, as APIs do Google são chamadas com `fetch` sobre a REST, sem a biblioteca `googleapis`.

**A chamada para o Google sai dos IPs da Cloudflare**, compartilhados por muitas contas, e não de um IP do cliente. Não muda nada que importe: a cota é por projeto/client ID, não por IP (`P-1`). O que dá a independência é a credencial e o projeto do cliente (`D-31`), e isso não muda.

**Conexão.** A plataforma chama o FlyGate com pedido assinado (HMAC com carimbo de tempo, contra repetição); pedido sem assinatura é recusado. A resposta volta no mesmo pedido.

### `D-58` `[F]` — A plataforma monta o site; o FlyGate recebe o artefato pronto e o serve

*2026-11-26.* Com duas implementações (`D-57`), manter um montador de site dentro de cada uma seria manter dois motores de tema iguais em duas linguagens, e cada tema novo teria que funcionar nos dois. É aí que uma das versões fica para trás.

**Decisão:** quem monta o site é a **plataforma consumidora**. O FlyGate recebe o **artefato estático pronto e assinado** pelo protocolo e o publica: na de PHP, num diretório novo com troca de ponteiro (`D-43`); na de Cloudflare, por deploy no Pages. O cliente das duas implementações recebe o mesmo site.

- **O protocolo define o formato do artefato** (arquivos, manifesto, assinatura), não a ferramenta que o gera. Cada plataforma escolhe a sua.
- **O que sai do FlyGate:** o builder de `D-35` e a parte de builder de `D-45`. O FlyGate fica só com o runtime: servir, proxy, ilhas, painel local.
- **O que muda de lugar, sem perder valor:** os testes de SEO estrutural (`D-52`) e o orçamento de desempenho (`D-55`) passam a ser obrigação do montador da plataforma. O FlyGate ainda confere o manifesto e a assinatura antes de publicar, e recusa artefato inválido.
- **Temas:** os princípios continuam valendo para qualquer montador (tema declarativo, `D-21`; URL do modelo, `D-49`). O formato `.fg.html` de [`temas.md`](./temas.md) fica registrado como desenho, sem implementação prevista.
- **Ganho colateral:** acaba o build fatiado por cron na hospedagem compartilhada (`D-35`), que existia para driblar o `max_execution_time`.
- **Soberania:** igual. Sem plataforma pareada, o site continua no ar com a última publicação, e nada é editado nem remontado, que já era o que o desenho dizia.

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
- **`llms.txt` e formatos "citáveis"** (`D-53`): convenção emergente sem adoção comprovada — reavaliar antes de investir.
- **Lista de rastreadores de IA** (`D-53`): muda rápido; confirmar o mecanismo de atualização como dado replicado.
- **Distribuição do `client_secret`** no modo padrão de `D-31`: o que a política do Google permite, e se existe tipo de cliente OAuth sem segredo aplicável ao caso.
- **Emissão de certificado SSL** para N domínios customizados — limites e automação.
- **Capacidade atual do FlyGate** de gerar e publicar estático.
- **Cloudflare (`D-57`):** Durable Object com SQLite no plano grátis; limite de tamanho do Worker no grátis com o núcleo e os adaptadores do Google; deploy do artefato no Pages pela API com token da conta do cliente, de escopo mínimo; limites de build e de deploy por conta.
- **Formato do artefato (`D-58`):** manifesto, assinatura e tamanho máximo que caibam nas duas implementações (upload para hospedagem compartilhada e deploy no Pages).

---

## Em aberto

- **Quem instala o FlyGate no servidor do cliente?** Se houver um profissional certificado no meio, boa parte do atrito do modo BYO (`D-31`) deixa de ser problema.
- **Governança do projeto:** aceita contribuição externa? Como funciona o ecossistema de templates — repositório central, registro, ou livre?
- **Política de compatibilidade:** por quanto tempo uma versão instalada continua sendo suportada pelo protocolo?
