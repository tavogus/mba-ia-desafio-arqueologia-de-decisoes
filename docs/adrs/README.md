# Decisões arquiteturais do Horalis

Índice das ADRs reconstruídas a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. A data é a da decisão, não a da exportação dos rastros. O retrato do sistema em execução está no [HLD](../HLD.md), não neste índice: aqui há decisão que já foi substituída.

## Linha do tempo

| ADR | Título | Status | Data |
|-----|--------|--------|------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com interface em Blade | Accepted | 2019-04-01 |
| [ADR-002](ADR-002-hospedagem-em-uma-vps.md) | Hospedagem numa única VPS | Superseded | 2019-04-02 |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | Isolamento por um schema PostgreSQL por clínica | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-lembrete-sincrono-por-email.md) | Lembrete de consulta síncrono, por e-mail, num comando agendado | Superseded | 2019-06-04 |
| [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md) | Fila Redis e worker dedicado para os lembretes | Accepted | 2020-02-12 |
| [ADR-006](ADR-006-interface-de-canal-de-lembrete.md) | Interface de canal para o lembrete | Accepted | 2020-03-10 |
| [ADR-007](ADR-007-sms-via-twilio-como-canal-unico.md) | SMS via Twilio como canal único, escolhido no ambiente | Accepted | 2020-03-10 |
| [ADR-008](ADR-008-api-rest-versionada-no-monolito.md) | API REST no monólito, com a versão na URL | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md) | Autenticação da API do paciente com Sanctum | Accepted | 2021-02-17 |
| [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md) | Saída da VPS única para a AWS | Accepted | 2021-06-07 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) | Anexos no S3, com URL temporária | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-sessoes-no-redis.md) | Sessão da equipe no Redis | Accepted | 2021-08-10 |
| [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md) | Criptografia de campo no CPF e nas notas clínicas | Accepted | 2022-05-04 |
| [ADR-014](ADR-014-tenant-id-com-escopo-global.md) | Schema único com tenant_id e escopo global | Accepted | 2022-05-20 |
| [ADR-015](ADR-015-whatsapp-principal-com-fallback-sms.md) | WhatsApp como canal principal, com fallback para SMS | Accepted | 2023-09-12 |

Decisões do mesmo dia seguem a ordem em que a conversa ou a ata as fechou: em 2019-04-02, a VPS está na seção de stack e o schema na seção de LGPD; em 2020-03-10, a interface vem antes do provedor de SMS; em 2021-02-17, o formato da API vem antes do Sanctum; em 2021-08-10, o anexo vem antes da sessão.

## Relações

Cada seta corresponde a um par declarado nos metadados das duas pontas, ou, no caso de `depends on` e de alguns `relates to`, ao metadado que cita o outro número. Não há seta sem metadado, nem metadado de relação sem seta.

```mermaid
flowchart TD
  ADR001["ADR-001 Monolito Blade"]
  ADR002["ADR-002 VPS"]
  ADR003["ADR-003 Schema por clinica"]
  ADR004["ADR-004 E-mail sincrono"]
  ADR005["ADR-005 Fila Redis"]
  ADR006["ADR-006 Interface de canal"]
  ADR007["ADR-007 SMS Twilio"]
  ADR008["ADR-008 API REST"]
  ADR009["ADR-009 Sanctum"]
  ADR010["ADR-010 AWS"]
  ADR011["ADR-011 Anexos S3"]
  ADR012["ADR-012 Sessao Redis"]
  ADR013["ADR-013 Criptografia"]
  ADR014["ADR-014 tenant_id"]
  ADR015["ADR-015 WhatsApp"]

  ADR002 -->|superseded by| ADR010
  ADR003 -->|superseded by| ADR014
  ADR004 -->|superseded by| ADR005
  ADR007 -->|amended by| ADR015
  ADR014 -->|depends on| ADR013
  ADR001 -->|relates to| ADR008
  ADR008 -->|relates to| ADR009
  ADR005 -->|relates to| ADR006
  ADR005 -->|relates to| ADR012
  ADR006 -->|relates to| ADR007
  ADR006 -->|relates to| ADR015
  ADR010 -->|relates to| ADR011
  ADR010 -->|relates to| ADR012
  ADR011 -->|relates to| ADR012
```

## Candidatos que não viraram ADR

A regra dos 3 Es pede as três coisas ao mesmo tempo: a decisão é estrutural (muda como o sistema é construído ou integrado), evidente (quem chegar depois precisa do porquê) e estável (dura meses ou anos, não é um ajuste de semana). Falhou um E, ficou de fora.

1. **Troca do php-cs-fixer pelo Pint.** Commit `d1794073071cb7cb398a449f7e4a3a5e6151d563` (2023-01-10) e o aviso no #geral no mesmo dia (`contexto/slack/geral.md`). Falha em estrutural. É o formatador do código. Não muda fronteira, dados, integração nem o caminho de uma requisição. O commit seguinte, só de formatação, também não.

2. **Upgrades de Laravel e de PHP** (6 e 7.4 em `5f57d55eba6cef474fddde79203bc89281db14dc`, 8 e 8.0 em `2069974c6e9fbb0afcfdd17583dc4f9e6cd222eb`, 9 e 8.1 em `9cae2ef4e8387d16f0e50feafec4517f8c7656e8`, 10 e 8.2 em `40d1dc920a67d06ba275319ba5a08b52ea31e078`). Falha em estrutural. O monólito continua o da [ADR-001](ADR-001-monolito-laravel-com-blade.md). As mensagens são de upgrade e de ajuste de tipo ou de seeder. Não há, nos rastros, uma escolha de outra plataforma. O efeito colateral do upgrade para o Laravel 10 no middleware de proxy está nos riscos do HLD, porque o git mostra a linha saindo e nenhuma fonte trata isso como decisão.

