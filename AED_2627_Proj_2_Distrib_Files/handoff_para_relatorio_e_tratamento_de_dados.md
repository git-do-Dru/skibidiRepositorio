# Contexto do Projeto — AED 2026/2027 (2.º Trabalho)

Este ficheiro resume tudo o que já foi implementado, testado e validado no repositório para que possas tratar diretamente da **análise de dados, gráficos, tabelas e relatório PDF (máx. 6 páginas)** sem precisar de refazer código.

- **Grupo:** Alexandru Zavgorodnii (133287) e Marco Oliveira (133031)
- **Entrega (Moodle/eLearning):** 21 de dezembro de 2026, às 18h
- **Entregáveis:**
  1. Um ficheiro **ZIP** com todo o código fonte e ficheiros de resultados (`benchmark_results.csv`, etc.).
  2. Um ficheiro **PDF** com o relatório da análise de complexidade (**máx. 6 páginas**).

---

## 1. Estado Atual do Código (100% Concluído e Validado)

Os ficheiros `.h` **não foram alterados**. Todos os testes unitários passam com `-Wall -Wextra -O2 -g -std=c17` e **0 erros / 0 bytes em fuga no Valgrind**:

| Ficheiro | Estado | O que foi implementado |
| :--- | :--- | :--- |
| `IndicesSet_student.c` | Concluído & Validado (125 asserções, Valgrind limpo) | `IndicesSetInvert`, `IndicesSetIsSubset` (com atalho `p1->num_elems > p2->num_elems`) e `IndicesSetDifference`. |
| `Graph_student.c` | Concluído & Validado (8 módulos, Valgrind limpo) | `GraphSetVertexWeight`, `GraphSetVertexActive`, `GraphHasEdge`, `GraphGetEdgeWeight`, `GraphGetVertexOutDegree` (CSR) e `GraphGetVertexInDegree` (CSC). |
| `GraphDominatingSets_student.c` | Concluído & Validado (`test_GraphDominatingSets` + `test_Counters`, Valgrind limpo) | `GraphIsDominatingSetMode` (usa `stack_buf[256]` para evitar `malloc` repetidos; CSC em `DOMINANCE_OUT` e CSR em `DOMINANCE_IN`), `GraphComputeMinDominatingSetMode` (MDS) e `GraphComputeMinWeightDominatingSetMode` (MWDS), com procura exaustiva pura via `IndicesSetNextSubset` e os **6 contadores** de `Counters.h` integrados. |
| `benchmark_DominatingSets_student.c` | Concluído (pronto a executar) | Bateria completa de ensaios experimentais com exportação para `benchmark_results.csv` (inclui `g_best_updates` e `Seed`). |

### Detalhes importantes da implementação para a análise formal
- **Sem poda (*pruning*):** `GraphComputeMinDominatingSetMode` e `GraphComputeMinWeightDominatingSetMode` percorrem **todos os $2^V$ subconjuntos** (`g_subsets_generated == 2^V`).
- **Contadores em `GraphDominatingSets_student.c`:**
  - `g_subsets_generated`: incrementado em cada iteração do ciclo `do ... while (IndicesSetNextSubset(candidate))`.
  - `g_dominance_checks`: incrementado em `GraphIsDominatingSetMode` após validar `active` e `IndicesSetIsSubset(vertSet, active)`.
  - `g_vertex_checks`: incrementado por cada vértice ativo avaliado.
  - `g_neighbor_checks`: incrementado por cada consulta `IndicesSetContains` aos vizinhos.
  - `g_solutions_found`: incrementado sempre que um subconjunto é um conjunto dominante válido.
  - `g_best_updates`: incrementado sempre que a melhor solução ótima (menor cardinalidade ou menor peso) é atualizada.
- **Diferença entre MDS e MWDS:** o MWDS invoca adicionalmente `GraphComputeSetVertexWeight(g, candidate)` sempre que encontra uma solução válida.
- **Temporizador:** com `-std=c17` no `Makefile`, `get_time_ms()` usa `clock()` (tempo de CPU) caso `CLOCK_MONOTONIC` não esteja definido; confirmar o ambiente exato no relatório.
- **Nota sobre `GraphGenerator.c`:** usou-se apenas `GraphGenRandomER` (e não `GraphGenRandomEdges`, que não filtra pares duplicados).

---

## 2. Bateria de Testes em `benchmark_DominatingSets_student.c`

O programa gera **93 linhas de dados** em `benchmark_results.csv`:

