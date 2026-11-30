# ADR-002: Hospedagem numa única VPS

- Status: Superseded
- Date: 2019-04-02
- Superseded by: [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)

## Contexto

No kickoff de 2 de abril de 2019, junto com a stack do MVP, ficou registrado como a aplicação seria hospedada. O documento de arquitetura de julho de 2019 descreve a produção nesse formato. Em 2021 esse desenho deixou de ser o da produção; a substituição está na [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md).

## Opções consideradas

A ata registra uma única forma de hospedagem: uma VPS contratada pelo Rafael Lima, com ele cuidando do servidor e dos backups. O documento de arquitetura detalha o que rodava nessa máquina: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor. O deploy era o script `scripts/deploy.sh`.

Needs Input: nenhuma fonte de 2019 nomeia outra opção de hospedagem (mais de um servidor, serviço gerenciado ou nuvem) nem diz por que a VPS foi preferida a elas.

## Decisão

Produção numa única VPS, operada pelo CTO, com a aplicação, o banco, o servidor web e o cron na mesma máquina. O ambiente de desenvolvimento seguia o `docker-compose.yml` da raiz.

## Consequências positivas

O documento de arquitetura registra o backup diário do banco a cargo do provedor da VPS e um deploy por script na própria máquina. A ata registra que uma pessoa, o Rafael, cuidava do servidor e dos backups.

## Consequências negativas

Needs Input: as fontes de 2019 não registram desvantagens dessa hospedagem. O episódio de disco em 85% em maio de 2020 (`contexto/slack/arquitetura.md`) mostra operação do disco da VPS, sem apresentar isso como consequência da decisão de usar uma máquina só. O motivo da saída, em 2021, também não está nas fontes; ver a [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md).

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "Stack e forma de construir o sistema" ("Hospedagem: uma VPS contratada pelo Rafael").
- Rastro: `docs/ARQUITETURA.md`, seção "Infraestrutura".
- Commit `48fa4b5607e100d644f0786655fdc05b77d9d986` (2019-06-25), "script de deploy na vps", arquivo `scripts/deploy.sh` (removido depois; o caminho existe no histórico).
- Commit `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08), "chore: remove script de deploy da vps", que apaga `scripts/deploy.sh`.
