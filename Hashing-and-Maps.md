# Hashing and Maps

O ponto de entrada do mapa é `create_map`, não um wrapper do wiki.

```c
map *create_map(map_type type, int capacity, int (*hash_func)(void *, int), comparator compare);
```

`HASH_MAP` cria a tabela sem sincronização. `HASH_TABLE` cria a variante com um mutex cobrindo `put`, `get` e `remove`.

A implementação usa encadeamento separado. Se a capacidade pedida for menor que 20, ela sobe para 20. Quando o fator de carga passa de `0.75`, a tabela dobra e rehash acontece.

O cabeçalho exporta 5 funções de hash: `bernstein_hash`, `fnv1a_hash`, `xor_hash`, `rotational_hash` e `additive_hash`. A escolha do hash e do comparador faz parte do contrato de igualdade do mapa.

O mesmo raciocínio aparece em `SET_HASH`, que reutiliza mapa por baixo. Se a dúvida for uso prático, retorne a [[Usage-Guide|Usage Guide]]. Se a dúvida for a superfície inteira de containers, volte a [[Containers|Containers]].
