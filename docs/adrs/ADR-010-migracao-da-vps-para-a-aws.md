# ADR-010: Saída da VPS única para a AWS

- Status: Accepted
- Date: 2021-06-07
- Supersedes: [ADR-002](ADR-002-hospedagem-em-uma-vps.md)
- Relates to: [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md), [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto

A [ADR-002](ADR-002-hospedagem-em-uma-vps.md) colocava produção numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron na mesma máquina, e deploy por `scripts/deploy.sh`.

Em 11 de maio de 2021 entrou configuração para a aplicação rodar atrás de um balanceador de carga: o middleware de proxies passou a confiar em qualquer proxy e o canal de log de exemplo passou de `daily` para `stderr`. Em 7 de junho de 2021, uma segunda-feira, Rafael Lima escreveu no #arquitetura que a migração da VPS para a AWS tinha terminado na sexta, com RDS, ElastiCache, aplicação e worker rodando lá, e que a VPS desligaria no dia 30. No dia 8 de junho o script de deploy da VPS foi removido do repositório.

Esta ADR não cobre o segundo processo da aplicação, nem anexos, nem sessão. A segunda instância aparece no canal só em agosto de 2021, e as decisões tomadas por causa dela estão na [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) e na [ADR-012](ADR-012-sessoes-no-redis.md).

## Opções consideradas

Needs Input: o export não contém a discussão que escolheu a AWS. Não há alternativa nomeada (permanecer na VPS, outro provedor, ou qual serviço gerenciado) nem critério (custo, disponibilidade, backup, número de clínicas).

O que está registrado é o anúncio de que a migração tinha terminado e a lista do que passou a rodar lá.

## Decisão

Deixar a VPS única. A produção anunciada em 7 de junho de 2021 usa AWS: banco no RDS, Redis no ElastiCache, aplicação e worker nesse ambiente. A VPS seria desligada em 30 de junho de 2021. O deploy por script na VPS sai do repositório no dia seguinte ao anúncio.

O postmortem de abril de 2022 descreve a infraestrutura que estava no ar naquela data, coerente com esse anúncio: Postgres gerenciado na AWS (RDS), duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, Redis gerenciado (ElastiCache) para fila e sessões, Sentry, e deploy por pipeline. Esse postmortem é posterior e descreve o estado de 2022; não é a ata da decisão de 2021. Sessão no Redis, em particular, só foi decidida em agosto de 2021 ([ADR-012](ADR-012-sessoes-no-redis.md)), então a frase do postmortem sobre sessões no ElastiCache não deve ser lida como parte do que foi fechado em junho.

## Consequências positivas

Needs Input: Rafael não registrou o que a migração melhorava. O anúncio só diz que a migração terminou e o que estava rodando.

## Consequências negativas

Needs Input: as fontes não registram custo, risco ou perda operacional atribuídos à saída da VPS.

O commit de 11 de maio de 2021 fazia a aplicação confiar em qualquer proxy (`$proxies = '*'`), o que era a configuração para o balanceador. Isso faz parte da decisão de junho apenas como preparação que está no git. O que aconteceu com essa linha num upgrade posterior está no HLD, na seção de riscos, porque não há fonte tratando essa mudança como decisão.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagem de 2021-06-07.
- Commit `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11), "chore: configuração para rodar atrás do load balancer", em `app/Http/Middleware/TrustProxies.php` e `.env.example`.
- Commit `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08), remove `scripts/deploy.sh`.
- Rastro posterior do ambiente, não da decisão: `docs/postmortems/2022-04-12-deploy-travado.md`, seção "Contexto da infraestrutura".
