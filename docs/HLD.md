# HLD — Horalis no HEAD

Retrato do sistema no commit atual do repositório, conferido no código e no `docker-compose.yml`. Decisão que ainda vale está linkada na ADR correspondente. O arquivo `docs/ARQUITETURA.md` parou em julho de 2019 (commit `dd800dc703a33e15139ca3cc6f00916bcc3798af`) e descreve Laravel 5.8, schema por clínica, anexo em disco local, sessão em arquivo, lembrete síncrono por e-mail, Mailhog e deploy por script na VPS. Nada disso é o sistema de hoje. As substituições estão nas ADRs com status Superseded.

O aplicativo móvel do paciente não está neste repositório. Aqui ele existe só como cliente da API.

## Objetivo técnico

O Horalis é o sistema de agendamento das clínicas: a equipe marca e acompanha a agenda pelo navegador, o paciente marca e cancela pelo aplicativo, e um lembrete sai antes da consulta. O objetivo técnico vigente é fazer isso num único aplicativo Laravel, com os dados de todas as clínicas no mesmo schema, isolados por `tenant_id` ([ADR-014](adrs/ADR-014-tenant-id-com-escopo-global.md)), e com o lembrete fora do ciclo da requisição HTTP ([ADR-005](adrs/ADR-005-fila-redis-e-worker-para-lembretes.md)).

## Arquitetura geral

Monólito Laravel 10 em PHP 8.2. As telas da equipe são Blade, sem frontend separado ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). A API do aplicativo mora no mesmo processo, em `/api/v1` ([ADR-008](adrs/ADR-008-api-rest-versionada-no-monolito.md)).

O `docker-compose.yml` do HEAD sobe sete serviços, com tag fixa:

| Serviço | Imagem ou build | Papel |
|---------|-----------------|--------|
| `nginx` | `nginx:1.27.5-alpine` | Única porta publicada da HTTP da aplicação, `8080:80` |
| `app` | build `docker/Dockerfile` (`php:8.2.34-fpm-bookworm`) | PHP-FPM. Na subida, se o comando é `php-fpm`, espera o Postgres, roda `migrate` e `db:seed` |
| `worker` | a mesma imagem | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` |
| `scheduler` | a mesma imagem | `php artisan schedule:work` |
| `postgres` | `postgres:16.15-alpine` | Banco `horalis` |
| `redis` | `redis:7.2.16-alpine` | Fila, cache, lock e sessão |
| `s3` | `adobe/s3mock:4.7.0` | API S3 local. Bucket inicial `horalis-anexos`, porta `9090` |

Worker e scheduler só sobem depois que o `app` fica saudável (arquivo `/tmp/horalis-pronto`, criado ao fim do migrate e do seed). Não há Mailhog nem Meilisearch nesse compose. A busca por nome que chegou a usar Scout foi recusada ([ADR-015](adrs/ADR-015-rejeicao-do-meilisearch-na-busca.md)).

Fora do compose, o código fala com três sistemas quando a configuração não está no driver de log:

- WhatsApp Cloud API, `https://graph.facebook.com`, template de lembrete ([ADR-016](adrs/ADR-016-whatsapp-principal-com-fallback-sms.md)).
- Twilio, `https://api.twilio.com`, SMS de fallback ([ADR-007](adrs/ADR-007-sms-via-twilio-como-canal-unico.md), emendada pela ADR-016).
- Sentry, pela integração do handler de exceção.

O `.env.example` deixa os dois canais de lembrete em `log`. Nesse modo a fábrica embrulha o cliente real e não chama a rede. O valor de produção desses drivers não está no repositório.

Os rastros de 2021 a 2024 descrevem a produção na AWS: RDS, ElastiCache, aplicação atrás de balanceador ([ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)). O repositório não declara conta, número de réplicas nem pipeline. O que o código ainda mostra dessa direção é Postgres, Redis, disco S3 com endpoint configurável e a lista de headers `X-Forwarded-*` incluindo o de ELB da AWS. O script `scripts/deploy.sh` da VPS não existe mais.

## Componentes

Tudo abaixo roda na imagem PHP. HTTP só no contêiner `app`. Fila no `worker`. Agenda do comando no `scheduler`.

