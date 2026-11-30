# ADR-012: Sessão da equipe no Redis

- Status: Accepted
- Date: 2021-08-10
- Relates to: [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md), [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md), [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md)

## Contexto

O documento de arquitetura de 2019 descreve a sessão da equipe como a padrão do Laravel, em arquivo (`storage/framework/sessions`).

Em 10 de agosto de 2021, no mesmo episódio da segunda instância que motivou a [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md), Thiago Fonseca associou outra reclamação do dia a essa sessão: gente sendo deslogada do nada. Juliana Prado explicou: a sessão estava em arquivo; trocou de instância, perdeu a sessão. Rafael pediu a mudança de sessão no mesmo movimento em que mandou os anexos para o S3.

O Redis já existia desde a fila de lembretes ([ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md)). Em junho de 2021 o anúncio da AWS citava ElastiCache ([ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)). Esta ADR é a decisão de passar a sessão para esse Redis, não a decisão de introduzir o Redis.

## Opções consideradas

Rafael fechou: a sessão vai para o Redis que já existia no ElastiCache. A configuração que ele nomeou foi `SESSION_DRIVER=redis`, na conexão já existente.

Needs Input: o canal não registra outra opção (sessão em banco, cookie, ou prender a pessoa na mesma instância do balanceador).

## Decisão

Guardar a sessão da equipe no Redis, usando a conexão que a aplicação já tinha, em vez de arquivo local. O commit que troca o driver é de 17 de agosto de 2021, uma semana depois da conversa. No mesmo commit o cache de exemplo também passa de arquivo para Redis. O canal de 10 de agosto fala só da sessão. Needs Input: as fontes não dizem se a troca do driver de cache fazia parte da mesma decisão ou se acompanhou a sessão no commit.

Em 18 de agosto as duas instâncias voltaram ao balanceador, com a sessão já no Redis, segundo o relato do Thiago.

## Consequências positivas

A sessão deixa de morar no disco de uma instância, que era a explicação da Juliana para o logout ao trocar de máquina. A conexão é a que já existia, como Rafael pediu, sem um Redis novo.

## Consequências negativas

Needs Input: ninguém registrou o que acontece com as sessões se o Redis cair, nem comparou isso com o arquivo local. O postmortem de 2022 diz que o ElastiCache servia fila e sessões naquela data; não avalia essa escolha.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-08-10 e 2021-08-18.
- Rastro do desenho anterior: `docs/ARQUITETURA.md`, seção "Autenticação".
- Commit `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17), "feat: sessões no redis", em `config/session.php` e `.env.example`.
- Arquivo vigente: `config/session.php` (`SESSION_DRIVER` com padrão `redis`).
