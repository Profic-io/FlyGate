# Protocolo FlyGate

> **Ainda não especificado.** Este diretório existe porque `D-30` e `D-40` determinam que a
> especificação do protocolo mora aqui, e um contrato público sem lugar definido não é
> contrato. O que segue é o escopo do que precisa ser escrito, não a escrita.

O FlyGate define o protocolo; cada plataforma consumidora gera seu cliente a partir daqui e
vira só mais uma consumidora (`D-30`). Nenhuma parte deste contrato pode assumir qual
plataforma está do outro lado.

## O que precisa ser especificado

### ⬇️ Plataforma → FlyGate

- **Replicação de conteúdo** — com sequência por entidade e tombstone de deleção (`D-34`)
- **Resumo de coleção** — contagem e digest, para detectar divergência (`D-34`)
- **Plano e aplicação** — toda escrita tem contraparte em modo **preview**, que recebe a mudança pretendida, devolve o diff antes/depois e **não aplica nada** (`D-39`). É o que a plataforma mostra na tela de aprovação; sem isso não há *propor → aprovar → aplicar*.
- **Disparo de publicação** e de atualização — dispara, nunca fornece o pacote (`D-42`)

### ⬆️ FlyGate → Plataforma

- **Consulta ao vivo** — estoque, disponibilidade, CEP, URL assinada de mídia (`D-33`)
- **Encaminhamento de formulário**, sem gravação local (`D-37`)

### ↔️ Nas duas direções

- **Envelope de capacidade** — versão do software, versão do protocolo, lista de capacidades (`D-40`)
- **Leitura da réplica de volta** — o mecanismo antilock-in; sem ele, trocar de plataforma depende da boa vontade da plataforma antiga (`D-32`, `D-40`)
- **Pareamento e revogação** — autorizados localmente pelo dono, nunca pela plataforma atual (`D-41`)

## Regras que a especificação precisa respeitar

| | Regra | Decisão |
|---|---|---|
| 🔒 | Nenhum endpoint ou formato específico de uma plataforma | `D-29`, `D-30` |
| 🔢 | Protocolo versionado **separado** do software | `D-40` |
| 🤝 | Leitura tolerante nas duas pontas: ignorar campo desconhecido | `D-40` |
| 🚫 | A plataforma nunca entrega código executável | `D-42` |
| ✅ | Suíte de conformidade executável por terceiros — requisito, não desejo | `D-40` |
| 📜 | Toda operação auditável: quem aprovou, quando, o quê, como desfazer | `D-46` |
| ↩️ | Toda operação reversível, ou declarando explicitamente que não é | `D-46` |
| ⚠️ | Operação perigosa marcada por **tabela determinística**, nunca por julgamento de modelo | `D-46` |