- **Painel.** Rotas em `routes/web.php`, controllers em `app/Http/Controllers`, views Blade. Login da equipe por e-mail e senha, sessão, redirecionamento para `/agenda`.
- **API v1.** `routes/api.php` e `app/Http/Controllers/Api/V1`. O prefixo `/api` vem do `RouteServiceProvider`.
- **Autenticação da equipe.** Guard `web`, sessão, model `User`. A sessão usa Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)).
- **Autenticação do paciente.** Sanctum no model `Paciente`, um token por dispositivo ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)). O login recebe e-mail, senha e o slug da clínica.
- **Clínica da requisição.** `IdentificarTenant` lê o `tenant_id` do usuário já autenticado (equipe ou paciente) e guarda o tenant em `TenantContext`. `BelongsToTenant` põe um escopo global que filtra por esse id e preenche `tenant_id` na criação ([ADR-014](adrs/ADR-014-tenant-id-com-escopo-global.md)).
- **Disponibilidade.** `app/Agenda/Disponibilidade.php` calcula horários livres e conflito. O painel e a API chamam o mesmo serviço.
- **Anexos.** `app/Anexos/ArmazenamentoAnexos.php` grava no disco `s3` e devolve URL temporária de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). O painel redireciona o navegador para essa URL. A API não devolve anexo.
- **Lembretes.** `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`. Para cada clínica, no fuso dela, busca agendamentos `agendado` ou `confirmado` nas próximas 24 horas (`config/lembretes.php`), sem `lembrete_enviado_em`. Um lock no cache evita despachar o mesmo id de novo. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes`. O canal é a interface `CanalLembrete` ([ADR-006](adrs/ADR-006-interface-de-canal-de-lembrete.md)), na ordem WhatsApp e depois SMS ([ADR-016](adrs/ADR-016-whatsapp-principal-com-fallback-sms.md)).
- **Lista de espera.** Tabela e tela no painel. Ao cancelar, o listener marca `avisado_em` nas entradas daquele dia e escreve no log. Não envia WhatsApp nem SMS.
- **Criptografia.** Cast `encrypted` em `pacientes.cpf` e `agendamentos.notas_clinicas`. Busca de CPF por HMAC-SHA256 em `cpf_hash`, chave `CPF_HASH_KEY` ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)).

## Fluxo de requisição

**Painel.** O navegador fala com o nginx na porta 80 do contêiner (8080 no host). O nginx entrega o PHP ao `app:9000` por FastCGI. O grupo `web` abre a sessão (Redis), valida o CSRF e, nas rotas autenticadas, o middleware `tenant` fixa a clínica. O controller lê e grava no Postgres já com o escopo. Upload de anexo vai ao S3 pelo `app`. Download responde com redirect para a URL temporária: o arquivo não passa de volta pelo PHP.

**API.** O mesmo nginx, caminho `/api/v1`. Não há sessão nem CSRF. O grupo `api` limita a 60 requisições por minuto, pela id do usuário ou pelo IP. `POST /api/v1/auth/token` é público: acha a clínica pelo slug, ativa o contexto e confere a senha do paciente. As outras rotas exigem `auth:sanctum` e `tenant`. O token opaco está em `personal_access_tokens`; o `tenant_id` usado dali em diante é o do paciente dono do token. Marcação e reagendamento passam pelo serviço de disponibilidade, com `lockForUpdate` no profissional. Horário ocupado no meio da transação responde 409.

**Lembrete.** O `scheduler` dispara o comando. O comando lê Postgres e Redis (lock e dispatch) e não chama a Meta nem o Twilio. O `worker` pega o job, carrega o agendamento e percorre os canais. WhatsApp só aceita paciente com `aceita_whatsapp` e telefone. SMS aceita quem tem telefone. Falha de um canal tenta o próximo. Se algum envia, o job grava `lembrete_enviado_em`. O payload do job é o id do agendamento.

**Cancelamento.** Painel (`PATCH` de status) e API (`DELETE`, ou reagendamento, que cancela o anterior) chamam `Agendamento::alterarStatus`. Isso grava o status e dispara `AgendamentoStatusAlterado` no mesmo processo. Os listeners escrevem no log e atualizam a lista de espera. Não há fila nesse caminho.

## Modelo de dados

Um banco Postgres, `search_path` `public`. A coluna `tenants.schema` foi removida. As tabelas de clínica têm `tenant_id` apontando para `tenants`.

- `tenants`: nome, slug único, fuso (padrão `America/Sao_Paulo`).
- `users`: equipe. `tenant_id`, nome, e-mail único na tabela inteira, senha, `papel` (`admin`, `recepcao`, `profissional`).
- `profissionais`: nome, especialidade, registro, e-mail, `ativo`. Não há chave para `users`.
- `servicos`: nome e `duracao_minutos`. O fim do agendamento é o início mais essa duração.
- `disponibilidades`: profissional, dia da semana, hora de início e fim.
- `bloqueios`: profissional opcional (vazio vale para a clínica), data, `data_fim` opcional, motivo.
- `pacientes`: nome, CPF criptografado, `cpf_hash` indexado, telefone, e-mail, nascimento, senha do aplicativo, `aceita_whatsapp`. E-mail único por clínica (`tenant_id`, `email`).
- `agendamentos`: paciente, profissional, serviço, início, fim, status (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), notas clínicas criptografadas, `lembrete_enviado_em`, `link_teleconsulta`, `convenio`. Índice em (`profissional_id`, `inicio`).
- `anexos`: agendamento, caminho no bucket, nome original, tipo e tamanho.
- `lista_espera`: paciente, profissional opcional, serviço opcional, data desejada, observação, `avisado_em`.
- `personal_access_tokens`: tokens do Sanctum, morph para o paciente.
- `failed_jobs`: jobs que esgotaram as tentativas. O driver configurado é `database-uuids`, na conexão padrão da aplicação.

`password_resets` existe da migração inicial do Laravel. Nenhuma rota do HEAD usa esse fluxo.

A busca por nome do painel é `ilike` em `pacientes.nome`. A busca por CPF compara `cpf_hash`. Não há índice externo.

## Interfaces públicas

Pelo nginx, no processo `app`.

Saúde, sem autenticação: `GET /health`, JSON `{"status":"ok"}`.

Painel, sessão da equipe e clínica:

- `GET /login`, `POST /login`, `POST /logout`
- `GET /agenda`
- `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`
- `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` (redirect para a URL temporária)
- `GET /pacientes`, `GET /pacientes/busca` (por CPF), `GET /pacientes/{id}`, `POST /pacientes`
- `GET /profissionais`, `GET /lista-espera`

API, prefixo `/api/v1`:

- `POST /auth/token`, corpo com e-mail, senha, slug da clínica e nome opcional do dispositivo. Responde o token Bearer.
- Com Sanctum e clínica: `GET /horarios`, `GET /agendamentos` (página de 20), `POST /agendamentos` (campo opcional `reagendar_de`), `DELETE /agendamentos/{id}`.

Não há `/api/v2`. Não há GraphQL. Não há endpoint de anexo na API.

Canais de saída, só pelo worker: HTTP à Cloud API da Meta e HTTP form à API de mensagens do Twilio. O contrato interno é `CanalLembrete` (`nome`, `aceita`, `enviar`).

## Escalabilidade

A migration de schema de clínica deixou de crescer com o número de clínicas: um `migrate` só, no schema `public` ([ADR-014](adrs/ADR-014-tenant-id-com-escopo-global.md)). O compose roda esse migrate no `app`, uma vez por subida do PHP-FPM, não no worker.

O envio do lembrete não ocupa o PHP-FPM. O comando só enfileira; o worker consome Redis. Há um worker no compose, fila `notificacoes` antes da `default`. O job tenta 3 vezes, estoura em 30 segundos e espera 30, 120 e 300 segundos. O worker está com `--timeout=60`, acima do job. `retry_after` da conexão Redis em `config/queue.php` é 90 segundos. `withoutOverlapping` no schedule e o lock `lembretes:enfileirado:{id}` no cache seguram o disparo duplo.

Sessão e anexo não ficam no disco da instância ([ADR-012](adrs/ADR-012-sessoes-no-redis.md), [ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). Isso é o que permitiu, em agosto de 2021, duas instâncias atrás do balanceador. O compose do HEAD não declara réplica: um `app`, um `worker`, um `scheduler`. O repositório não diz quantas réplicas a produção corre hoje. O postmortem de 12 de abril de 2022 descreve duas instâncias naquela data; nenhum commit posterior fixa ou desfaz esse número.

Não há réplica de leitura, fila fora do Redis, nem particionamento do Postgres no código. A API tem teto de 60 requisições por minuto por usuário ou IP.

## Segurança

- Senha da equipe e senha do paciente usam o cast `hashed`. O login do painel regenera a sessão. O grupo `web` exige CSRF. O grupo `api` não usa cookie de sessão (`EnsureFrontendRequestsAreStateful` está comentado).
- Token do aplicativo é o token opaco do Sanctum, guardado como hash em `personal_access_tokens`. Revogar é apagar a linha ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)). Não há expiração configurada (`expiration` nulo em `config/sanctum.php`).
- Com o contexto de clínica ativo, o escopo global restringe as queries dos models que usam `BelongsToTenant`. CPF e notas clínicas não ficam em claro nessas colunas ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)). A chave do HMAC do CPF é variável de ambiente, separada do banco.
- O anexo é gravado em caminho com o id da clínica e do agendamento. A resposta de download é redirect para URL que vence em 10 minutos. O código não marca o objeto como público. A política do bucket de produção (bloqueio de acesso público, criptografia, role só de put/get) está no relato de agosto de 2021, não num arquivo de infraestrutura deste repositório ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)).
- O painel valida anexo como pdf, jpg, jpeg, png ou txt, até 10 MB. Nginx e PHP aceitam corpo até 20 MB.
- `papel` é gravado e exibido no layout. Não há `Gate`, policy nem middleware olhando esse campo. As rotas autenticadas do painel tratam admin, recepção e profissional da mesma clínica do mesmo jeito.

## Observabilidade

- `.env.example` usa `LOG_CHANNEL=stderr`. O fallback de canal e o aviso da lista de espera escrevem com `Log::warning` e `Log::info`.
- `app/Exceptions/Handler.php` manda a exceção não tratada ao Sentry (`sentry/sentry-laravel` 4). `.env.example` deixa o DSN vazio e `SENTRY_TRACES_SAMPLE_RATE=0`, então o exemplo de desenvolvimento não envia trace.
- `GET /health` devolve JSON. O healthcheck do compose não chama essa rota: ele olha o arquivo `/tmp/horalis-pronto`.
- Job que esgota as tentativas vai para `failed_jobs` no Postgres.
- Não há outro exportador de métrica no código.

## Riscos

1. **`docs/ARQUITETURA.md` mente sobre o sistema atual.** Quem, ou um agente, ler só esse arquivo reconstrói schema por clínica, disco local, sessão em arquivo, e-mail síncrono e VPS. O estado vigente é este HLD e as ADRs com status Accepted.

2. **O proxy confiável de 2021 não está mais no código.** O commit `69b2887b6af87ae28086a233c1d35914f7a477fa` fazia `TrustProxies` confiar em qualquer proxy, para o balanceador. O upgrade para Laravel 10, commit `40d1dc920a67d06ba275319ba5a08b52ea31e078`, devolveu a propriedade sem valor. No HEAD, `$proxies` fica sem atribuição e a máscara de headers ainda inclui `HEADER_X_FORWARDED_AWS_ELB`. Não há fonte tratando essa volta como decisão. Se a produção segue atrás de balanceador, o PHP pode ignorar `X-Forwarded-*` e montar URL e esquema a partir do hop interno.

3. **O escopo de clínica só filtra quando o contexto está ativo.** Sem tenant no `TenantContext`, a query não ganha `where tenant_id`. O job de lembrete busca o agendamento pelo id e não coloca o tenant no contexto. A ata de 20 de maio de 2022 dizia que o job carregaria `tenant_id` no payload ([ADR-014](adrs/ADR-014-tenant-id-com-escopo-global.md)); o código não faz isso, e as fontes não explicam a diferença. SQL cru, `DB::table` e `withoutGlobalScopes` continuam sendo o furo que a própria ata registrou. Há teste de isolamento no repositório; a revisão obrigatória que a ata pediu não está escrita em lugar nenhum do código.

4. **Papel da equipe não autoriza rota.** Qualquer usuário autenticado da clínica alcança agenda, pacientes, anexos e lista de espera. O campo `papel` não corta isso.

5. **O "aviso" da lista de espera é um log.** O commit `3f249420ac7606110f1b7816dbcbea99f174ee0b` se chama aviso à lista de espera. O listener grava `avisado_em` e uma linha de log. O paciente não recebe mensagem por causa desse evento.

6. **Busca por nome não tolera erro nem falta de acento.** Foi o motivo do teste com Meilisearch, recusado em 2023 ([ADR-015](adrs/ADR-015-rejeicao-do-meilisearch-na-busca.md)). O filtro vigente é `ilike`. As fontes não mostram um filtro melhor depois do revert.

7. **Chaves de criptografia.** CPF e notas dependem da chave da aplicação; o hash do CPF depende de `CPF_HASH_KEY`. As fontes não descrevem rotação. Trocar a chave com dado já gravado não tem procedimento neste repositório. O `.env.example` traz uma `APP_KEY` e uma `CPF_HASH_KEY` fixas, marcadas para desenvolvimento. Não são segredo de produção, e também não podem ser reutilizadas fora desse ambiente: o hash do seed foi calculado com essa chave de CPF.

8. **O entrypoint semeia o banco quando sobe o PHP-FPM.** `docker/entrypoint.sh` roda `migrate --force` e `db:seed --force` antes de aceitar requisição. É o comportamento do compose de desenvolvimento. O repositório não tem outro entrypoint. Usar a mesma imagem, com o mesmo comando `php-fpm`, num banco que não seja o de desenvolvimento, aplica seed de clínica de teste.

9. **E-mail de usuário é único no banco inteiro, não por clínica.** Dois tenants não podem cadastrar o mesmo e-mail de equipe. Paciente, ao contrário, é único por (`tenant_id`, `email`). As fontes não discutem essa diferença.

10. **Lembrete e fuso.** O comando compara o horário no fuso da clínica (`Tenant::agora()`), em PHP. Isso é o comportamento depois do hotfix de 8 de novembro de 2022, em que a comparação em UTC adiantava o lembrete três horas. O fuso padrão da aplicação também é `America/Sao_Paulo`. Clínica com outro fuso depende da coluna `tenants.timezone` estar certa; o código usa essa coluna.
