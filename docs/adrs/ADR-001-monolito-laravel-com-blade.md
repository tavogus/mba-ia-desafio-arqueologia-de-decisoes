# ADR-001: Monólito Laravel com interface em Blade

- Status: Accepted
- Date: 2019-04-01
- Relates to: [ADR-008](ADR-008-api-rest-versionada-no-monolito.md)

## Contexto

O Horalis precisava estar em produção para três clínicas parceiras no começo de julho de 2019. O prazo de três meses era inegociável: a primeira mensalidade passava a contar em julho. O escopo combinado com as clínicas era agenda, cadastro de pacientes, marcação pela recepção e lembrete por e-mail. Ficavam fora do MVP o aplicativo do paciente, pagamento online, prontuário completo e integração com convênios.

Em 1º de abril de 2019 o repositório já nascia como projeto Laravel, e no mesmo dia o frontend do esqueleto (Vue, Webpack Mix e `package.json`) era removido. No dia seguinte, a ata do kickoff técnico registrou a escolha e a alternativa descartada.

## Opções consideradas

1. Monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem frontend separado.
2. Back-end em Node com uma SPA em React.

A segunda opção foi descartada na reunião de 2 de abril de 2019. Ninguém do time tinha experiência real com essa combinação, e o prazo do MVP não comportava a curva de aprendizado nem a manutenção de dois projetos (API e front). Rafael Lima comentou que poderia fazer sentido rever a escolha no futuro, se houvesse aplicativo ou um front mais rico, e que não era o caso naquele momento.

## Decisão

Fazer um único sistema em Laravel, com as telas da recepção e dos profissionais em Blade. Os motivos registrados na ata são: Rafael e Juliana Prado já dominavam PHP e Laravel e já tinham entregado projetos assim; três meses não davam espaço para aprender outra stack nem para manter dois projetos; as telas do MVP eram formulários e listagens, sem necessidade de interface muito dinâmica.

O documento de arquitetura de junho de 2019 descreve o mesmo desenho e fixa a versão da época, Laravel 5.8. Esse documento não foi atualizado depois de julho de 2019. A permanência do monólito com Blade no código atual é o que esta ADR registra como decisão; as trocas posteriores de versão de PHP e de Laravel não são outra decisão e estão listadas no índice como candidatos que não pediram ADR.

## Consequências positivas

- Um só projeto para o time que já entregava Laravel, dentro do prazo do MVP.
- Cada tela é uma view Blade, sem build de JavaScript, como o documento de arquitetura de 2019 descreve.

## Consequências negativas

Needs Input: a ata e o documento de arquitetura de 2019 não registram desvantagens da escolha do monólito com Blade. O comentário de Rafael sobre rever a escolha se surgisse um aplicativo ou um front mais rico não descreve um problema concreto do desenho adotado.

## Evidências

- Commit `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01), "projeto inicial (laravel 5.8)", em `composer.json`.
- Commit `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (2019-04-01), "remove frontend do skeleton, vamos de blade puro", que apaga `package.json` e o esqueleto Vue.
- Commit `5a498bb8a93614db298546dc8c2f09429c493f38` (2019-04-04), layout base do painel.
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "Stack e forma de construir o sistema".
- Rastro contemporâneo, desatualizado quanto à versão: `docs/ARQUITETURA.md`, escrito no commit `fd9a48764f2cfbbe595057b5ff2eeb2d333c2450` (2019-06-14) e atualizado no commit `dd800dc703a33e15139ca3cc6f00916bcc3798af` (2019-07-03).
