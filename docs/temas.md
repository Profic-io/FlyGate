# Escrevendo um tema para o FlyGate

> **Revisto por `D-58` (2026-11-26):** o site passou a ser montado pela plataforma, e o FlyGate só recebe o artefato pronto. Este formato (`.fg.html`) fica registrado como desenho, sem implementação prevista. Os princípios (`D-21`, `D-49`) continuam valendo para qualquer montador.

> Guia do autor: dev, designer ou IA. O **porquê** de cada regra daqui está em
> [`decisoes.md`](./decisoes.md) — principalmente `D-21`, `D-47`, `D-48` e `D-49`.
>
> **Estado: pré-implementação.** As decisões estão fechadas; nada foi construído.
> Nomes de comando e de campo podem mudar até existir código.

---

## Antes de tudo: qual é o seu caso?

| Você tem | Caminho | Nível |
|---|---|---|
| 🎨 Nada, vai começar do zero | tema nativo | 3 |
| 📄 HTML pronto e bonito | **anotar**, não converter | 2 |
| ⚛️ Build de Next/Astro/Vite com conteúdo no HTML | anotar o build | 2 |
| 🌐 Site em outra ferramenta que você quer manter | não faça tema — use o nível 0 | 0 |

Só o **nível 3** entra em loja de temas e permite trocar de tema sem retrabalho.

---

## Anatomia de um tema

```
temas/loja-clara/
├── tema.yaml                    ← manifesto
├── layouts/
│   └── base.fg.html
├── paginas/
│   ├── inicio.fg.html
│   ├── produto.fg.html          ← um arquivo, N páginas geradas
│   ├── listagem-produtos.fg.html
│   └── artigo.fg.html
├── componentes/
│   ├── cabecalho.fg.html
│   ├── card-produto.fg.html
│   └── rodape.fg.html
├── estilos/tema.css
└── ativos/
```

### O manifesto

```yaml
tema: loja-clara
versao: 1.2.0
modelo: 1                  # versão do modelo de conteúdo que consome — D-49
requer:
  tipos: [Produto, Artigo, Local]
  capacidades: [catalogo, blog]
regioes:                   # o que o dono pode configurar sem tocar no tema
  - chamada
  - destaques
```

`requer.capacidades` é o que impede um tema de loja de ser instalado numa instância
sem catálogo. A validação reprova antes de instalar, não depois.

---

## Uma página

```html
---
pagina: produto
requer:
  produto: Produto
---
<layout usa="base">
  <bloco nome="conteudo">
    <h1>{{ produto.nome }}</h1>
    <img src="{{ produto.foto | redimensionar: 800 }}" alt="{{ produto.nome }}">
    <p class="preco">{{ produto.preco | moeda }}</p>

    <ilha tipo="estoque" sku="{{ produto.sku }}" />

    {% se produto.descricao %}
      <div class="descricao">{{ produto.descricao | markdown }}</div>
    {% fim %}
  </bloco>
</layout>
```

⚠️ **Repare no que NÃO está aqui: a rota.** O tema declara que renderiza o tipo `Produto`;
**a URL vem do modelo de conteúdo** (`D-49`). Se o tema pudesse definir endereços, trocar de
tema mudaria todas as URLs do site e destruiria o ranqueamento do cliente. É a regra que mais
pega quem vem de outros geradores de site estático.

Por isso `produto.url` existe como campo: você **lê** a URL, nunca a define.

### Listagem e paginação

```html
---
pagina: listagem-produtos
requer:
  produtos: Lista<Produto>
---
<div class="grid">
  {% para produto em produtos %}
    <componente usa="card-produto" produto="{{ produto }}" />
  {% fim %}
</div>

<paginacao />
```

`<paginacao />` emite os links das páginas **pré-geradas** (`D-50`). Busca e filtro não são
paginação: são ilha, com `noindex`, porque combinação de filtro geraria explosão de URLs
quase idênticas.

---

## Um componente

```html
---
componente: card-produto
requer:
  produto: Produto
---
<article class="card">
  <a href="{{ produto.url }}">
    <img src="{{ produto.foto | redimensionar: 400 }}" alt="{{ produto.nome }}">
    <h3>{{ produto.nome }}</h3>
    <p class="preco">{{ produto.preco | moeda }}</p>
  </a>
</article>
```

`moeda` e `redimensionar` **não são seus**. São nomes do registro do FlyGate. Você invoca;
nunca implementa (`D-21`).

---

## O registro: tudo que existe para invocar

