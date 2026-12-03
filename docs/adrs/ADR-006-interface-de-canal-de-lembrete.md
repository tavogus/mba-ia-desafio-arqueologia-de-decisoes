# ADR-006: Interface de canal para o lembrete

- Status: Accepted
- Date: 2020-03-10
- Relates to: [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md), [ADR-007](ADR-007-sms-via-twilio-como-canal-unico.md), [ADR-015](ADR-015-whatsapp-principal-com-fallback-sms.md)

## Contexto

Em 10 de março de 2020 Helena Duarte levou ao #arquitetura o que tinha ouvido de seis clínicas: o paciente não lia e-mail. A Odonto Vila Mariana tinha medido 22% de faltas em fevereiro e pedia SMS. Muitas também pediam WhatsApp. A decisão de qual canal usar, e de não fazer WhatsApp naquele momento, está na [ADR-007](ADR-007-sms-via-twilio-como-canal-unico.md). Esta ADR registra só o desenho do código: o job não conheceria um provedor específico.

O job da [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md) era o ponto em que o envio acontecia.

## Opções consideradas

Rafael Lima fechou que o job não chamaria o Twilio direto. A opção adotada foi uma interface `CanalLembrete`, com uma operação de envio recebendo o paciente e a mensagem. O e-mail viraria uma implementação dessa interface. O SMS seria outra. Quando viesse WhatsApp, seria mais uma.

Needs Input: o canal não registra outra forma de isolar o provedor (classe concreta trocada por configuração, sem interface, ou um serviço fora do monólito). A alternativa explícita é a que ele rejeitou: o job chamar o Twilio direto.

## Decisão

Criar a interface `CanalLembrete` e fazer o job depender dela. O e-mail existente passa a ser uma implementação. Quem escolhe o canal não é esta ADR: na mesma conversa, Rafael separou isso e deixou um canal só, configurado no ambiente, o que está na [ADR-007](ADR-007-sms-via-twilio-como-canal-unico.md).

No código do dia, o binding inicial apontava a interface para a implementação de e-mail (`EmailCanal`). A implementação de SMS entrou dois dias depois.

## Consequências positivas

O efeito que Rafael registrou em 2020 foi poder acrescentar WhatsApp como mais uma implementação, sem o job falar com um provedor. Em 12 de setembro de 2023 Marcos Teixeira escreveu que o WhatsApp entrou como mais uma implementação de `CanalLembrete`, com uma cadeia que tenta o WhatsApp e cai no SMS, e que quase não mexeram no job. Juliana Prado escreveu, na mesma conversa: "a interface de 2020 se pagou."

## Consequências negativas

Needs Input: em 2020 ninguém registrou custo ou limitação da interface. A remoção posterior da classe de e-mail, em dezembro de 2023, não está explicada nas fontes e não é tratada como decisão nesta ADR; o índice lista esse commit entre os candidatos que não pediram ADR.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2020-03-10 (Rafael: o job não chama o Twilio direto; interface `CanalLembrete`).
- Rastro do uso posterior: `contexto/slack/geral.md`, mensagens de 2023-09-12.
- Commit `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10), "interface de canal pros lembretes", cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`.
- Arquivo vigente da interface: `app/Lembretes/CanalLembrete.php`. O job que a recebe está em `app/Jobs/EnviarLembreteAgendamento.php`.
