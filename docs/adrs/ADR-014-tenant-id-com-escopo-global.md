# ADR-014: Schema único com tenant_id e escopo global

- Status: Accepted
- Date: 2022-05-20
- Supersedes: [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
- Depends on: [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md)

## Contexto

Em 12 de abril de 2022 o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas. O postmortem pede, como ação, avaliar o modelo de multi-tenancy, com Rafael Lima, até 20 de maio de 2022. A reunião desse dia cumpriu a ação. Rafael lembrou os dois problemas que qualquer opção precisava resolver: o tempo de migration cresce com o número de clínicas (380 na data, previsão comercial de passar de 600 até o fim de 2023) e, durante o deploy, parte das clínicas fica no schema novo e parte no antigo.

A reunião também leu o e-mail da DPO de 3 de maio. A unificação só começaria depois da criptografia de campo em produção e da conversão dos dados existentes ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md)). A ata diz que os casts e o `cpf_hash` já estavam em produção desde 17 de maio, e que faltava confirmar o comando de conversão em todos os schemas.

## Opções consideradas

A ata registra quatro opções.

1. Manter um schema por clínica e rodar as migrations em paralelo. Juliana Prado tinha um protótipo: um job por schema, vários workers. Em cópia do banco, 8 processos reduziriam 5h30 para cerca de 50 minutos. Descartada. Só reduz o tempo. O tempo continua crescendo com o número de clínicas, o deploy continua com estado misto, e o paralelismo é limitado pela carga que o banco aguenta. Thiago Fonseca lembrou que índices em tabelas grandes, em paralelo, podem derrubar o desempenho para todos.
2. Um banco por clínica. Thiago levantou por completude. Descartada. Piora a migração (380 bancos em vez de 380 schemas, cada um com conexão própria) e complica custo e conexões: aplicação e worker abririam conexões para muitos bancos, e o limite de conexões do RDS já preocupava.
3. Schema único com Row Level Security do Postgres. Beatriz Nogueira trouxe a opção. Descartada por dois motivos. Conflita com o pool de conexões: a política exige uma variável de sessão com a clínica a cada request ou transação, e a limpeza dessa variável; conexão reaproveitada pode herdar a variável anterior e enxergar outra clínica. Os jobs teriam o mesmo cuidado. E ninguém do time dominava RLS; erro de política é difícil de ver em teste, e o time não se sentiu seguro para operar isso em produção naquele momento. Rafael registrou que a ideia podia ser revisitada se o time ganhasse experiência, e que não seria a base da mudança.
4. Schema único com coluna `tenant_id` e escopo global na aplicação. Proposta de Rafael e Marcos Teixeira. Foi a escolhida.

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id`. Uma trait nos models (`BelongsToTenant`) aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação. Um middleware identifica a clínica do usuário logado, ou do token na API, e guarda o tenant da requisição. Os jobs carregam o `tenant_id` no payload. O comando `tenants:migrate` deixa de existir; volta o `php artisan migrate` normal.

A migration passa a rodar uma vez, independentemente do número de clínicas. O deploy deixa de ter estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém.

A ata lista a implementação: trait, escopo e middleware com Rafael; migrations com `tenant_id` com Marcos; API e jobs com Beatriz; um comando único para copiar os dados dos schemas `clinica_<slug>` para o schema único, preenchendo `tenant_id`, com verificação de contagem, com Rafael; testes de isolamento com Marcos e Beatriz; ensaio em cópia de produção com Thiago; janela num sábado, fora do horário comercial. Em 27 de junho de 2022 Thiago escreveu que a janela de sábado tinha terminado, com contagens batendo e o Sentry tranquilo. O commit que remove o schema por clínica é de 28 de junho.

## Divergência entre as fontes

Há duas leituras do motivo, e elas não dizem a mesma coisa.

A ata de 20 de maio de 2022, escrita por Marcos no dia da reunião, diz que a opção foi escolhida porque a migration passa a rodar uma vez só e o deploy deixa de ter estado misto. Thiago citou, como efeito colateral, que com um schema só cairiam conexões e metadados e provavelmente daria para usar uma instância menor de RDS depois. A ata registra, em destaque, que isso não foi motivo da escolha. Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy.

Em 17 de outubro de 2023, no #geral, Helena Duarte preparava uma apresentação para o conselho e escreveu que o custo de infra tinha caído desde o ano anterior e que a unificação do banco foi para economizar no RDS. Thiago respondeu: "sim, a conta caiu bastante depois disso." Helena disse que colocaria no slide.

Esta ADR adota a ata de 20 de maio de 2022. É o registro da reunião em que a decisão foi tomada, escrito no mesmo dia, e é a única fonte que separa motivo de efeito colateral. A conversa de 2023 é dezesseis meses depois, num preparo de slide. A resposta do Thiago confirma que a conta caiu, o que a ata já previa como efeito, e não descreve outro processo de decisão. A queda da conta pode ser verdadeira e, ainda assim, não ser o motivo que a reunião registrou.

## Consequências positivas

A migration não acompanha mais o número de clínicas, e o deploy não fica com parte das clínicas no schema novo e parte no antigo. Era o par de problemas que Rafael colocou como filtro de qualquer opção.

O efeito de menos conexões, menos metadados e possivelmente uma instância menor de RDS foi citado pelo Thiago e explicitamente excluído do motivo. Aconteceu, segundo o #geral de 2023, uma queda da conta. Isso fica aqui como efeito observado nas fontes, não como razão da escolha.

## Consequências negativas

A ata registra os riscos que a reunião aceitou.

Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação combinada foi teste de isolamento entre clínicas e revisão obrigatória de qualquer uso de `withoutGlobalScopes` ou `DB::table`.

A separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro. A mitigação combinada foi a condição da [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md): criptografia de CPF e notas clínicas já em produção, com os dados existentes convertidos, antes de unificar.

A ata também diz que os jobs carregariam o `tenant_id` no payload. Needs Input: o job de lembrete, no commit que remove o schema e no código atual, carrega o id do agendamento e não um `tenant_id`. As fontes não explicam essa diferença entre a ata e o código.

## Evidências

- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md`.
- Rastro da divergência posterior: `contexto/slack/geral.md`, mensagens de 2023-10-17.
- Rastro do problema que a reunião respondeu: `docs/postmortems/2022-04-12-deploy-travado.md`.
- Commit `396964c118618412a1348f5e32f91c7936a3d59d` (2022-06-07), "feat: escopo global de tenant nos models", em `app/Tenancy/BelongsToTenant.php`.
- Commit `e75b0d0be105ca7bb80710b31dff58e9f4a14d43` (2022-06-08), "feat: middleware IdentificarTenant", em `app/Http/Middleware/IdentificarTenant.php`.
- Commit `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09), "feat: tabelas da clínica no schema public com tenant_id".
- Commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28), "refactor: remove schema por clínica".
- Rastro da janela: `contexto/slack/arquitetura.md`, mensagem de 2022-06-27.
- Arquivo vigente do job citado no Needs Input: `app/Jobs/EnviarLembreteAgendamento.php`.