3. **Timeout, tentativas e backoff do job de lembrete.** Commit `83763e2beb4958222488dd3b5d155b52557f7e02` (2024-03-12) e a conversa do mesmo dia em `contexto/slack/arquitetura.md`. Falha em estrutural. A fila, o worker e o canal já estavam decididos. O que mudou foram números de um job existente, depois de o provedor de SMS estourar timeout. É parâmetro operacional, não outro desenho de entrega.

4. **Rota de health check.** Commit `3f8c39d61acd6ac387c10c0d28264dcbf4065c29` (2021-06-22), arquivo `routes/web.php`. Falha em estrutural. Uma rota que responde `status: ok` não muda componentes nem integrações. Continua no ar e por isso aparece no HLD, na observabilidade.

5. **Gzip no nginx.** Commit `239b90b9f1bea4fb990e05f75b0ab28148029b98` (2024-11-12), arquivo `docker/nginx/default.conf`. Falha em estrutural. É compressão da resposta no servidor web que já existia. Não há discussão nas fontes.

6. **Subida de versão da imagem do Postgres no compose** (13 em `ea995858705bf0b1cfc7c617988c58c2a5428a2d`, 15 em `3962b4f174e66b138730d1f7d7b30678bf3555c3`, 16 em `c83bd4a26be20914901eaecb83e8a2abd747c4ee`). Falha em estrutural. É o mesmo motor, outra tag. A ata de 2019 (`contexto/atas/2019-04-02-kickoff-tecnico.md`) cita o Postgres como banco que o Rafael já tinha configurado, sem alternativa e sem um "decidido" próprio. O que as fontes decidem sobre os dados da clínica é o schema ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) e, depois, o `tenant_id` ([ADR-014](ADR-014-tenant-id-com-escopo-global.md)).

7. **Extração do serviço de disponibilidade.** Commit `e3b22522a2d372e212768e44a73b79c11eb419ce` (2025-01-21), arquivo `app/Agenda/Disponibilidade.php`. Falha em estrutural. As regras de horário já existiam no painel e na API. O commit junta esse código num serviço que os dois passam a chamar. Não muda contrato, banco nem integração. O porquê cabe no diff: um lugar só para a mesma regra.

8. **Lista de espera.** Commit `7af58abf012b8f26dfcfed9a7c6414b28f8928ed` (2023-08-08) e o aviso no cancelamento em `3f249420ac7606110f1b7816dbcbea99f174ee0b` (2023-11-14). Falha em estrutural. É fluxo de negócio: a recepção anota quem quer um horário e, ao cancelar um agendamento, o sistema marca `avisado_em` e escreve um log. Não introduz um barramento, outro serviço nem uma política de integração. O comportamento vigente está no HLD para ninguém ler o nome do commit e supor uma mensagem ao paciente.

9. **Remoção da classe de e-mail dos lembretes.** Commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05), arquivo `app/Lembretes/Canais/EmailCanal.php`. Falha em estrutural. Desde a [ADR-015](ADR-015-whatsapp-principal-com-fallback-sms.md) a lista vigente já era WhatsApp e SMS (`config/lembretes.php` no commit anterior a este). O commit apaga uma classe que essa lista não usava. Não há mensagem no Slack explicando a remoção. O Mailhog sai do compose em `9ca4b390d4fa54ec7d4b3d8eeb252802657e6fd9` (2024-06-11) pelo mesmo motivo: não restou canal de e-mail para observar.

10. **Sentry e log diário.** Sentry no commit `2bc64ae064287f55df5d36950b667cfa4c472758` (2019-09-10); log diário no commit `abd9fdd7917de0ea5ec16cd823e33fa7578395af` (2019-08-20), que só altera `.env.example`. Falha em estrutural. Os dois mexem em como a exceção ou a linha de log saem do processo. Não mudam tenancy, lembrete, API nem topologia, e não há alternativa discutida nas fontes. O que está no ar hoje (stderr no exemplo de ambiente, captura no handler, rota de saúde) fica na seção de observabilidade do HLD.

11. **Contêiner de scheduler.** Commit `d93c79ba68e899bda630e253308c6f2448b2a726` (2021-06-15), só `docker-compose.yml`. Falha em estrutural. O comando agendado já existia desde 2019; a fila e o worker são a [ADR-005](ADR-005-fila-redis-e-worker-para-lembretes.md). Este commit acrescenta um processo no compose de desenvolvimento rodando `schedule:work`. Não há conversa nas fontes. O processo existe no HEAD, então entra no HLD e no C2, sem uma ADR de motivo que as fontes não têm.

12. **Teste de busca com Laravel Scout e Meilisearch.** Conversa em `contexto/slack/geral.md` (9 de maio a 7 de junho de 2023). Entrada: `a08461fc0cb50af41cc54b34c174871369376799` e `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (2023-05-16), `8629f57bfac93805951caaa655e00a959f5058b8` (2023-05-18). Saída, no mesmo dia 2023-06-06: `c99efbbac1a1724a64b197d73d141070b8cf849b`, `307e5646c83b09b9c5473f5ad69b03268945080b` e `a9de541185860b5e164fdb14b2c329185673d6e7`. Falha em estável. Rafael aceitou como teste de duas semanas. Em 6 de junho o teste foi revertido por completo: saem o Scout, o Meilisearch do compose e a busca nova. Não sobrou serviço, índice nem código. A busca do painel continua o `ilike` de `app/Http/Controllers/PacienteController.php`. Não é uma decisão que permanece no sistema.
