# Meu Primeiro Repositorio

Repo do exercicio 1.1 da disciplina Transformacao Digital.

## Sobre
Estudante da TD-2026-03.

## Como conferir o histórico

O commit `ba21ca0` criou o README. O commit `ba59337` acrescentou a seção Sobre. Para ver o que mudou entre as duas versões, execute `git diff ba21ca0 ba59337 -- README.md`.

## Como publicar uma atualização

1. Edite o README e confira as mudanças com `git diff -- README.md`.
2. Selecione a versão que vai entrar no próximo commit com `git add README.md`. Confira a seleção com `git diff --cached`.
3. Registre a alteração localmente com `git commit -m "Documenta o histórico do exercício"`.
4. Envie os commits da branch ao GitHub com `git push origin main`.

Se o arquivo mudar depois do `git add`, a nova edição fica de fora do commit até ser selecionada novamente. O comando `git status` ajuda a distinguir o que já foi preparado do que ainda está apenas na pasta de trabalho.
