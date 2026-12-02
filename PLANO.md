# Plano: conquistar o selo Pair Extraordinaire (legítimo)

- **Data:** 1 de dezembro de 2026, 14:35 (horário de Brasília, UTC-3)
- **Conta:** [YVTOMAZ](https://github.com/YVTOMAZ) (id `34075345`)
- **Objetivo:** ganhar o selo Pair Extraordinaire do GitHub de forma legítima, com colaboração real.
- **Este arquivo:** plano e diagnóstico para Yago e para a esteira. **Não é tarefa de publicação.** Não postar comentários, não abrir issue, não inventar `Co-authored-by`, não alterar histórico já mesclado.

---

## 1. Contexto

Yago quer o selo Pair Extraordinaire. Já há quatro PRs mesclados no [wheelgap/wheelgap](https://github.com/wheelgap/wheelgap), alguns com trailer `Co-authored-by` do mantenedor @patrickballard, e o selo ainda não apareceu. As regras dele continuam valendo: sem spam, sem commits artificiais, sem PRs triviais em massa, **nunca inventar coautores**. A coautoria tem de refletir colaboração de verdade.

Nada deste plano deve ser executado no GitHub automaticamente. O que pede ticket de suporte ou o próximo PR é decisão do Yago.

---

## 2. Como o selo é concedido de fato

O GitHub **não publica** o critério completo do Pair Extraordinaire na documentação de achievements. A feature está em *public preview* e pode mudar. Ver [Earning Achievements](https://docs.github.com/en/account-and-profile/reference/profile-reference#earning-achievements).

### O que é oficial (primeira mão do GitHub)

O fragmento oficial do próprio selo (hovercard e `og:description` da página de achievements) diz:

> *coauthored commits on merged pull requests*

Fontes de primeira mão, conferidas nesta data:

- Hovercard de quem já tem o selo, por exemplo [a de @patrickballard](https://github.com/users/patrickballard/achievements/pair-extraordinaire/detail?hovercard=1): *“@patrickballard coauthored commits on merged pull requests.”*
- A mesma frase aparece no `og:description` de [github.com/patrickballard?tab=achievements&achievement=pair-extraordinaire](https://github.com/patrickballard?tab=achievements&achievement=pair-extraordinaire).

Formato e e-mail do trailer (oficial, documentação de commits, não do selo):

- [Creating a commit with multiple authors](https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors): o trailer é `Co-authored-by: Nome <email>`, depois de uma linha em branco no fim da mensagem.
- **Para o commit contar como contribuição da pessoa**, o e-mail do trailer precisa estar associado à conta dela no GitHub.com. Se a pessoa mantém o e-mail privado, use o no-reply `ID+login@users.noreply.github.com`. Ver também [Setting your commit email address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address) e o anúncio [Commit together with co-authors](https://github.blog/news-insights/product-news/commit-together-with-co-authors/).

O GitHub não afirma, na documentação, que o e-mail precisa estar “verificado” *além* de estar associado à conta. Na prática, um e-mail só entra na conta depois de verificado. O teste visível é: a página do commit mostra o avatar e o login dessa pessoa.

### Autor ou coautor?

Os dois caminhos contam, com evidência oficial de histórico do selo (não só guia da comunidade):

- **Ser autor** de um commit coautorado (você commita e coloca `Co-authored-by` de outra conta ligada ao GitHub). O histórico oficial do selo de @patrickballard lista PRs como “Coauthored with @claude” — ele é o autor desses commits.
- **Ser listado no `Co-authored-by`** de um commit de outra pessoa. O histórico oficial de @Schweinepriester cita “Coauthored with @sheik124” e “Coauthored with @hyunbinseo”.

Não é necessário ser *somente* o coautor do trailer. Ser o autor do commit, com um coautor reconhecido, já entra no critério oficial (*coauthored commits*).

### Repositório próprio, branch padrão, squash

- **Repositório próprio conta.** O primeiro desbloqueio oficial de @patrickballard foi em [patrickballard/perpbook#9](https://github.com/patrickballard/perpbook/pull/9) (repositório dele).
- O fragmento oficial fala em *merged pull requests*, sem exigir explicitamente o branch padrão. Na prática, os casos confirmados (e o gráfico de contribuições) são PRs mesclados no branch padrão (`main` / `master`).
- **Squash preserva o selo se o commit final no `main` mantiver o trailer** e o GitHub ligar os avatares. Há casos observados no histórico oficial do selo. Se a mensagem do squash for editada e os trailers sumirem, o crédito some. Isso aconteceu no #881 (ver diagnóstico).

### Níveis (só comunidade; o GitHub não publica os números)

Relatos amplos: base em 1 PR que qualifica; bronze (x2) em 10; prata (x3) em 24; ouro (x4) em 48. @patrickballard está em x4, o que é compatível com essa escala, mas os números não são oficiais.

### Atrasos conhecidos (oficial e comunidade)

- Em [23 de setembro de 2026](https://github.com/orgs/community/discussions/203416), um Community Manager do GitHub reconheceu atrasos de **vários dias** para alguns usuários ganharem ou verem achievements, e disse que isso não era o esperado; naquela atualização ainda não havia prazo de correção.
- Na comunidade: às vezes o selo aparece em minutos ou em até cerca de 24 h; em [outros relatos](https://github.com/orgs/community/discussions/203994) leva **um dia a uma semana**, e às vezes trava até um ticket no [GitHub Support](https://support.github.com).
- Em [discussão #213035](https://github.com/orgs/community/discussions/213035) (novembro de 2026), um comentário pede para esperar cerca de uma semana e, se não vier, registrar o caso na #203416 com data do merge, SHAs e o login do coautor.

### IA / @claude

Há relatos na comunidade de que *somente* bot/IA no trailer não contava. **Isso não é uma regra oficial, e há evidência oficial em contrário:** o histórico do selo de @patrickballard (ouro, primeiro desbloqueio em 31/10/2026 17:19, horário de Brasília) lista quatro PRs, todos “Coauthored with @claude”. O GitHub liga `Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>` à conta [@claude](https://github.com/claude) (id `81847`). Não se deve apagar a atribuição honesta de IA só para “forçar” o selo.

---

## 3. Diagnóstico (API pública e páginas do GitHub, 1/12/2026 ~14:30 horário de Brasília)

Página de selos: [github.com/YVTOMAZ?tab=achievements](https://github.com/YVTOMAZ?tab=achievements). O `alt` visível é só `Achievement: Pull Shark`, `Achievement: Quickdraw` e `Achievement: YOLO`. **Não há Pair Extraordinaire.** A URL direta [users/YVTOMAZ/achievements/pair-extraordinaire](https://github.com/users/YVTOMAZ/achievements/pair-extraordinaire) responde **404**. Os outros selos aparecem em público, então “Show Achievements on my profile” está ligado. @patrickballard tem Pair Extraordinaire **x4**.

Os quatro PRs foram abertos por YVTOMAZ, mesclados por @patrickballard no `main`, com **um único parent** (squash via interface do GitHub: author = YVTOMAZ, committer = `web-flow` / `noreply@github.com`).

Os e-mails abaixo já estão públicos nos metadados dos commits no GitHub.

### E-mails e associação à conta

| Quem | E-mail no commit | `author.login` na API |
| --- | --- | --- |
| Yago, commits da branch | `yagovieiratomaz@gmail.com` | `YVTOMAZ` |
| Yago, squash no `main` | `34075345+YVTOMAZ@users.noreply.github.com` | `YVTOMAZ` |
| Patrick | `paddybefc@gmail.com` | `patrickballard` |
| Patrick (às vezes) | `89168564+patrickballard@users.noreply.github.com` | `patrickballard` |

**Não é problema de e-mail.** Os dois endereços do Yago já ligam à conta YVTOMAZ. Os dois do Patrick já ligam à conta patrickballard. Não há o que “consertar” nas configurações de e-mail para estes PRs já mesclados.

### PR #441 — [commit 3ef0705](https://github.com/wheelgap/wheelgap/commit/3ef0705f87071a551bc91cc286373c0a54873cd1)

- Mesclado em 16/11/2026 às 10:44 (horário de Brasília).
- Author: Tomaz / no-reply do YVTOMAZ / login `YVTOMAZ`.
- Trailers do squash: `Co-authored-by: Patrick Ballard <paddybefc@gmail.com>` e `Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>`.
- Página do commit: avatares de **YVTOMAZ, patrickballard e claude** (“3 people authored”).
- Nos commits da *branch* (antes do squash): o commit do Yago **não** tem `Co-authored-by`; os commits seguintes são do Patrick, só com trailer da Claude. Yago **não** aparece como coautor de commit de outra pessoa.

### PR #478 — [commit 5ec8f4a](https://github.com/wheelgap/wheelgap/commit/5ec8f4a338daba7eb3d457bb1405007ea7803fd3)

- Mesclado em 18/11/2026 às 06:52 (horário de Brasília).
- Mesmo padrão: author YVTOMAZ (no-reply), trailers de Patrick (`paddybefc@gmail.com`) e Claude, três avatares no commit do `main`.
- O mantenedor terminou o PR (vários commits dele na branch). Yago de novo não está no `Co-authored-by` desses commits.

### PR #758 — [commit 1770d41](https://github.com/wheelgap/wheelgap/commit/1770d416157996673d14bd212abaed112e71c777)

- Mesclado em 27/11/2026 às 22:40 (horário de Brasília).
- Author YVTOMAZ (no-reply). Trailers: `Paddy <89168564+patrickballard@users.noreply.github.com>`, Claude, e `Patrick Ballard <paddybefc@gmail.com>`.
- Três avatares no commit do `main` (YVTOMAZ, patrickballard, claude).

### PR #881 — [commit 42815f8](https://github.com/wheelgap/wheelgap/commit/42815f8dca3ca1840429d2d5b3fb6057f86e15a0)

- Mesclado em 30/11/2026 às 19:15 (horário de Brasília).
- **Não qualifica.** A mensagem do squash foi reduzida a um resumo e **não tem nenhum `Co-authored-by`**. A página do commit mostra só YVTOMAZ. Lição: na hora de mesclar (ou ao revisar a mensagem de squash que o mantenedor edita), os trailers precisam permanecer no commit que entra no `main`.

### O que isso significa

Nos #441, #478 e #758, o GitHub **já reconhece** um commit coautorado, mesclado no `main`, com contas humanas ligadas (Yago como autor, Patrick como coautor, e também @claude). Pelo critério oficial publicado, isso já deveria bastar. O #441 foi mesclado há cerca de 15 dias — além do atraso “de alguns dias” que o próprio GitHub admitiu, e além da janela de cerca de uma semana citada na comunidade.

A leitura mais honesta, com o que está publicado:

1. **Causa mais alinhada às fontes:** o processamento do achievement atrasou ou travou (incidente em andamento na #203416; casos na #203994 e #213035). Não é configuração de e-mail.
2. **Hipótese residual, não documentada:** o GitHub poderia estar olhando os commits da *branch* do PR (onde o Yago não tem trailer) e não o squash, ou filtrando crédito automático de squash quando o contribuidor não colocou o `Co-authored-by` no próprio commit. Isso **não** está na documentação oficial. Mesmo nessa hipótese, o próximo passo legítimo é o mesmo: trailer no commit *do Yago*, quando a colaboração for real, e conferir o commit final no `main`.

Yago ainda não aparece como `Co-authored-by` em commit de outra pessoa. Isso não deveria ser obrigatório (ver seção 2), mas é um reforço legítimo se o mantenedor ou um colaborador real o creditar.

---

## 4. Recomendação principal

Não falta ajustar e-mail nem “inventar” um coautor. Os PRs #441, #478 e #758 **já parecem cumprir** o critério oficial, e o selo não veio depois de semanas — o caminho imediato é um ticket no GitHub Support com os links abaixo, pedindo para verificar o processamento. Em paralelo, na **próxima colaboração real**, colocar o `Co-authored-by` no commit do próprio Yago (sugestão de revisão de verdade, ou pareamento de verdade) e garantir que o squash no `main` preserve o trailer — diferente do #881.

---

## 5. Plano de ação

### Passo A — Conferir o perfil (2 minutos)

1. Logado em YVTOMAZ, abrir [Settings → Public profile](https://github.com/settings/profile) e confirmar que **Show Achievements on my profile** está marcado (já parece estar, porque Pull Shark, Quickdraw e YOLO aparecem para quem não está logado).
2. Recarregar [YVTOMAZ?tab=achievements](https://github.com/YVTOMAZ?tab=achievements). Se o Pair Extraordinaire aparecer, o plano encerra no critério de conclusão.

### Passo B — Ticket no GitHub Support (caminho imediato)

Como o #441 passou bem de uma semana com as condições visíveis já cumpridas, abrir um ticket em [support.github.com](https://support.github.com) (é o caminho que a comunidade relata quando o processamento trava; não há botão de “recalcular selo”).

Incluir, em inglês, de forma objetiva:

- Username: `YVTOMAZ`
- Achievement: Pair Extraordinaire, still missing as of 1 December 2026 (America/Sao_Paulo).
- “Show Achievements” is enabled (Pull Shark, Quickdraw and YOLO already show).
- These squash commits on `wheelgap/wheelgap` `main` show YVTOMAZ as author plus co-authors @patrickballard and @claude (two or three avatars on the commit page):
  - https://github.com/wheelgap/wheelgap/pull/441 — https://github.com/wheelgap/wheelgap/commit/3ef0705f87071a551bc91cc286373c0a54873cd1 (merged 16 Nov 2026)
  - https://github.com/wheelgap/wheelgap/pull/478 — https://github.com/wheelgap/wheelgap/commit/5ec8f4a338daba7eb3d457bb1405007ea7803fd3 (merged 18 Nov 2026)
  - https://github.com/wheelgap/wheelgap/pull/758 — https://github.com/wheelgap/wheelgap/commit/1770d416157996673d14bd212abaed112e71c777 (merged 28 Nov 2026 UTC)
- Ask them to check whether these qualify and whether achievement processing is stuck on the account.
- Optionally mention the known delays in https://github.com/orgs/community/discussions/203416

Não precisa (e não deve) pingar o mantenedor só por causa do selo.

### Passo C — Próxima contribuição real (reforço, se o ticket não resolver ou enquanto espera)

Só em trabalho de verdade (issue/PR útil, revisão aplicada, ou pareamento real). Nunca criar PR só para o selo.

1. Quando a colaboração for real — por exemplo, ao aplicar uma sugestão de revisão do mantenedor — no **commit do Yago** (não só no squash automático), incluir no fim da mensagem, depois de uma linha em branco:

```text
Co-authored-by: Patrick Ballard <89168564+patrickballard@users.noreply.github.com>
```

   Use o no-reply (`ID+login@users.noreply.github.com`) para não depender do Gmail pessoal e para respeitar a privacidade. Só faça isso se a alteração de fato incorporar trabalho ou orientação dessa pessoa. Se a IA também tiver sido usada, **mantenha** o trailer honesto dela; não apague atribuição verdadeira.

2. Preferir o no-reply do Yago nos commits novos (`git config user.email 34075345+YVTOMAZ@users.noreply.github.com`), embora o Gmail dele já esteja ligado à conta.

3. Abrir o PR com o fluxo habitual (branch, `gh pr create`, checks). Declarar uso de IA se o projeto pedir.

4. Depois do merge, abrir o **commit que ficou no `main`** (não só os da branch) e confirmar:
   - há `Co-authored-by` com e-mail reconhecido;
   - a página mostra pelo menos dois avatares de contas humanas (YVTOMAZ e a outra pessoa);
   - se o merge foi squash e a mensagem foi editada, os trailers não foram apagados (falha do #881).

5. Caminho ainda mais claro, se surgir com naturalidade: um colaborador real (o mantenedor, ou alguém no atalhar) autorar um commit que liste:

```text
Co-authored-by: Tomaz <34075345+YVTOMAZ@users.noreply.github.com>
```

   de novo só se o crédito for verdadeiro (o Yago de fato contribuiu naquele commit). Repositório próprio conta, desde que o PR seja mesclado e a colaboração seja real.

6. Esperar de 24 h até cerca de 7 dias e conferir a página de achievements. Se o selo aparecer, passar o mouse: o histórico oficial deve citar o PR e “Coauthored with @login”.

### Passo D — O que a esteira pode fazer (sem publicar)

Nas próximas specs de contribuição externa ou de manutenção com revisão real:

- Lembrar de creditar o revisor no commit do Yago **quando a mudança vier de uma sugestão real**.
- No checklist de merge (próprios repos) ou no comentário interno da spec: conferir a mensagem de squash antes de confirmar, para não repetir o #881.
- Depois de cada PR mesclado com coautoria real, a rotina confere a página de achievements (curl + `Achievement:`) e, se o Pair Extraordinaire aparecer, avisa o Yago.
- Não abrir ticket, não postar, não adicionar trailer sozinho sem colaboração real.

---

## 6. Critérios de conclusão

O plano está concluído quando **um** destes pontos for verdadeiro:

- A página [YVTOMAZ?tab=achievements](https://github.com/YVTOMAZ?tab=achievements) passa a exibir `Achievement: Pair Extraordinaire` (e a URL `/users/YVTOMAZ/achievements/pair-extraordinaire` deixa de ser 404). Idealmente o hovercard lista um PR com colaboração real.
- Ou o GitHub Support responder que aqueles PRs não qualificam, explicando o critério que faltou — aí este plano é atualizado com essa resposta, sem inventar atalho.

Não se considera sucesso: PR vazio, segundo conta, trailer de quem não participou, ou selo obtido por farm.

---

## 7. O que NÃO fazer

- Não inventar `Co-authored-by` de ninguém (nem do mantenedor, nem de amigo, nem de conta alt).
- Não criar segunda conta no GitHub para “parear consigo mesmo” — isso viola os [Termos de Serviço](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) (uma conta pessoal gratuita por pessoa) e arrisca a conta principal.
- Não abrir PRs triviais em massa, nem repositório de farm de selo, nem commits artificiais.
- Não reescrever o histórico dos PRs já mesclados no wheelgap.
- Não apagar o trailer da Claude/IA de commits em que a IA foi usada, só para tentar o selo.
- Não pedir ao @patrickballard que “coloque um coauthor” por causa do selo.
- Não postar este plano nem comentários automáticos no GitHub.
- Não expor tokens nem pedir tokens ao Yago.

---

## 8. Fontes

Oficiais:

- https://docs.github.com/en/account-and-profile/reference/profile-reference#earning-achievements
- https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors
- https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address
- https://github.blog/news-insights/product-news/commit-together-with-co-authors/
- Fragmento oficial do selo (hovercard): “coauthored commits on merged pull requests.”
- Histórico oficial do selo de @patrickballard (incluindo PRs próprios e “Coauthored with @claude”).

Comunidade e incidentes (úteis, não são especificação):

- https://github.com/orgs/community/discussions/203416 (atrasos admitidos pela equipe, 23/09/2026)
- https://github.com/orgs/community/discussions/203994
- https://github.com/orgs/community/discussions/213035
- Níveis 1 / 10 / 24 / 48: apenas relatos da comunidade.

Evidências coletadas nesta data (API `api.github.com` e páginas HTML públicas; `gh` na box não estava logado): PRs e commits do wheelgap #441, #478, #758 e #881; [página de achievements do YVTOMAZ](https://github.com/YVTOMAZ?tab=achievements).


## Revisao automatica

CORRIGIR

Verificacao de publicacao: Manifesto Git sem repositório da missão

repo-publicacao [local]: Manifesto Git sem repositório da missão | Evidencia: /home/ttechnology/Documentos/melhorar-github/cronjob/estado/github_selo-pair-extraordinaire-plano_2026-12-01_14-35-21_BRT.md.git.json | Acao: Criar e publicar o repositorio GitHub com o commit da missao; confirmar a branch publica
