# ADR-008: API REST no monólito, com a versão na URL

- Status: Accepted
- Date: 2021-02-17
- Relates to: [ADR-001](ADR-001-monolito-laravel-com-blade.md), [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md)

## Contexto

Em 17 de fevereiro de 2021 Rafael Lima registrou no #arquitetura que ele e Beatriz Nogueira tinham fechado o escopo da primeira versão do aplicativo do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Beatriz perguntou pela API, porque até então tudo era Blade. Rafael respondeu que a API moraria no mesmo monólito, em `routes/api.php`.

O documento de arquitetura de 2019, na seção "Próximos passos", dizia outra coisa sobre o formato futuro: "App do paciente em React Native, consumindo uma API GraphQL." Esse documento não foi atualizado depois de julho de 2019. A conversa de 2021 que sobreviveu no export não menciona GraphQL.

A autenticação dessa API é outra decisão, tomada na mesma conversa, e está na [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md).

## Opções consideradas

Onde a API fica: Rafael afirmou que ela mora no mesmo monólito. Needs Input: o export não registra a comparação com um serviço separado, embora o mesmo documento de 2019 listasse, nos próximos passos, separar a agenda num microsserviço em 2020. Não há, na conversa de 2021, o motivo de não seguir esse passo.

Formato e versão:

1. REST com a versão na URL, `/api/v1/...`. Beatriz argumentou que aplicativo de loja não permite forçar atualização e que paciente pode ficar meses na versão antiga. O contrato não poderia quebrar; se mudasse muito, nasceria `/api/v2` e a v1 continuaria até o público atualizar. A versão na URL seria mais fácil de ver no log e de rotear, e no aplicativo seria só a URL base.
2. Versão no header. Marcos Teixeira perguntou se não seria mais "correto". Beatriz respondeu que até seria, e manteve a URL pelos motivos acima. Rafael fechou: "vai de URL. simples."

Needs Input: a conversa de 17 de fevereiro de 2021 não explica por que a API não seguiu o GraphQL escrito no documento de 2019. As fontes não divergem sobre um motivo — uma não registra motivo nenhum para a troca de plano, a outra só anuncia o plano antigo.

## Decisão

Expor a API do aplicativo no mesmo monólito Laravel, em REST, com a versão no caminho `/api/v1`. A v1 permanece enquanto houver cliente antigo. Em 1º de agosto de 2023 Beatriz registrou que o aplicativo 3.0 continuava em `/api/v1` e que não tinha precisado de v2. Rafael concordou.

O contrato implementado em março de 2021 cobre token, horários livres, agendamentos do paciente e cancelamento. Reagendamento entrou depois, em 2024, no mesmo `POST` da v1, sem nova versão. Isso é evolução do contrato da v1, não uma segunda decisão de versionamento: as fontes não discutem abrir uma v2 para o reagendamento.

## Consequências positivas

A versão fica visível no log e na URL base do aplicativo, como Beatriz descreveu. Cliente antigo pode continuar na v1. O painel Blade da [ADR-001](ADR-001-monolito-laravel-com-blade.md) não foi substituído por outro frontend: a API foi acrescentada no mesmo processo.

## Consequências negativas

Needs Input: ninguém na conversa registrou desvantagem de colocar a API no monólito ou de versionar pela URL. O argumento de Marcos, de que o header seria mais "correto", não foi desenvolvido como consequência negativa da URL.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-02-17 e de 2023-08-01.
- Rastro do plano anterior, não atualizado: `docs/ARQUITETURA.md`, seção "Próximos passos".
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04), "feat(api): login do paciente por token".
- Commit `4f09b9cc92ba4f9a98cd5bb7c585511f180a7934` (2021-03-23), "test(api): endpoints da v1".
- Arquivo vigente do prefixo: `routes/api.php`.
