# Documentation Review

Esta revisão cobre o estado da documentação em 2026-03-29. O problema inicial tinha 2 partes. A primeira era integridade de link. A segunda era deriva narrativa entre wiki, README, `docs/`, cabeçalhos e testes.

O caso mais visível era a Home antiga do wiki. Ela concentrava 15 links quebrados. Parte deles apontava para rotas locais inválidas. Parte deles apontava para arquivos fora do wiki, o que quebrava a experiência de navegação.

O segundo problema era o modelo mental errado. Algumas páginas do wiki tratavam toda a biblioteca como se fosse baseada apenas em tipos opacos e vtables. A árvore atual não confirma isso.

A correção deste passe muda 2 coisas. A primeira é o estilo de link: a navegação principal do wiki usa páginas do próprio wiki. A segunda é o escopo: o wiki volta a funcionar como documentação navegável, sem empurrar a leitura principal para arquivos Markdown fora dele.