Um arquivo, legível por máquina, que é a lista **completa e finita** do que o tema pode usar:

```json
{
  "protocolo_tema": "1.0",
  "tipos": {
    "Produto": {
      "campos": {
        "nome": "texto", "slug": "texto", "url": "url",
        "preco": "moeda", "foto": "imagem", "sku": "texto",
        "descricao": "markdown"
      }
    }
  },
  "helpers": {
    "moeda":         { "entrada": "moeda",  "saida": "texto" },
    "markdown":      { "entrada": "markdown", "saida": "html" },
    "redimensionar": { "entrada": "imagem", "saida": "url",
                       "params": [{ "nome": "largura", "tipo": "inteiro" }] }
  },
  "ilhas": ["estoque", "busca", "cep"]
}
```

Se não está no registro, não existe. Essa é a fronteira de segurança inteira.

---

## O ciclo do autor

```
flygate tema:novo loja-clara          # esqueleto
flygate tema:validar                  # schema + registro + capacidades
flygate tema:previsualizar            # constrói com dado de exemplo e serve local
flygate tema:empacotar                # pacote instalável
```

O validador é **determinístico e pedagógico** — ele ensina a arquitetura pelo erro:

```
✗ componentes/card-produto.fg.html:6
    helper desconhecido: "formatarPreco"
    disponíveis para o tipo moeda: moeda, moeda_curta

✗ paginas/produto.fg.html:8
    campo inexistente: produto.estoque
    estoque é dado ao vivo (D-33, regra 3) — use <ilha tipo="estoque">

✗ tema.yaml:4
    modelo 1 declarado, instância fornece modelo 2
    campos removidos em 2: produto.codigo_antigo
```

---

## Escrevendo tema com IA

O ponto que faz isto funcionar não é o modelo ser bom — é a **superfície ser finita**.

*"Escreva PHP"* é um espaço infinito: o modelo inventa uma função que não existe e ninguém
descobre até produção. *"Monte uma árvore com estes nomes"* é um espaço fechado, publicado
como catálogo, e o validador reprova antes de qualquer coisa rodar.

O laço que converge:

1. dar ao modelo o `registro.json` e o schema do formato
2. gerar
3. `flygate tema:validar`
4. devolver o erro **literal** ao modelo
5. repetir

O erro é determinístico e cita nome e linha, então o passo 4 quase sempre resolve numa
tentativa. **A segurança não vem de confiar no autor — vem de o artefato ser conferível.**
Vale igual para IA e para pessoa cansada às onze da noite.

---

## O que um tema não pode fazer

| 🚫 | Por quê |
|---|---|
| Executar código | `D-21` — o processo guarda o refresh token do Google |
| Definir rota ou URL | `D-49` — URL é do modelo; senão trocar de tema quebra o SEO |
| Conter conteúdo | `D-32` — conteúdo vem da plataforma; tema tem zero dado |
| Ler dado que não declarou em `requer` | `D-48` — a declaração é também o grafo de dependência do build |
| Chamar rede durante o build | build precisa ser reprodutível e offline |
| Gravar qualquer coisa | `D-37` — nada de visitante repousa aqui |

O pior tema possível faz um site feio. É isso que torna uma loja de temas viável.

---

## Anotando HTML que você já tem

Não converta. **Anote** — o arquivo continua sendo HTML válido, abre no navegador, e um
designer ou uma IA edita depois.

```html
<div class="grid" data-fg-lista="produtos">
  <article class="card" data-fg-item>
    <h3  data-fg="produto.nome">Disjuntor 20A</h3>
    <p   data-fg="produto.preco|moeda">R$ 24,90</p>
    <img data-fg="produto.foto|redimensionar:400" src="exemplo.jpg">
  </article>
</div>
```

O builder toma o primeiro `data-fg-item` como molde, clona por produto e descarta o exemplo.
**Todo o resto do HTML passa intacto.** O conteúdo de exemplo vira o fallback visual.

O vocabulário é o mesmo do tema nativo: `produto.nome` é `produto.nome` nos dois. São duas
superfícies sobre um contrato só (`D-48`).

💡 **Rebuild externo não perde dado.** O export do Next/Astro é *entrada*; o site publicado é
*saída*; cada publicação reinjeta o catálogo a partir do banco. Produto nunca esteve no HTML,
então não há como perdê-lo. O que pode quebrar é a anotação, se a marcação mudar — e aí o
preview avisa *"0 produtos seriam inseridos"* antes de publicar.
