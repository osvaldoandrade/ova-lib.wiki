# Bloom Filter

O bloom filter oferece teste de pertinência com falso positivo controlado e sem falso negativo.

`create_bloom_filter(expected_elements, false_positive_rate)` escolhe o tamanho do bitset e a quantidade de hashes derivadas a partir dos 2 parâmetros. A criação falha quando `expected_elements <= 0`, quando a taxa não está em `(0, 1)` ou quando a alocação não cabe.

`bloom_filter_add` trata a entrada como sequência opaca de bytes. `bloom_filter_might_contain` retorna `false` apenas quando o item certamente não está presente. Um `true` significa apenas possibilidade de presença.

`bloom_filter_clear` zera a estrutura e o contador de inserções. `bloom_filter_current_fpp` estima a taxa corrente de falso positivo com base no estado interno.
