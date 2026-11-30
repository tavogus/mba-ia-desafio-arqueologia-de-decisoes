# ADR-013: Criptografia de campo no CPF e nas notas clínicas

- Status: Accepted
- Date: 2022-05-04

## Contexto

O time avaliava unificar os dados das clínicas, que até então viviam em schemas separados ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)). A decisão de unificar é a [ADR-014](ADR-014-tenant-id-com-escopo-global.md) e só foi tomada em 20 de maio de 2022. Antes disso, Rafael Lima consultou a DPO.

Em 3 de maio de 2022 Paula Mendes, encarregada de dados da consultoria externa, respondeu por e-mail. Entendeu que a equipe avaliava deixar de separar cada clínica no seu espaço no banco e passar a guardar os dados juntos, identificando a clínica de cada registro. Do ponto de vista da LGPD isso não era proibido, e mudava a proteção que a separação dava. Em 4 de maio Rafael respondeu que fariam o que ela pediu antes de qualquer unificação, e encaminhou o e-mail ao time.

## Opções consideradas

Paula comparou duas proteções e rejeitou uma delas como suficiente:

1. Criptografia de disco do banco gerenciado na AWS, que já estava ligada. Ela pediu que continuasse, e disse que não bastava: protege contra alguém levar o disco ou um backup, e não protege contra acesso pela aplicação nem contra consulta. Com tudo numa base só, qualquer pessoa ou rotina com acesso ao banco, ou uma consulta que traga registro de outra clínica, veria o dado em texto claro.
2. Criptografia na aplicação, campo a campo, de notas clínicas e CPF, antes de gravar. Quem olha a tabela vê texto embaralhado. Só a aplicação, com a chave, lê.

Ela também rejeitou unificar e criptografar depois, ou fazer as duas coisas ao mesmo tempo. A migração para a base única só deveria ocorrer depois da criptografia em produção e da conversão dos dados já gravados.

Para a busca por CPF, que a recepção faz o tempo todo, o campo criptografado não pode ser pesquisado direto. Ela pediu uma impressão digital do CPF: um valor calculado com chave secreta, sempre igual para o mesmo CPF, sem permitir voltar ao número. A busca compara essa impressão. A chave desse cálculo fica separada do banco, como a chave de criptografia.

Não há, no e-mail, outro algoritmo nomeado. Needs Input: as fontes não registram comparação entre formas de criptografia de campo, nem entre HMAC e outro tipo de impressão digital. O time adotou o que a DPO descreveu.

## Decisão

Criptografar CPF e notas clínicas na aplicação antes de qualquer unificação de schemas. Guardar ao lado do CPF um hash com chave para a busca. Converter os dados existentes. Rafael confirmou isso em 4 de maio de 2022.

A ata de 20 de maio registra que os casts e o `cpf_hash` já estavam em produção desde 17 de maio, e que faltava confirmar o comando de conversão em todos os schemas. Os commits batem com essa janela: criptografia em 10 de maio, coluna de hash em 12 de maio, comando de conversão em 17 de maio. O cast vigente é o `encrypted` do Laravel em `cpf` e em `notas_clinicas`. O hash vigente é HMAC-SHA256 com a chave `CPF_HASH_KEY`, fora do banco.

## Consequências positivas

Quem lê a tabela sem a chave da aplicação não lê o CPF nem a nota clínica, que era a proteção que a DPO pediu para o caso de a separação física deixar de existir. A busca por CPF continua, pela impressão digital, sem precisar do número em claro na coluna pesquisável. A criptografia de disco permanece como proteção de outro risco, o do disco ou do backup, e não substitui esta.

A [ADR-014](ADR-014-tenant-id-com-escopo-global.md) tomou esta entrega como condição para começar a unificação.

## Consequências negativas

O CPF deixa de ser pesquisável na própria coluna. A busca passa a depender da chave do hash e de a aplicação calcular a mesma impressão. Paula registrou que a chave fica separada do banco. Se a chave de criptografia se perde, o texto embaralhado não volta; o e-mail não desenvolve esse cenário. Needs Input: as fontes não registram procedimento de rotação de chave nem o que fazer se `APP_KEY` ou `CPF_HASH_KEY` forem trocadas com dado já gravado.

Paula também pediu atualizar o RIPD de 2021 quando houvesse data, testes de que uma clínica não vê a outra, e restringir o acesso direto ao banco de produção, com registro desse acesso. O e-mail do Rafael diz que avisaria quando tivessem data para o RIPD. Needs Input: o material exportado não mostra se o RIPD foi atualizado nem como o acesso direto ao banco passou a ser controlado.

## Evidências

- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail de 2022-05-03 e resposta de 2022-05-04).
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração".
- Commit `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10), "feat: criptografia de cpf e notas clínicas".
- Commit `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12), "feat: busca de paciente por cpf com hash".
- Commit `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (2022-05-17), "chore: comando para criptografar dados existentes".
- Arquivos vigentes: `app/Models/Paciente.php`, `app/Models/Agendamento.php` e `app/Criptografia/HashCpf.php`.
