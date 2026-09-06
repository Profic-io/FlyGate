# FlyGate

Framework PHP que hospeda o site de uma empresa e serve de **proxy first-party** entre plataformas de gestão e as APIs do Google — Perfil da Empresa, Search Console, Analytics, Merchant Center e Ads.

A ideia central é simples: **as credenciais e os dados ficam com o dono do negócio.** O FlyGate roda na hospedagem dele, no domínio dele; quem gerencia apenas conversa com essa instância. Se a plataforma de gestão sair de cena, o negócio continua funcionando.

Foi desenhado para hospedagem compartilhada barata — o cenário real do pequeno e médio comércio, não o do datacenter.

## Estado

**Pré-implementação.** Ainda não há código. O que existe hoje é o registro de decisões de arquitetura, com o raciocínio e as alternativas descartadas:

📄 **[docs/decisoes.md](./docs/decisoes.md)**

## Princípios

- **Soberania.** Domínio, hospedagem, credencial e dado são do cliente. O FlyGate não é intermediário obrigatório.
- **Protocolo aberto.** Qualquer plataforma que fale o protocolo serve — inclusive software local, sem nuvem no meio.
- **Superfície mínima.** Ele custodia credenciais OAuth de negócios reais; template é declarativo, não código executável.
- **Software distribuído.** Instalado em servidores que não controlamos. Versão antiga é cenário normal, não exceção.

## Licença

[Apache 2.0](./LICENSE)
