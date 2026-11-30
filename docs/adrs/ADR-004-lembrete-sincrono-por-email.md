# ADR-004: Lembrete de consulta síncrono, por e-mail, num comando agendado

- Status: Superseded
- Date: 2019-06-04
- Superseded by: [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md)

## Contexto

O MVP incluía lembrete do atendimento por e-mail. A ata de 2 de abril de 2019 registra o mecanismo em uma linha: comando agendado no cron, com os detalhes a cargo da Juliana, e o envio pelo SMTP do provedor da VPS. O comando entrou no repositório em 4 de junho de 2019. No dia anterior, no canal #arquitetura, Juliana avisou que estava pronto e Rafael fechou o modo de envio.

Esta ADR cobre só o mecanismo de entrega (comando agendado, envio síncrono, um e-mail por vez). O fato de o lembrete existir era requisito do MVP, não uma decisão de arquitetura.

## Opções consideradas

O que as fontes de junho de 2019 registram é o envio síncrono, de dentro do comando `lembretes:enviar`, chamado a cada 10 minutos. Rafael escreveu: "por enquanto síncrono mesmo, são 3 clínicas."

Needs Input: a ata, o canal e o documento de arquitetura de 2019 não registram outra forma de envio considerada naquele momento (fila, processo separado ou outro provedor). A comparação com fila só aparece em fevereiro de 2020, já como resposta ao problema deste desenho, e está na [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md).

## Decisão

Enviar o lembrete por e-mail de forma síncrona, no comando agendado. O documento de arquitetura descreve o comportamento: a cada 10 minutos o comando percorre as clínicas, busca agendamentos das próximas 24 horas ainda sem lembrete, envia o e-mail na hora pelo SMTP do `.env` e grava `lembrete_enviado_em`. O cron do servidor chama `schedule:run` a cada minuto.

## Consequências positivas

Com três clínicas o comando cabia na janela de 10 minutos. Em fevereiro de 2020, Juliana registrou no #arquitetura que, quando escreveu o comando, ele rodava em cerca de 20 segundos.

## Consequências negativas

Em 11 de fevereiro de 2020 o mesmo canal registra o efeito de manter o envio síncrono com mais clínicas: o `lembretes:enviar` levou 14 minutos, a execução seguinte começou antes de a anterior acabar, e as duas pegaram os mesmos agendamentos. Pacientes receberam o lembrete duas ou três vezes. Juliana atribuiu o tempo ao envio síncrono, uma conexão SMTP por e-mail, com o SMTP da VPS lento à tarde. `withoutOverlapping` no schedule foi citado por ela como paliativo que evitaria a duplicação e não o atraso. Essa leitura é o que levou à substituição na [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md).

## Evidências

- Commit `2187466d07265a1f018c23af82235832e0d99297` (2019-06-04), "lembrete de consulta por email", cria `app/Mail/LembreteConsulta.php`.
- Arquivo de agenda do comando, ainda no repositório: `app/Console/Kernel.php` (o comando vigente é outro; o arquivo existe no HEAD e no histórico).
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (comando no cron e SMTP da VPS).
- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2019-06-03 e de 2020-02-11.
- Rastro: `docs/ARQUITETURA.md`, seção "Lembretes".
