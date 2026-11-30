# ADR-015: Não adotar Meilisearch na busca de pacientes

- Status: Rejected
- Date: 2023-06-06

## Contexto

Em 9 de maio de 2023 Marcos Teixeira levou ao #geral a reclamação das clínicas grandes: se a recepção digita o nome com erro ou sem acento, a busca não acha. Ele e Thiago Fonseca queriam testar Laravel Scout com Meilisearch. Helena Duarte, depois da explicação, disse que queria isso. Rafael Lima aceitou como teste: duas semanas e o time decidiria. Marcos fechou que trariam os números.

A busca que existia, e que continuou, é o filtro por nome no PostgreSQL. Não há ADR anterior só para esse filtro: ele não foi uma decisão de arquitetura registrada; era a consulta do painel.

Entre 16 e 18 de maio entraram o Scout, o Meilisearch no compose e a indexação dos pacientes. Em 24 de maio Juliana Prado viu o índice da Serra Azul desatualizado: paciente novo não aparecia. Thiago explicou que o Meilisearch tinha reiniciado de madrugada, as atualizações daquela hora se perderam, reindexou e ia colocar alerta.

Em 6 de junho Marcos trouxe o resultado do teste.

## Opções consideradas

1. Adotar Scout e Meilisearch como busca de pacientes do painel. Era o teste. A qualidade esperada, na explicação do Marcos para a Helena, era achar a pessoa quando a digitação erra ou tira o acento ("Joao Sauza" para "João Souza").
2. Não adotar e permanecer na busca do banco. Foi o desfecho. Thiago acrescentou que a maior clínica tinha uns 30 mil pacientes, que a busca no banco dava conta, e que, se precisasse, dava para melhorar o filtro por nome.

Não há terceira ferramenta nomeada no canal.

## Decisão

Não ficar com o Meilisearch. Marcos registrou o motivo: é mais um serviço para manter (índice, reindexação quando falha, backup, alerta) e, para o volume da época, a diferença foi pequena. Rafael autorizou reverter: "era pra isso que servia o teste." No mesmo dia três commits revertem a indexação, o Meilisearch no compose e o Scout. Em 7 de junho Thiago registrou que o container do Meilisearch estava desligado.

O status desta ADR é Rejected porque a proposta adotada no teste — busca de pacientes no Meilisearch — foi recusada. O código do HEAD não contém Scout nem Meilisearch.

## Consequências positivas

Deixam de existir o índice, a reindexação, o backup e o alerta de mais um serviço, que foi o custo que Marcos e Thiago apresentaram como decisivo. A busca por nome do painel continua no PostgreSQL, com `ilike` sobre o nome.

## Consequências negativas

A reclamação que abriu o teste continua sem o buscador que a endereçava: nome com erro ou sem acento não é o que o filtro `ilike` resolve. Thiago deixou registrado que, se precisasse, dava para melhorar o filtro por nome. Needs Input: as fontes não mostram se esse filtro foi melhorado depois, nem qual foi a diferença numérica que Marcos chamou de pequena. O export não traz a planilha nem os números do teste, só o julgamento.

O episódio de 24 de maio fica como o tipo de falha que eles citaram para não manter o serviço: o índice reiniciou e perdeu atualização, e um paciente novo sumiu da busca até a reindexação.

## Evidências

- Rastro: `contexto/slack/geral.md`, mensagens de 2023-05-09, 2023-05-18, 2023-05-24, 2023-06-06 e 2023-06-07.
- Commit `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16), "feat: busca de pacientes com scout (poc)", cria `config/scout.php`.
- Commit `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (2023-05-16), "chore: meilisearch no compose", em `docker-compose.yml`.
- Commit `8629f57bfac93805951caaa655e00a959f5058b8` (2023-05-18), "feat: indexa pacientes no meilisearch".
- Commit `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06), revert do Scout.
- Commit `307e5646c83b09b9c5473f5ad69b03268945080b` (2023-06-06), revert do Meilisearch no compose.
- Commit `a9de541185860b5e164fdb14b2c329185673d6e7` (2023-06-06), revert da indexação.
- Arquivo vigente da busca por nome: `app/Http/Controllers/PacienteController.php`.
