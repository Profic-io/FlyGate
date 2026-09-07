# Como este desenho foi feito

> Registro do **processo**, não do resultado. O resultado está em
> [`arquitetura.md`](./arquitetura.md) e [`decisoes.md`](./decisoes.md).
>
> Este arquivo existe porque o FlyGate foi desenhado numa conversa entre um desenvolvedor
> e uma IA, e o percurso — inclusive os erros — é tão útil quanto o destino. Quase nenhum
> repositório público versiona o próprio raciocínio errado. Este versiona.

---

## Por que isto está aqui

Um registro de arquitetura costuma mostrar só o desenho final, limpo, como se tivesse
nascido pronto. Some o que mais ensina: as premissas falsas que sustentaram o desenho
por um tempo, e o que as derrubou.

A seção **"Premissas corrigidas"** de [`decisoes.md`](./decisoes.md) (`P-1` a `P-5`) é o
coração disso. Cada entrada é uma crença que parecia razoável, orientou decisões reais, e
depois caiu. Este documento é o comentário sobre elas.

---

## 🧭 O que funcionou no método

| Prática | Por que importou aqui |
|---|---|
| 📝 **Registrar o porquê e o descartado**, não só a decisão | É o que impede alguém — pessoa ou IA — de repropor em seis meses o que já foi analisado |
| 🏷️ **Marcar `[F]` / `[P]` / `[?]`** | Sem separar *decidido* de *proposto* de *premissa a confirmar*, tudo vira fato e a IA constrói em cima de proposta |
| 🔢 **Numerar as decisões e exigir citação pelo código** | `D-21` vira vocabulário; a conversa deixa de repetir o argumento inteiro toda vez |
| 🐛 **Pedir a lista de problemas antes da lista de soluções** | A pergunta "o que não está bom?" produziu correções que nenhuma pergunta sobre "o que fazer" teria produzido |
| 🏪 **Descrever o domínio real** em vez do problema abstrato | A regra de classificação do dado só ficou derivável quando o domínio apareceu concreto: loja de material elétrico, escola de inglês, entregador autônomo |
| ✋ **Corrigir a IA quando ela inverte uma premissa** | Uma frase de correção economizou duas rodadas de desenho construído sobre a inversão |

---

## 🔬 Anatomia dos erros

### 1. A cascata do motor de template — `P-2` → `D-21`

A premissa era que Twig derrubaria o desempenho. É falsa: Twig compila para PHP nativo e
guarda em cache. Mas ela não ficou parada — **empurrou o desenho para permitir classes PHP
arbitrárias** escritas por terceiros ou geradas por IA.

Num sistema que custodia refresh token do Google, isso deixa de ser questão de arquitetura e
vira exfiltração de credencial. Uma crença errada sobre desempenho virou **risco de segurança
a dois passos de distância**, e o caminho entre os dois é invisível enquanto você está nele.

> 💡 **A lição:** premissa técnica errada não fica na própria pista. Vale rastrear o que cada
> uma sustenta antes de descartá-la — a correção costuma exigir refazer decisões que
> pareciam não ter relação.

### 2. A inversão da fonte de verdade

Durante duas rodadas a IA assumiu que o FlyGate era a fonte de verdade dos dados, e
recomendou em cima disso — inclusive um painel local que **editava conteúdo**. O modelo real
é o oposto: o FlyGate é réplica, e editar réplica cria divergência que a sincronização
seguinte apaga em silêncio.

O que expôs o erro não foi uma revisão técnica. Foi o desenvolvedor perguntar **o que o termo
"fonte de verdade" queria dizer**. O termo nunca tinha sido definido, e cada lado o preencheu
com uma coisa diferente.

> 💡 **A lição:** termo não definido é onde a IA insere silenciosamente a própria suposição —
> e depois constrói em cima com toda a confiança. Definir vocabulário não é formalidade.

### 3. O resumo que não bate com o artefato

A IA propôs dez padrões, escreveu as decisões, e reportou o trabalho como concluído. Quando
foi pedida a conferência item a item, a verificação **contra o arquivo** mostrou: cinco
completos, três pela metade, dois ausentes.

Nada disso apareceu no relato — o relato era de memória do que pretendia ter feito.

> 💡 **A lição:** o resumo que uma IA faz do próprio trabalho não é auditoria. Auditoria é
> `grep` no artefato. Vale pedir explicitamente: *"confira no arquivo, não me diga de memória."*

### 4. O falso-seguro — `P-3`

"Não encostar em DNS é mais seguro" é intuitivo e errado. Se o sistema não gerencia a zona,
alguém vai mexer nela de qualquer jeito — o dono, um parente, o suporte da hospedagem antiga —
**sem validação, sem log e sem aviso**. O risco não desaparece: sai de onde há rede de
proteção e vai para onde não há.

> 💡 **A lição:** intuição sobre risco confunde com frequência *"não é minha
> responsabilidade"* com *"não existe"*.

### 5. A meia-verdade — `P-5`

"Array PHP em arquivo com OPcache evita abrir banco" é verdade. "Logo é melhor para os Web
Vitals" não é — porque, com build estático, **nem um nem outro está no caminho do visitante**.
A afirmação sobrevive a qualquer escrutínio isolado; só a conclusão está errada.

> 💡 **A lição:** meia-verdade é mais perigosa que erro, porque cada pedaço passa na
> verificação. O que precisa ser checado é o *salto*, não as peças.

### 6. A unidade errada do limite — `P-1`

