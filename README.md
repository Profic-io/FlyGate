# FlyGate

Framework PHP que hospeda o site de uma empresa e serve de **proxy first-party** entre plataformas de gestão e as APIs do Google — Perfil da Empresa, Search Console, Analytics, Merchant Center e Ads.

A ideia central é simples: **as credenciais e os dados ficam com o dono do negócio.** O FlyGate roda na hospedagem dele, no domínio dele; quem gerencia apenas conversa com essa instância. Se a plataforma de gestão sair de cena, o site continua no ar e o dono pode apontar outra plataforma — ou software próprio — para a mesma instância.

Foi desenhado para hospedagem compartilhada barata — o cenário real do pequeno e médio comércio, não o do datacenter.

## Estado

**Pré-implementação.** Ainda não há código — o que existe é o desenho, registrado com o raciocínio inteiro.

## Documentação

| | Documento | Para quem |
|---|---|---|
| 🏛️ | **[Arquitetura](./docs/arquitetura.md)** | quem quer entender **o que é e como se encaixa** — contexto, contêiner e componente, no modelo C4, com diagramas |
| 🧭 | **[Decisões](./docs/decisoes.md)** | quem quer saber **por que assim** — cada decisão com o motivo e as alternativas descartadas |
| 🔬 | **[Processo](./docs/processo.md)** | quem quer ver **como o desenho foi feito** — o método, os erros de raciocínio e o que os derrubou |
| 🎨 | **[Temas](./docs/temas.md)** | quem vai **escrever um tema** — formato, registro, ciclo de validação, e como anotar HTML que já existe |
| 🔌 | **[Protocolo](./docs/protocolo/)** | quem vai **implementar um consumidor** — escopo do contrato (ainda não especificado) |

O terceiro é incomum e proposital: o FlyGate foi desenhado numa conversa entre desenvolvedor
e IA, e as premissas falsas que orientaram o desenho por um tempo estão versionadas junto
com as que sobreviveram.

## Princípios

- **Soberania.** Domínio, hospedagem, credencial e uma réplica completa dos dados são do cliente. Nenhuma plataforma é intermediário obrigatório.
- **Protocolo aberto.** Qualquer plataforma que fale o protocolo serve — inclusive software local, sem nuvem no meio.
- **Superfície mínima.** Ele custodia credenciais OAuth de negócios reais; template é declarativo, não código executável.
- **Software distribuído.** Instalado em servidores que não controlamos. Versão antiga é cenário normal, não exceção.

## Licença

[Apache 2.0](./LICENSE)
