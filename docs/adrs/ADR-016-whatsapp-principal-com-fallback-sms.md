# ADR-016: WhatsApp como canal principal, com fallback para SMS

- Status: Accepted
- Date: 2023-09-12
- Amends: [ADR-007](ADR-007-sms-via-twilio-como-canal-unico.md)
- Relates to: [ADR-006](ADR-006-interface-de-canal-de-lembrete.md)

## Contexto

A [ADR-007](ADR-007-sms-via-twilio-como-canal-unico.md) tinha deixado um canal só, o SMS via Twilio, escolhido no ambiente, e adiado o WhatsApp. A interface da [ADR-006](ADR-006-interface-de-canal-de-lembrete.md) existia para receber outro canal sem o job conhecer o provedor.

Em 12 de setembro de 2023 Rafael Lima anunciou no #geral que, a partir daquele dia, o WhatsApp era o canal principal dos lembretes em todas as clínicas e o SMS ficava de fallback. O primeiro commit do canal de WhatsApp é de 5 de setembro, o opt-in é de 6 de setembro e o fallback é do dia do anúncio. O export não tem, antes de setembro, a conversa que autorizou o piloto. O anúncio cita um piloto em 40 clínicas, em julho e agosto.

## Opções consideradas

1. Ficar só no SMS, que já funcionava. Thiago Fonseca perguntou por quê, porque tinha chegado depois. Rafael respondeu que o SMS era os 18% de faltas do piloto, que é caro por mensagem e que o paciente lê muito menos do que lê WhatsApp.
2. WhatsApp pela Cloud API da Meta, direto. Foi o caminho adotado. Rafael descreveu como ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.
3. WhatsApp por um BSP. Thiago perguntou, achando que era o caminho mais comum. Juliana Prado respondeu que olharam dois BSPs: cobram por mensagem em cima do que a Meta já cobra, e seria mais um intermediário guardando dado de paciente.

Needs Input: os dois BSPs não são nomeados no export. Também não está no material a discussão que abriu o piloto de julho e agosto, nem o critério que escolheu as 40 clínicas. O que está registrado é o resultado do piloto e a decisão de generalizar, no dia 12 de setembro.

## Decisão

O WhatsApp passa a ser o primeiro canal, em todas as clínicas. Só recebe quem tem `aceita_whatsapp` marcado. Sem esse aceite, ou se a mensagem falhar, sai SMS como antes. A implementação é mais uma de `CanalLembrete`, numa cadeia que tenta o WhatsApp e cai no SMS. O aceite fica no cadastro do paciente no painel. Beatriz Nogueira registrou que no aplicativo entraria na versão seguinte.

Os números que Rafael autorizou divulgar, só como "nas clínicas do piloto", foram: faltas de 18% para 11%.

Esta decisão emenda a [ADR-007](ADR-007-sms-via-twilio-como-canal-unico.md): deixa de haver um canal único escolhido no ambiente. O Twilio continua, como fallback. A interface de 2020 não é substituída; é o que Marcos disse que permitiu mexer pouco no job.

## Consequências positivas

No piloto, as faltas caíram de 18% para 11%, que foi o número anunciado. O SMS deixa de ser o único caminho, o que Rafael tratou como caro e pouco lido. Não há um BSP a mais cobrando por mensagem nem guardando dado de paciente. O job permanece atrás da interface.

## Consequências negativas

Quem não marcou `aceita_whatsapp` não recebe WhatsApp e segue no SMS. Se a chamada do WhatsApp falha, a cadeia tenta o SMS; se nenhum canal aceita ou todos falham, o envio falha. Beatriz registrou que o aceite ainda não estava no aplicativo, só no painel, e que entraria na versão seguinte do app.

Needs Input: as fontes não registram o custo da mensagem da Meta, a taxa de falha do template, nem se o aceite chegou ao aplicativo depois. O commit de 5 de dezembro de 2023 que apaga a classe de e-mail não traz motivo; a lista de canais vigente já era WhatsApp e SMS antes desse commit. Esse apagamento está no índice, fora das ADRs.

## Evidências

- Rastro: `contexto/slack/geral.md`, mensagens de 2023-09-12.
- Commit `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (2023-09-05), "feat: canal de whatsapp pela cloud api", em `app/Lembretes/Canais/WhatsAppCloud.php`.
- Commit `e1dc55ffc4ed867224f84cf2c1d29d423871706f` (2023-09-06), "feat: opt-in de whatsapp no cadastro do paciente", em `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Commit `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12), "feat: whatsapp como canal principal com fallback para sms", em `app/Lembretes/CanalComFallback.php` e `config/lembretes.php`.
- Arquivos vigentes: `config/lembretes.php` (`canais` = `whatsapp`, `sms`) e `app/Lembretes/Canais/WhatsAppCloud.php`.
