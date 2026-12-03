# Arqueologia de decisões do Horalis

Este repositório entrega as decisões arquiteturais da Horalis reconstruídas das fontes, o desenho do sistema como ele está no HEAD e o relato de como a IA foi conduzida nesse trabalho. O enunciado original permanece no commit [`683762ff17c93179b597bb06c703a80d82d82d06`](https://github.com/tavogus/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md).

## Onde está cada parte

| Parte | Caminho |
|-------|---------|
| ADRs, em ordem cronológica | [`docs/adrs/ADR-001-monolito-laravel-com-blade.md`](docs/adrs/ADR-001-monolito-laravel-com-blade.md) até [`docs/adrs/ADR-015-whatsapp-principal-com-fallback-sms.md`](docs/adrs/ADR-015-whatsapp-principal-com-fallback-sms.md) |
| Índice, linha do tempo, grafo e o que não virou ADR | [`docs/adrs/README.md`](docs/adrs/README.md) |
| HLD do sistema de hoje | [`docs/HLD.md`](docs/HLD.md) |
| C4 contexto, containers e componentes | [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml), [`docs/c4/horalis-c2.puml`](docs/c4/horalis-c2.puml), [`docs/c4/horalis-c3.puml`](docs/c4/horalis-c3.puml) |

Ordem de leitura: este arquivo, o índice das ADRs, as ADRs na ordem do número, o HLD e, por último, os três PlantUML. O HLD e o C4 descrevem o mesmo sistema, o do HEAD. Várias ADRs descrevem decisão que já foi substituída; o status no topo de cada uma diz qual é qual. `docs/ARQUITETURA.md` é fonte de 2019, não é o retrato atual.

## Ferramentas

Usei o Cursor, com o modelo Grok 4.7, para ler o repositório, cruzar o git com os rastros e escrever os documentos. O git foi lido no clone completo (163 commits, sem `--depth`): mensagem, data, autor, diff e `git log -S` / `git show <commit>:<arquivo>`. Nenhum hash foi aceito de memória.

Li os prompts do marketplace do curso em [devfullcycle/claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place), nos plugins `adrs-management` e `diagrams-generator`, para lembrar a regra dos 3 Es, o formato MADR e a biblioteca C4 do PlantUML. Não colei a saída desses geradores. O gerador de ADR, em português, traduz o status e a marca Needs Input, troca o formato da data e não cita commit. O gerador de C4 parte de um FDD, e este repositório não tem FDD. Os diagramas saíram do `docker-compose.yml`, das rotas e dos clientes HTTP que o HEAD ainda chama.

A compilação dos `.puml` foi conferida com o `plantuml.jar` 1.2024.8 (`java -jar plantuml.jar -checkonly`), o mesmo tipo de checagem descrita no enunciado. O jar não faz parte do repositório.

## Como o trabalho foi organizado

1. Li `contexto/LEIA-ME.md` antes do resto dos rastros. Ele avisa que o material é incompleto, que há decisão sem a conversa, e que mensagem de chat não é ata.
2. Li as duas atas, o e-mail da DPO, o postmortem e os dois canais do Slack, e só então o `git log` inteiro, do primeiro commit (2019-04-01) ao enunciado. A lista de assuntos saiu da interseção: o que o git muda de estrutura e o que um rastro explica, ou deixa de explicar.
3. Separei candidato de ADR pela regra dos 3 Es (estrutural, evidente e estável, as três). Upgrade de framework, formatador, número de retry, health check, gzip, tag do Postgres, extração de serviço, lista de espera, classe de e-mail morta, Sentry, o contêiner de scheduler e o teste de Scout com Meilisearch ficaram no índice, com o E que falhou e o hash. O teste de busca entrou primeiro como ADR com status Rejected. A revisão mostrou que não cabe: durou as duas semanas combinadas e os três commits de 6 de junho de 2023 reverteram tudo. Não sobrou código. Falha em estável.
4. Para cada ADR que ficou, li o diff do commit citado e o arquivo no HEAD ou no commit em que ele existia. Data da ADR é uma data que está num commit ou num rastro citado, dentro da janela entre o primeiro registro e o último commit que implementa a decisão.
5. Escrevi as ADRs em ordem cronológica, uma decisão por arquivo. Substituição, emenda e dependência foram nos dois lados quando a regra pede os dois (supersede e emenda). O HLD e o C4 foram escritos depois, só com o que o HEAD ainda contém, e linkam a ADR que ainda vale.
6. Rodei o `-checkonly` nos três níveis antes de encerrar, e um script conferiu cada hash citado com `git cat-file -e` e cada caminho com `git log`.

## Prompts

O primeiro serviu para montar a lista, antes de escrever qualquer ADR. Peço as fontes e proíbo motivo inventado:

```text
Você tem o git log completo do Horalis (hash, data, autor, assunto) e o texto integral de contexto/ e docs/ARQUITETURA.md e docs/postmortems/. Liste decisões que mudam estrutura, integração, persistência ou deploy.

Para cada uma, devolva só o que estiver escrito numa fonte:
- data do primeiro registro (commit ou rastro, o que for antes)
- hashes e caminhos de arquivo que implementam
- opções que o texto nomeia, com a frase que descarta cada uma
- se duas fontes dão motivos diferentes para a mesma decisão, cite as duas e não escolha ainda

Se o motivo ou a alternativa não aparecer, escreva Needs Input e o que falta. Não complete com o que seria razoável. Não junte duas decisões no mesmo item. Não marque como decisão: upgrade de Laravel, formatador, ajuste de timeout, campo novo de cadastro, correção de bug.
```

O segundo é o que usei para redigir cada ADR, um item da lista por vez, com o diff do commit e o trecho do rastro já colados. Adapta o MADR do plugin do curso: status e Needs Input ficam em inglês, a data é AAAA-MM-DD, e a evidência cita o hash, coisa que o gerador do curso não faz.

```text
Escreva uma ADR em português, um arquivo, uma decisão. Use só o diff e o rastro colados abaixo.

Metadados, com estes nomes em inglês: Status (Proposed, Accepted, Rejected, Deprecated ou Superseded) e Date AAAA-MM-DD. A data tem de ser a de um commit ou de um rastro que você vai citar. Se houver relação, use exatamente: supersedes, superseded by, amends, amended by, depends on ou relates to, com link para o outro arquivo.

Seções: Contexto, Opções consideradas, Decisão, Consequências positivas, Consequências negativas, Evidências. Em Evidências, pelo menos um hash de 40 caracteres e um caminho que exista no git.

Não traduza Needs Input. Não traduza o status. Não invente opção, custo ou consequência. Onde a fonte não diz o porquê ou não nomeia alternativa, deixe Needs Input dizendo o que falta. Onde as fontes discordam, registre as duas e adote a contemporânea da decisão, não o relato mais tardio.
```

O terceiro foi o do C4, no lugar do FDD que o plugin pedia:

```text
Gere três arquivos PlantUML com !include <C4/C4_Context>, <C4/C4_Container> e <C4/C4_Component>. Fonte: docker-compose.yml, routes/api.php, routes/web.php e as classes que fazem HTTP para fora. É o sistema de hoje.

C1: pessoas e sistemas externos que o HEAD ainda chama. C2: cada serviço do compose é um container; cada Rel tem a tecnologia ou o protocolo. C3: só o container PHP-FPM, não o worker. Não desenhe Mailhog, Meilisearch, schema PostgreSQL por clínica, disco local de anexo, sessão em arquivo nem canal de e-mail. Não invente balanceador: o compose não tem, e o TrustProxies do HEAD não define proxies.
```

## Onde a IA errou, e o que denunciou o erro

**Tratar `docs/ARQUITETURA.md` como o sistema atual.** O primeiro rascunho descrevia produção na VPS, um schema por clínica, anexo no disco local, sessão em arquivo e lembrete síncrono por SMTP. O documento diz isso, e diz também "Laravel (5.8)" e "Última atualização: julho de 2019". O `composer.json` do HEAD pede PHP `^8.2` e `laravel/framework` `^10.10`. `config/database.php` fixa `search_path` em `public`. `app/Anexos/ArmazenamentoAnexos.php` usa o disco `s3`. `config/session.php` tem padrão `redis`. `config/lembretes.php` lista `whatsapp` e `sms`. O `docker-compose.yml` não tem serviço `mailhog`. O commit `dd800dc703a33e15139ca3cc6f00916bcc3798af` é a última atualização daquele documento, em 2019-07-03. O HLD passou a abrir dizendo que esse arquivo não é o retrato de hoje.

**Achar que a aplicação ainda confia em qualquer proxy.** O commit `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11) grava `protected $proxies = '*'` em `app/Http/Middleware/TrustProxies.php`. Um rascunho de HLD e de C2 colocou um balanceador na frente do nginx por causa dessa linha e do postmortem de 2022. O arquivo no HEAD tem `protected $proxies;` sem valor. `git show 40d1dc920a67d06ba275319ba5a08b52ea31e078 -- app/Http/Middleware/TrustProxies.php` mostra o upgrade para Laravel 10, em 2023-07-11, devolvendo a propriedade vazia. A máscara de headers com `HEADER_X_FORWARDED_AWS_ELB` ficou. Não há mensagem no Slack sobre essa volta. Saiu do diagrama e entrou nos riscos do HLD. O C2 não desenha balanceador: o compose não tem esse serviço.

**Trocar o motivo da unificação pelo slide de 2023.** O rascunho da ADR de `tenant_id` dizia que a troca de schema foi para reduzir a conta do RDS, citando Helena Duarte e Thiago Fonseca em 17 de outubro de 2023 no #geral. A ata `contexto/atas/2022-05-20-reuniao-tenancy.md`, do dia da decisão, diz o contrário: o motivo é a migration rodar uma vez e o deploy deixar de ter estado misto. O mesmo parágrafo registra que a possível redução do RDS foi efeito colateral, e que Rafael pediu para não vender a mudança como economia. A fala de 2023 confirma que a conta caiu; não reabre a decisão. A ADR-014 adota a ata e guarda as duas versões.

**Atribuir o commit errado ao Sentry.** Na primeira passada do log, `2bc64ae064287f55df5d36950b667cfa4c472758` foi anotado como "log diário" e `abd9fdd7917de0ea5ec16cd823e33fa7578395af` como Sentry. `git log -1 --format='%s' 2bc64ae064287f55df5d36950b667cfa4c472758` devolve `sentry` (2019-09-10). O outro commit, de 2019-08-20, tem assunto `log diario` e mexe só em `.env.example`. Nenhum dos dois virou ADR; os dois estão no índice, com o hash certo. O erro teria colocado a evidência do Sentry no commit do canal de log.

## O que ficou de fora de propósito

Código, teste, compose, rastros e o documento de 2019 não foram alterados. Não há ADR de decisão nova, nem opinião sobre se a decisão antiga foi boa. Risco que o código de hoje mostra, e que ninguém decidiu, está na seção de riscos do HLD.
