# Performance Notes

O wiki não publica mais números de microbenchmark sem lastro no repositório. A árvore atual não contém um harness dedicado de benchmark, então o texto fica no nível de custo estrutural.

Estruturas baseadas em array, como `ARRAY_LIST`, `BINARY_HEAP` e `deque`, ganham em localidade e leitura indexada. Estruturas encadeadas ou baseadas em nós, como `LINKED_LIST`, `FIBONACCI_HEAP`, `tree` e `trie`, pagam mais ponteiros e mais travessia.

O mapa cresce quando o fator de carga passa de `0.75`. Estruturas baseadas em array dobram capacidade. `matrix` concentra custo cúbico em determinante e inversa. Em grafo, lista de adjacência favorece esparsidade; matriz de adjacência favorece consulta direta.

Se números forem necessários, a forma correta é criar um programa pequeno de medição no repositório principal, compilar em `release` e publicar ambiente, tamanho do dado e número de iterações junto com o resultado.
