# ADR-009: Autenticação da API do paciente com Sanctum

- Status: Accepted
- Date: 2021-02-17
- Relates to: [ADR-008](ADR-008-api-rest-versionada-no-monolito.md)

## Contexto

Na conversa de 17 de fevereiro de 2021 sobre a API do aplicativo ([ADR-008](ADR-008-api-rest-versionada-no-monolito.md)), Beatriz Nogueira propôs o mecanismo de autenticação. O paciente precisava de um token para ver horários, marcar, listar e cancelar. O painel da equipe continuou com sessão; esta ADR não muda esse login.

No dia seguinte, ainda no modelo de um schema por clínica, Rafael descreveu onde o token ficaria e como a requisição acharia a clínica. Esse detalhe dependia do schema e deixou de valer quando o schema por clínica foi removido ([ADR-014](ADR-014-tenant-id-com-escopo-global.md)).

## Opções consideradas

1. JWT com `tymon/jwt-auth`, que Beatriz usava no emprego anterior.
2. Laravel Sanctum, com token opaco guardado no banco.

Juliana Prado objetou ao JWT stateless: é chato de revogar. Se o paciente perde o celular ou a clínica bloqueia o paciente, como derrubar o token? Beatriz respondeu com blacklist no cache ou token curto com refresh. Rafael fechou que isso reinventaria sessão em cima de JWT. O Sanctum resolvia: revogar é apagar a linha. Beatriz concordou e acrescentou que é oficial do Laravel, menos uma dependência de terceiro.

## Decisão

Autenticar o aplicativo com Sanctum, um token por dispositivo. Rafael resumiu o fechamento do dia, junto com o formato da API: "REST, /api/v1, Sanctum com um token por dispositivo."

Em 18 de fevereiro de 2021, Beatriz perguntou em qual schema ficaria `personal_access_tokens`, porque o paciente autentica antes de a aplicação saber a clínica. Rafael respondeu: no schema da clínica. O aplicativo mandaria o slug da clínica no login e no header `X-Clinica`, e o middleware ajustaria o `search_path` antes do Sanctum. O login implementado em março recebe o slug no corpo (`clinica`) e o middleware da época lia o header `X-Clinica`. Isso era parte de operar o Sanctum em cima do schema por clínica, não uma segunda decisão de produto.

## Consequências positivas

O token pode ser revogado apagando o registro, que era a objeção da Juliana ao JWT. A dependência é a do Laravel, não a biblioteca de terceiro que a Beatriz tinha sugerido primeiro. Há um token por dispositivo, como Rafael fechou: o login grava o nome do dispositivo no token.

## Consequências negativas

Needs Input: a conversa não registra desvantagem do Sanctum (expiração, rotação, ou o que acontece se o banco de tokens ficar indisponível).

A localização do token no schema da clínica, e o header `X-Clinica`, eram consequências do isolamento da [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md). Deixaram de existir com a remoção do schema. O código atual identifica a clínica pelo `tenant_id` do paciente dono do token, no middleware `IdentificarTenant`. O commit que registra esse ajuste é posterior e faz parte da implementação da [ADR-014](ADR-014-tenant-id-com-escopo-global.md), não de uma troca do Sanctum.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-02-17 e 2021-02-18.
- Commit `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02), "feat(api): instala sanctum".
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04), "feat(api): login do paciente por token", em `app/Http/Controllers/Api/V1/AuthController.php`. Nesse commit o middleware `app/Http/Middleware/DefinirSchemaTenant.php` lia o header `X-Clinica`.
- Arquivos vigentes: `routes/api.php` (middleware `auth:sanctum`) e `app/Models/Paciente.php` (`HasApiTokens`).
- Commit `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (2022-07-12), "fix(api): tenant identificado pelo dono do token", que mostra a identificação depois do fim do schema.
