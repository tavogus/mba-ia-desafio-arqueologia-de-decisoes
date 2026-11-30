# ADR-003: Isolamento por um schema PostgreSQL por clínica

- Status: Superseded
- Date: 2019-04-02
- Superseded by: [ADR-014](ADR-014-tenant-id-com-escopo-global.md)

## Contexto

O sistema ia guardar dados de saúde. No kickoff de 2 de abril de 2019, Helena Duarte trouxe a orientação do advogado da empresa, Dr. Otávio: como a LGPD trata dados de saúde como sensíveis, os dados de cada clínica deveriam ficar isolados da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica para outra.

O documento de arquitetura de 2019 repete essa orientação, sem nomear o advogado: "Essa foi a orientação do advogado da empresa." As duas fontes concordam sobre o motivo. Não há divergência.

## Opções consideradas

1. Um schema por clínica no mesmo banco (`clinica_<slug>`), com a aplicação apontando para o schema da clínica do usuário logado.
2. Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas.

A opção 2 foi descartada na mesma reunião pelo risco de vazamento: uma consulta sem o filtro mostraria dados de outra clínica. Com schemas separados, uma consulta esquecida não enxerga a outra clínica.

## Decisão

Isolar cada clínica num schema PostgreSQL próprio, dentro do mesmo banco. O schema `public` guardaria o que é comum (clínicas e usuários da equipe). Cada clínica teria um schema `clinica_<slug>` com as tabelas do dia a dia. A aplicação identificaria a clínica pelo usuário logado e ajustaria o `search_path` a cada requisição.

Rafael ficou responsável por um meio de rodar as migrations em todos os schemas e de criar o schema quando uma clínica nova entrasse. Isso foi implementado em maio de 2019: middleware `DefinirSchemaTenant`, migrations em `database/migrations/tenant`, comandos `tenants:migrate` e `tenants:criar`.

## Consequências positivas

Uma consulta que esqueça o filtro da clínica não lê a tabela de outra clínica, que era o risco que o advogado e a ata queriam evitar. O documento de arquitetura de 2019 descreve esse efeito como a razão do desenho.

## Consequências negativas

Na ata, Rafael já registrou o custo imediato: seria preciso migrar todos os schemas e criar o schema de cada clínica nova.

O postmortem de 12 de abril de 2022 registra a consequência que esse desenho produziu com 380 clínicas: o `tenants:migrate` aplica a migration schema por schema, o tempo total é a soma dos schemas, e publicar o código antes de todos os schemas migrarem deixa o sistema num estado misto. Na release do campo `convenio`, o comando levou cerca de 5h30. Essa consequência é o contexto da decisão que substitui esta, na [ADR-014](ADR-014-tenant-id-com-escopo-global.md).

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "Dados das clínicas e LGPD".
- Rastro: `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas".
- Rastro da consequência posterior: `docs/postmortems/2022-04-12-deploy-travado.md`.
- Commit `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (2019-05-08), "schema por clinica: migrations da clinica separadas e search_path no middleware", cria `app/Http/Middleware/DefinirSchemaTenant.php` e o diretório `database/migrations/tenant`.
- Commit `797ec444b306458bb6173a1cbd97143ba98c6a5b` (2019-05-10), comando `tenants:migrate`.
- Commit `47031f49b5fb8c2cf8b915da8a0f3ad6a994fb21` (2019-05-17), comando `tenants:criar`.
