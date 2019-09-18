# Objetivo

O objetivo desta página do wiki é instruir sobre o que fazer quando fizer uma besteira no git.

## Se houver um branch remoto atualizado

Cenário: você está trabalhando no seu ramo e tenta fazer alguma operação como o `rebase` ou `merge` ou `pull` e ela falha. Seu ramo, que estava limpo e pronto, agora aparece sujo (o comando `git status` mostra um monte de coisas não commitadas que estavam, sim, commitadas, antes do `rebase/merge/pull` frustrado).

Felizmente, antes de qualquer operação delicada (`merge, rebase, pull`), você tem o costume de fazer, **ANTES**, um push para um ramo remoto. Sendo assim, para restaurar o seu ramo de trabalho (vamos chamá-lo aqui de ramo_de_trabalho) para o estado em que está o ramo remoto (no github):

```
git fetch origin
git reset --hard origin/ramo_de_trabalho
```