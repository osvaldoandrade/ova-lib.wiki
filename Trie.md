# Trie

O trie armazena palavras como sequências de bytes terminadas em zero e associa um `void *` a cada palavra terminal. A implementação usa alfabeto de 256 símbolos, então o custo acompanha o comprimento da string, não o tamanho do dicionário.

`trie_insert` cria nós ausentes e sobrescreve o valor quando a palavra já existe. `trie_search` retorna o valor do casamento exato. `trie_starts_with` responde se existe alguma palavra com o prefixo. `trie_count_words` e `trie_count_prefixes` expõem contagens.

`trie_get_words_with_prefix` retorna uma lista alocada de `char *` alocados dinamicamente. O chamador deve liberar cada string e depois liberar o container da lista.

`trie_delete` remove uma palavra e poda nós inúteis no caminho de volta.
