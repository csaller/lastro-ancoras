# lastro-ancoras

Cópia pública dos hashes de âncora do livro do Lastro, o sistema da Defesa Civil de Pelotas para doações, abrigos e estoque (Hackapel 2026, desafio Pelotas Resiliente).

Este repositório contém só dados públicos de hash. Nenhum segredo, token, senha ou dado pessoal.

> Os dados do livro de produção são de demonstração: abrigos, doações e estoque do seed não são reais.

## Por que existe

O Lastro guarda tudo num livro de registros encadeado por hash. A âncora é um registro do próprio livro que junta a ponta da cadeia com a aleatoriedade mais recente da rede drand. Mas o hash da âncora só existia dentro do Lastro: quem administra o banco poderia reescrever a cadeia inteira e recalcular os hashes.

Guardar o hash fora do Lastro, em lugares que o Lastro não controla, dá a uma terceira parte o registro de que o livro tinha aquele hash naquela data:

- este repositório, com histórico de commits feito pelo GitHub Actions (o sistema auditado não é quem publica);
- o [Internet Archive (Wayback Machine)](https://web.archive.org), que salva cópias datadas de `/api/publico/ancora` e `/api/publico/transparencia`.

## O que a âncora prova

- A cadeia do livro existia exatamente assim, com aquela ponta e aquele hash, em algum momento entre a rodada do drand (ninguém conhecia a aleatoriedade antes dela) e a data do commit ou do snapshot (o que veio primeiro).

## O que a âncora não prova

- Que o conteúdo dos registros é verdadeiro. Um registro falso, feito antes da âncora, fica ancorado do mesmo jeito.
- Que a cadeia não foi reescrita antes de a âncora ser publicada aqui. A garantia vale a partir da data de cada publicação.
- Que quem publica aqui é neutro em tudo: o workflow lê o endpoint do Lastro. A neutralidade está em quem grava a data (GitHub e Internet Archive), não em quem escolhe o que ler.
- A assinatura BLS da rodada do drand não é verificada pelo Lastro. A rodada é conferível no próprio drand.

Este método fornece carimbo de terceiros e histórico público. Não é "à prova de adulteração".

## Arquivos

| Arquivo | O quê |
|---|---|
| `ancoras.jsonl` | Uma linha por âncora observada: `seq`, `ts`, `hash`, `pontaSeq`, `pontaHash`, `rodada`, `aleatoriedade`, `cadeiaDrand`, `coletadoEm`. Não repete linha quando nada mudou. |
| `wayback.jsonl` | Uma linha por snapshot distinto no Wayback: `alvo`, `snapshot`, `coletadoEm`. A data real da captura é a que aparece na URL do `snapshot`. O Wayback reaproveita uma captura recente em vez de criar outra, então um pedido repetido em pouco tempo devolve o mesmo snapshot. |
| `.github/workflows/coletar.yml` | Roda a cada 6 horas e sob demanda. Anexa a âncora nova, faz commit com o `GITHUB_TOKEN` e depois pede ao Wayback que salve os endpoints. |

A coleta do hash vem primeiro. O Wayback é melhor esforço: se falhar ou limitar a chamada, o workflow só avisa no log e a coleta do hash continua valendo.

## Como conferir hoje

1. Pegue a âncora atual: `curl -s https://lastro.csaller.dev/api/publico/ancora | jq .ultima`.
2. Compare `hash`, `seq` e `rodada` com a última linha de `ancoras.jsonl` aqui e com o snapshot do Wayback (lista em `wayback.jsonl`). Para ver o JSON cru de um snapshot, ponha `id_` depois da data na URL, por exemplo `https://web.archive.org/web/20261213135539id_/https://lastro.csaller.dev/api/publico/ancora`.
3. Confira que o livro está íntegro: `curl -s https://lastro.csaller.dev/api/publico/livro/verificar`. O resultado esperado é `"ok": true` e `quebraEm: null`.
4. Confira a rodada no drand: `https://drand.cloudflare.com/52db9ba70e0cc0f6eaf7803dd07447a1f5477735fd3f661792ba94600c84e971/public/<rodada>`. A `randomness` devolvida deve ser igual à `aleatoriedade` da linha.

## Limite atual

A consulta do hash de um `seq` antigo ainda não existe no Lastro. Hoje só dá para comparar a âncora mais recente (e as recentes que o endpoint lista) com o que foi publicado aqui. Conferir uma âncora antiga contra o livro depende de um endpoint de hash por `seq`, que é o próximo passo.

## Primeira publicação manual

- Âncora seq 85, de 2026-12-13T11:00:03Z, rodada 34785413, hash `9bce045276ad41e497b630679b009e43e249355a24d72c773259b50a4142f191`.
- Snapshot do Wayback de `/api/publico/ancora`, salvo em 2026-12-13T13:55:39Z: <https://web.archive.org/web/20261213135539/https://lastro.csaller.dev/api/publico/ancora>
- Snapshot do Wayback de `/api/publico/transparencia`, salvo em 2026-12-13T13:55:45Z: <https://web.archive.org/web/20261213135545/https://lastro.csaller.dev/api/publico/transparencia>

Nesta verificação o Wayback salvou os dois endpoints em 20 s e 8 s, e o JSON do snapshot trouxe o mesmo `seq`, `hash` e `rodada` do endpoint ao vivo. O limite de taxa do Wayback para uso anônimo não é documentado: por isso o workflow pede só dois snapshots a cada 6 horas e trata falha como aviso.
