# ADR-007: SMS via Twilio como canal único, escolhido no ambiente

- Status: Accepted
- Date: 2020-03-10
- Relates to: [ADR-006](ADR-006-interface-de-canal-de-lembrete.md)
- Amended by: [ADR-015](ADR-015-whatsapp-principal-com-fallback-sms.md)

## Contexto

Na mesma conversa de 10 de março de 2020 em que a interface de canal foi decidida ([ADR-006](ADR-006-interface-de-canal-de-lembrete.md)), o time escolheu o canal que passaria a ser usado. Helena Duarte tinha ouvido de seis clínicas que o paciente não lia e-mail. A Odonto Vila Mariana mediu 22% de faltas em fevereiro. O pedido das clínicas era SMS; muitas também pediam WhatsApp.

Esta decisão foi emendada em 2023, quando o WhatsApp passou a ser o canal principal e o SMS ficou de fallback ([ADR-015](ADR-015-whatsapp-principal-com-fallback-sms.md)). O Twilio não foi abandonado nessa emenda.

## Opções consideradas

1. Continuar só no e-mail e mudar texto ou horário, por exemplo 24 horas antes e de novo 2 horas antes. Marcos Teixeira levantou essa hipótese. Helena respondeu que não resolvia, porque o paciente não abria o e-mail. Rafael concordou: ficar só no e-mail não resolvia as faltas.
2. SMS por um provedor externo. Rafael disse que não ia inventar o envio, que tinha olhado o Twilio, que a API era simples e que havia número brasileiro.
3. WhatsApp naquele momento. Juliana Prado disse que o WhatsApp oficial era bem burocrático e que SMS dava para fazer rápido. Helena pediu que um dia houvesse WhatsApp e que deixassem preparado. A preparação é a interface da [ADR-006](ADR-006-interface-de-canal-de-lembrete.md). WhatsApp não foi o canal escolhido em 2020.

Sobre quem escolhe o canal, Juliana perguntou se seria a clínica, nas configurações. Rafael respondeu que, por enquanto, seria simples: um canal para todo mundo, configurado no `.env`.

Needs Input: as fontes não nomeiam outro provedor de SMS comparado ao Twilio. "Olhei o Twilio" não registra uma lista de alternativas de fornecedor.

## Decisão

Adotar SMS, pela API do Twilio, como o canal de lembrete. Um canal só para todas as clínicas, escolhido por variável de ambiente, não por configuração de cada clínica. Marcos ligaria o Twilio na interface. Em 16 de março de 2020 ele registrou que o SMS estava em produção primeiro nas três clínicas parceiras, e no restante na semana seguinte se não aparecesse problema.

O código do dia 12 de março ainda tinha o padrão da configuração em e-mail (`LEMBRETES_CANAL` com default `email`) e a implementação Twilio ao lado. A troca efetiva nas parceiras está no relato do Slack, não num commit que fixe o valor de produção.

## Consequências positivas

O canal deixa o e-mail, que Helena e Rafael trataram como insuficiente para as faltas. O provedor é externo, com a API e o número brasileiro que Rafael citou. A escolha por ambiente evitava, naquele momento, uma configuração por clínica.

## Consequências negativas

Marcos, no dia 11 de março, respondeu a Helena sobre o preço com "uns centavos" por SMS e disse que mandaria a planilha. O valor e a planilha não estão no export.

O próprio desenho deixou WhatsApp para depois e impediu cada clínica de escolher o canal. Essas duas limitações estão na conversa: WhatsApp foi adiado, e a escolha por clínica foi recusada em favor de um canal global.

Needs Input: não há, nas fontes de 2020, registro de falha, bloqueio de operadora ou reclamação de entrega do Twilio que tenha sido tratado como consequência desta decisão.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2020-03-10, 2020-03-11 e 2020-03-16.
- Commit `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12), "canal de sms (twilio)", em `app/Lembretes/Canais/SmsTwilio.php`.
- Commit `ecca671ee90ae556433cf8878f91fc705bf215a5` (2020-03-16), "config dos lembretes no env", em `config/lembretes.php`.
- Arquivo vigente do cliente Twilio: `app/Lembretes/Canais/SmsTwilio.php`.