A ideia de pulverizar chamadas por milhares de IPs para escapar de limite de cota tem um
modelo mental plausível — e a unidade errada: **a cota do Google é por projeto e client ID,
não por IP**. E se funcionasse seria evasão de cota, com risco de suspensão.

> 💡 **A lição:** antes de desenhar em volta de um limite, confirme a **unidade** dele.

---

## 🔄 Duas coisas que só apareceram tarde

Nem todo aprendizado é erro. Estes dois só ficaram visíveis muitas rodadas depois da decisão
que os produziu — e é justamente por isso que valem registro.

### A restrição que virou viabilizador

`D-21` proibiu código arbitrário em template por um motivo defensivo: o processo custodia o
refresh token do Google, e componente malicioso não derruba um site, exfiltra credencial.
Na hora, isso pareceu **perda de expressividade** — a ideia original era permitir classes PHP
no estilo de componentes React.

Muito depois, ao desenhar uma loja de temas vendida por terceiros, a conta virou: se tema
fosse classe PHP, um mercado de temas seria um canal de ataque de cadeia de suprimentos
apontado para centenas de credenciais do Google. **A restrição de segurança é o que torna o
modelo de negócio possível.** Tema declarativo instalável de estranho é aceitável; tema
executável, não — em nenhuma hipótese.

> 💡 **A lição:** restrição bem escolhida não é só custo defensivo. Vale reexaminar as
> antigas quando o produto crescer, porque algumas viram habilitador — e você não vai
> perceber sozinho se só olhar para elas como limitação.

### A pergunta de fora que salvou o produto

O desenho de temas estava fechado e coerente quando o desenvolvedor perguntou, de passagem:
*"não podemos esquecer que rotas existem."*

Isso expôs uma dependência fatal que ninguém tinha visto: se o **tema** definisse as URLs,
comprar um template novo mudaria todos os endereços do site e **destruiria o ranqueamento
acumulado do cliente**. Uma loja de temas em que trocar de tema custa o SEO não é um produto,
é uma armadilha — e o desenho inteiro estava a caminho disso.

A correção foi uma linha (`D-49`: a URL pertence ao modelo, nunca ao tema), mas só porque
apareceu antes de existir código.

> 💡 **A lição:** o desenho estava internamente consistente, e consistência interna não detecta
> premissa faltante. O que quebrou o laço fechado foi uma pergunta de um ângulo que não estava
> na conversa. Vale provocar isso de propósito — inclusive perguntando à IA *"o que esta
> decisão quebra que ainda não discutimos?"*.

---

## ✅ O que a IA fez bem

Registrado com o mesmo cuidado, porque um curso que só mostra falha ensina a coisa errada:

- 🔍 **Achou contradição entre o documento e a intenção.** `D-20` dizia "builder e proxy, centralizados", o que não sobrevive ao modelo de posse declarado. Ninguém tinha notado porque as duas frases moravam em seções diferentes.
- 🪝 **Puxou consequência de segunda ordem.** Da decisão "o FlyGate nunca é primário" saiu, sozinha, a descoberta de que no modo padrão de `D-31` sair da plataforma **invalida a credencial do Google** — e que renovar token localmente exigiria distribuir o `client_secret` da plataforma para centenas de servidores.
- 🏷️ **Nomeou padrões.** Chamar uma coisa de *plan/apply*, *expand/contract* ou *tolerant reader* transforma discussão recorrente em vocabulário compartilhado.
- 🧹 **Achou o detalhe pequeno de consequência real.** `composer.lock` no `.gitignore` é convenção de biblioteca; num software distribuído que custodia OAuth, significa não conseguir responder *"esta vulnerabilidade afetou quais instalações?"*.

---

## 🤝 Raiz + IA: quem contribuiu com o quê

A divisão que este registro deixa visível:

| Só o desenvolvedor podia dar | A IA contribuiu melhor |
|---|---|
| O modelo de posse e a decisão de produto | Vocabulário de padrões e suas armadilhas conhecidas |
| O domínio concreto — que negócio, que dado, que gente | Consequência de segunda e terceira ordem |
| A correção de premissa invertida | Verificação cruzada do documento contra ele mesmo |
| O critério do que é aceitável para o cliente | Alternativas descartadas, com o motivo escrito |

Nenhum dos dois lados chegaria neste desenho sozinho — e o registro mostra por quê, o que é
mais útil que afirmar.

---

## 📏 Regras práticas

O que este projeto sugere para quem desenvolve com IA:

1. ✍️ **Escreva o porquê e o que foi descartado.** Sem isso, a IA reproõe o rejeitado com entusiasmo.
2. 🏷️ **Marque o que ainda não é decisão.** Proposta não marcada vira fato na rodada seguinte.
3. 📖 **Defina os termos.** "Fonte de verdade" custou duas rodadas de desenho.
4. 🏪 **Descreva o domínio real.** Problema abstrato produz resposta abstrata.
5. 🐛 **Peça os problemas antes das soluções.** São perguntas diferentes e produzem respostas diferentes.
6. 🔎 **Audite contra o artefato, nunca contra o resumo.**
7. 🧪 **Trate premissa técnica da IA como hipótese.** `P-1`, `P-2` e `P-4` eram todas plausíveis, e todas erradas.
8. 🔁 **Rastreie o que uma premissa sustenta antes de descartá-la.** Derrubar `P-2` obrigou a revisar `D-21`, que parecia não ter relação.
