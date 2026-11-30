# ADR-005: Fila Redis e worker dedicado para os lembretes

- Status: Accepted
- Date: 2020-02-12
- Supersedes: [ADR-004](ADR-004-lembrete-sincrono-por-email.md)
- Relates to: [ADR-006](ADR-006-interface-de-canal-de-lembrete.md), [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto

Em 11 de fevereiro de 2020 a Clínica Movimento reclamou de lembretes duplicados. Marcos Teixeira viu no log que o `lembretes:enviar` tinha levado 14 minutos às 18h do dia anterior. Como o cron chamava o comando a cada 10 minutos, a execução seguinte começava antes de a anterior terminar e as duas liam os mesmos agendamentos. O envio era síncrono, uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde. Juliana Prado lembrou que, com três clínicas, o mesmo comando rodava em cerca de 20 segundos.

Rafael Lima perguntou se `withoutOverlapping` no schedule resolveria. Juliana respondeu que a execução seguinte só seria pulada e os lembretes atrasariam: resolvia a duplicação, não o tempo. Rafael então pediu para tirar o envio de dentro do comando, e que o `withoutOverlapping` entrasse junto. Marcos sugeriu fila, porque o Laravel já tinha o mecanismo. No dia seguinte fecharam o driver.

## Opções consideradas

Para o driver da fila, Marcos listou database, Redis e SQS.

- Database foi descartado pelo Rafael: o worker faria polling e lock na tabela de jobs o tempo todo, o que pesaria no PostgreSQL, já apertado na VPS à tarde. Ele também apontou a dúvida de em qual schema essa tabela ficaria, num desenho em que cada clínica tinha o seu schema.
- SQS foi descartado porque a Horalis não estava na AWS. Rafael não ia abrir conta na AWS só para ter fila e disse que, se um dia fossem para lá, reviam.
- Redis foi a opção fechada. Juliana aceitou porque era leve. Subiria um Redis na VPS e o worker rodaria num container separado.

`withoutOverlapping` sozinho ficou de fora como solução do tempo, pelo motivo que a Juliana registrou no dia 11. Entrou junto com a fila, não no lugar dela.

## Decisão

O comando deixa de enviar o e-mail. Passa a se chamar `lembretes:enfileirar`: seleciona o que tem de sair e despacha um job por lembrete. O job é `EnviarLembreteAgendamento`, na fila `notificacoes`, separada da fila default porque haveria outras coisas nela. A fila usa Redis. O worker roda num container próprio. O schedule usa `withoutOverlapping`. Juliana pediu uma trava para não despachar o mesmo lembrete duas vezes se o worker atrasasse; Marcos propôs um lock no cache por agendamento.

## Consequências positivas

Em 17 de fevereiro de 2020 Juliana registrou que o enfileirar estava rodando em 3 segundos. No dia 18, Marcos registrou que não havia reclamação de duplicado desde a subida. A fila `notificacoes` ficou separada da default, como combinado. O PostgreSQL deixou de receber o polling de jobs que o Rafael queria evitar, e não foi aberta conta na AWS para isso.

## Consequências negativas

O próprio canal registra o cuidado que a fila não eliminava sozinha: se o worker atrasasse, o comando poderia despachar o mesmo lembrete outra vez. A trava combinada foi o lock no cache por agendamento. Passou a existir mais um serviço (Redis) e um processo (worker) para operar na VPS.

Needs Input: as fontes não registram outras desvantagens discutidas (perda de job, crescimento da memória do Redis, ou o que aconteceria se o Redis caísse).

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2020-02-11 e 2020-02-12.
- Commit `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12), "redis e worker no docker-compose", em `docker-compose.yml`.
- Commit `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (2020-02-13), "job de envio do lembrete", em `app/Jobs/EnviarLembreteAgendamento.php`.
- Commit `d79772dcc23b7b2158cfb6e051cba7285b812311` (2020-02-17), "lembretes:enviar vira lembretes:enfileirar".
- Arquivo vigente do agendamento e do lock: `app/Console/Kernel.php` e `app/Console/Commands/EnfileirarLembretes.php`. A fila default continua Redis em `config/queue.php`.
