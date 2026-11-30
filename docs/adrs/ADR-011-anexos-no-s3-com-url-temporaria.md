# ADR-011: Anexos no S3, com URL temporária

- Status: Accepted
- Date: 2021-08-10
- Relates to: [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md), [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto

Até agosto de 2021 o anexo ficava no disco local do servidor. O documento de arquitetura de 2019 descreve o disco `anexos` em `config/filesystems.php`, e o download passava pelo Laravel, que conferia o login antes de entregar o arquivo.

Em 10 de agosto de 2021 Thiago Fonseca disse que tinha subido, no fim do dia anterior, a segunda instância da aplicação atrás do balanceador. Marcos Teixeira repassou a reclamação da Clínica Movimento: o exame enviado de manhã abria 404, e ele conseguia reproduzir uma vez sim, outra não. Juliana Prado explicou: o anexo ia para o disco local da instância que tinha recebido o upload; o download caía na outra. Rafael pediu para tirar a segunda instância até resolver. Thiago tirou. Na mesma manhã Rafael fechou para onde o arquivo iria. A sessão, que quebrava pelo mesmo tipo de causa, é a [ADR-012](ADR-012-sessoes-no-redis.md).

## Opções consideradas

A opção adotada está na mensagem do Rafael: anexos no S3; download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos; o arquivo nunca fica público.

Thiago completou o que faria no provedor: bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put e get nesse bucket. No desenvolvimento, o disco S3 apontaria para um MinIO no compose. Ele também faria o comando que copia o que já estava no disco local. Juliana faria o código de upload e download. O commit do dia 10 de agosto sobe mesmo a imagem do MinIO. O compose do HEAD não usa mais essa imagem: o commit `23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c` (2025-07-08) troca o servidor local da API S3. A decisão de tirar o arquivo do disco da instância permanece; a imagem local não faz parte dela.

Needs Input: ninguém nomeou outra forma de o arquivo ser visto pelas duas instâncias (disco compartilhado, volume de rede, ou fixar o paciente na mesma instância). A segunda instância foi desligada como contenção, não como a solução escolhida.

## Decisão

Guardar o anexo num bucket S3. A aplicação gera uma URL temporária de poucos minutos para o download. O objeto não é público. O bucket de produção leva bloqueio de acesso público, criptografia e uma role limitada a put e get. O que já estava no disco local seria copiado por um comando, arquivo por arquivo, atualizando o caminho no banco.

Em 18 de agosto Thiago registrou que os anexos tinham sido copiados (cerca de 41 mil arquivos) e que as duas instâncias estavam de volta no balanceador. Em 19 de agosto Juliana registrou que conferiu as contagens e apagou os arquivos do disco local.

## Consequências positivas

As duas instâncias passam a ler o mesmo arquivo, que era o 404 da Clínica Movimento. A URL expira em poucos minutos e o arquivo não fica público, que foi a condição que Rafael e Thiago registraram. Marcos testou upload e download alternando de instância e registrou que estava ok.

## Consequências negativas

Needs Input: o canal não registra desvantagem do S3 nem da URL que expira (link vencido na mão da recepção, custo do bucket, ou dependência da AWS para abrir um exame). O volume copiado, cerca de 41 mil arquivos, está no relato do Thiago como o tamanho da migração, não como um problema residual.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-08-10, 2021-08-12, 2021-08-18 e 2021-08-19.
- Rastro do desenho anterior: `docs/ARQUITETURA.md`, seção "Anexos".
- Commit `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10), "feat: disco s3 e serviço s3 local no compose", em `docker-compose.yml`.
- Commit `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11), "feat: anexos no s3 com url temporária".
- Commit `220dd2ef651ee0203c975ffa143af1b53adb5748` (2021-08-12), "chore: comando para migrar anexos locais para o s3".
- Arquivo vigente: `app/Anexos/ArmazenamentoAnexos.php` (disco `s3` e URL temporária). O disco está em `config/filesystems.php`.