1. **Demonstração (`ER_Demo_V10`):** ER não-orientado, $V = 10$, $p = 0.25$, `seed = 42`, MDS.
2. **Escalabilidade (`ER_Scale`):** ER não-orientado, $p = 0.25$, `seed = 42`, $V \in \{6, 8, 10, 12, 14, 16, 18, 20\}$, ambos **MDS** e **MWDS**.
3. **Impacto da Densidade (`ER_Density`):** ER não-orientado, $V = 14$ fixo, $p \in \{0.10, 0.25, 0.50, 0.75, 0.90\}$, **3 seeds** (`42, 43, 44`), ambos **MDS** e **MWDS**.
4. **Comparação de Topologias ($V = 12$ não-orientado):** `Star`, `Star_Heavy` (centro com peso `20.0` para contrastar MDS vs MWDS), `Cycle`, `Path`, `Complete`, `Grid_3x4` e `ER_V12` ($p = 0.25$, `seed = 42`), ambos **MDS** e **MWDS**.
5. **Dígrafos — Out-Dominance vs In-Dominance ($V = 12$ orientado):** `Dig_Star`, `Dig_Path`, `Dig_Cycle`, `Dig_Grid_3x4`, `Dig_Complete` e `Dig_ER_V12` ($p = 0.25$, 3 seeds: `42, 43, 44`), ambos **OUT** e **IN**, em **MDS** e **MWDS**.

---

## 3. Esquema de `benchmark_results.csv`

```text
Topology,V,E,IsDigraph,IsWeighted,DomMode,EdgeProb,Seed,TimeMS,SubsetsGenerated,DominanceChecks,VertexChecks,NeighborChecks,SolutionsFound,BestUpdates,OptSize,OptWeight
```

*(Nota: guardar uma cópia de `benchmark_results.csv` antes de correr `make clean`, pois o `Makefile` apaga esse ficheiro.)*

---

## 4. Requisitos do Relatório (PDF, máx. 6 páginas)

1. **Complexidade formal (temporal e espacial):**
   - `GraphComputeMinDominatingSetMode` e `GraphComputeMinWeightDominatingSetMode`.
   - Decompor o custo da geração de subconjuntos ($2^V$), da verificação de dominância ($V$ e arestas/vizinhos via CSR/CSC) e do cálculo de peso (`GraphComputeSetVertexWeight` no MWDS).
2. **Conceção experimental:**
   - Justificação de $V$, $p$, *seeds*, topologias e modos `OUT`/`IN`.
   - Especificações da máquina onde o benchmark correu (CPU, RAM, SO, versão do `gcc` e flags do `Makefile`: `-Wall -Wextra -O2 -g -std=c17`).
3. **Tabelas e gráficos a partir de `benchmark_results.csv`:**
   - Tempo de CPU (`TimeMS`) e `SubsetsGenerated` vs $V$ (escala linear e logarítmica).
   - Efeito da densidade $p$ em `SolutionsFound`, `NeighborChecks`, `VertexChecks` e `TimeMS` (média/desvio das 3 seeds).
   - Comparação de topologias ($V = 12$) e contraste `Star` vs `Star_Heavy` (MDS vs MWDS).
   - Comparação `DOMINANCE_OUT` vs `DOMINANCE_IN` em dígrafos ($V = 12$).
4. **Discussão crítica:**
   - Confirmar aderência entre complexidade teórica e dados experimentais.
   - Discutir limitações da procura exaustiva ($2^V$) e possíveis melhorias (ex.: poda, heurísticas).

---

## 5. Instruções para o Agente / Gemini do Colega

> Lê o ficheiro `HANDOFF_RELATORIO.md`, o código fonte em `GraphDominatingSets_student.c`, `Graph_student.c`, `IndicesSet_student.c`, `benchmark_DominatingSets_student.c` e os dados em `benchmark_results.csv` (mais o ficheiro `system_info.txt`, se disponível). Com base nisso:
> 1. Gera scripts (ex.: Python com `pandas`/`matplotlib`) para produzir tabelas limpas e gráficos de alta qualidade cobrindo os 4 ensaios (Escalabilidade, Densidade, Topologias e `OUT` vs `IN`).
> 2. Escreve a análise formal da complexidade temporal e espacial de `GraphComputeMinDominatingSetMode` e `GraphComputeMinWeightDominatingSetMode`.
> 3. Redige o relatório completo em português (máx. 6 páginas em PDF/LaTeX ou Markdown pronto a converter) seguindo os critérios de avaliação de AED (DETI/UA).