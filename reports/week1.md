# Week 1 Report: <Your Name> (<github-username>)

> Copy this file to `reports/week1.md` and fill it in. Short and honest beats long and polished.
> Tables and numbers are great; "I'm not sure why" is a perfectly good answer if you explain what you tried.

## Setup
- LLM provider and model: Groq , openai/gpt-oss-120b
- Embedding model: sentence-transformers/all-MiniLM-L6-v2
- Levels completed per task (e.g. T0: 1-2-3, T1: 1-2, ...): Levels 1 and 2 completed of all tasks.

## Task 0: First LLM call
- Best hallucination caught (question / LLM answer / correct answer / why it went wrong):

Question : Does binary search always require a sorted array, or can it work on other structures with a suitable ordering? Explain.
LLM Answer : Binary search needs **a sequence that is ordered according to a total (or at least monotonic) relation** and that lets you “jump” to the middle element quickly. A classic sorted array satisfies both conditions, but it isn’t the only structure that can be searched this way.

---

## 1. What binary search really relies on

| Requirement | Why it matters |
|-------------|----------------|
| **Monotonic order** (non‑decreasing or non‑increasing) | Guarantees that if the target is larger than the middle element, it can only be in the right half, and vice‑versa. |
| **Efficient random access** (O(1) or O(log n) to get the *k*‑th element) | Binary search repeatedly picks the middle index; if getting that element costs O(n) the whole algorithm collapses to O(n log n) or worse. |

If both are true, the classic “divide‑and‑conquer” argument works and the algorithm runs in Θ(log n) time.

---

## 2. Structures that satisfy the requirements

| Structure | Ordering | Random‑access cost | Remarks |
|-----------|----------|--------------------|---------|
| **Sorted array / vector / string** | Total order (e.g., numeric, lexical) | O(1) (direct indexing) | The textbook case. |
| **Sorted `std::deque` / `ArrayList`** | Total order | O(1) (contiguous blocks) | Same complexity as an array. |
| **Memory‑mapped file** | Total order (file contents are sorted) | O(1) (page‑faults are amortized) | Useful for huge data sets that don’t fit in RAM. |
| **Implicit “virtual” array** (e.g., `f(i) = i*i` for i = 0…∞) | Monotonic function of i | O(1) to compute `f(i)` | You can binary‑search the index `i` even though no real array exists. |

Correct Answer : 
Binary search takes \(O(\log n)\) time only when accessing the middle element takes \(O(1)\); otherwise, its complexity depends on the access mechanism. It can also be applied to numerical answer spaces using a monotonic predicate, without requiring a sorted collection. The essential requirement is a monotonic decision boundary, not necessarily a total ordering of the underlying elements.
Major Issues with the LLM's Answer : 
1. Overgeneralized time complexity: It claimed binary search always takes \(\Theta(\log n)\), ignoring the cost of accessing the middle element.

2. Incorrect memory-mapped file complexity: It claimed random access is \(O(1)\), overlooking the potentially expensive page faults and disk I/O.

3. Missing an important application: It failed to mention binary search on the answer using a monotonic predicate, a fundamental competitive-programming technique.

4. Conflated concepts: It treated total ordering and monotonicity as interchangeable, whereas binary search fundamentally requires a monotonic decision boundary.

- What changing the system prompt did: Changing the prompt reduced the length of the answer, and now the LLM explained it in a way similar to how a teacher would clear his student's doubt, rather than dumping a mountain worth of information.
- *(Level 3)* average latency, tokens per call, temperature experiment:

## Task 1: Corpus and chunking
| | fixed-size | heading-based |
|---|---|---|
| chunks | | |
| min / median / max size | | |

- A badly cut fixed-size chunk and why it would hurt search:
*Badly cut chunk*
{"id": "algebra/all-submasks.md#f0", "doc": "algebra/all-submasks.md", "title": "Submask Enumeration", "section": "", "text": "# Submask Enumeration\n\n## Enumerating all submasks of a given mask\n\nGiven a bitmask $m$, you want to efficiently iterate through all of its submasks, that is, masks $s$ in which only bits that were included in mask $m$ are set.\n\nConsider the implementation of this algorithm, based on tricks with bit operations:\n\n```cpp\nint s = m;\nwhile (s > 0) {\n ... you can use s ...\n s = (s-1) & m;\n}\n```\n\nor, using a more compact `for` statement:\n\n```cpp\nfor (int s=m; s; s=(s-1)&m)\n ... you can use s ...\n```\n\nIn both variants of the code, the submask equal to zero will not be processed. We can either process it outside the loop, or use a less elegant design, for example:\n\n```cpp\nfor (int s=m; ; s=(s-1)&m) {\n ... you can use s ...\n if (s==0)  break;\n}\n```\n\nLet us examine why the above code visits all submasks of $m$, without repetition, and in descending order.\n\nSuppose we have a current bitmask $s$, and we want to move on to the next bitmask. By subtracting from the mask $s$ one unit, we will remove ", "metadata": {"topic": "algebra", "chars": 1000}}

This chunk ends in the middle of an explanation and cuts off an important part of the algorithm. As a result, the retriever may return incomplete information, making it harder for the LLM to understand how the algorithm works and give a correct answer.

- One design decision you made, and why: different spellings of the same word were used in the chunks, thus sometimes headings that were noise acctually passed through the noise filter due to a different spelling. for eg - 'Practise' instead of 'practice', so I incuded some of these extra words as noise.

## Task 2: BM25
- Worked example result (your scores for "negative weights"):
- Queries where BM25 worked / failed, and why:
- *(Level 3)* speed before/after, library comparison, best k1/b:

## Task 3: Embeddings
| query | BM25 good? | embeddings good? |
|---|---|---|
| | | |


- When does each win, in your own words?
Dense retrieval wins at smaller \(k\) values because it finds more relevant documents in the top results. BM25 performs better at \(k=5\), but dense retrieval slightly wins again at \(k=10\). Overall, dense retrieval is better at finding relevant documents early, while BM25 catches up as more results are considered.
- *(Level 3)* cache, model comparison:

## Task 4: Benchmark and evaluation
**All questions:**


| retriever | recall@1 | recall@3 | recall@5 | recall@10 |
|---|---|---|---|---|
| bm25 | 0.34 | 0.46 | 0.68 | 0.77 |
| dense | 0.50 | 0.57 | 0.61 | 0.78 |



**My 10 questions:** (same table)

|---|---|---|---|---|
| bm25 | 0.30 | 0.45 | 0.70 | 0.75 |
| dense | 0.50 | 0.55 | 0.60 | 0.80 |

5 failures analyzed:

1. Dynamic island counting: Both BM25 and dense retrieval failed to find the Disjoint Set Union (DSU) article. The query described the problem without using terms like “DSU” or “union-find”, making retrieval difficult.

2. Negative edge shortest paths: Both retrievers found Bellman-Ford but returned duplicate or less relevant chunks. Dense retrieval especially wasted top results on repeated Bellman-Ford chunks.

3. Topological sorting: BM25 retrieved general graph and cycle-detection articles instead of the topological sort article. It struggled to connect the task-dependency description with the specific algorithm.

4. Pattern matching: BM25 found Rabin-Karp but missed other relevant algorithms like Z-function and prefix function. Dense retrieval found Z-function but missed some other relevant articles.

5. Counting distinct substrings: BM25 retrieved the suffix-automaton article but missed the suffix-array article. Dense retrieval returned related string algorithms but missed both expected approaches, showing that semantic similarity does not always identify the exact solution.

*(Level 3)* experiment tables (chunking, k1/b, models, hybrid), failure categories with counts, and your recommendation:

## Task 5: RAG with citations
- Summary line from `compare_baseline.py`: Token limit exceeding so not done as of yet.
- RAG clearly better (question + why):
- Plain LLM better or equal (question + why):
- RAG failed (question + why):
- *(Level 3)* refusal rate on unanswerable questions, citation faithfulness (x/10), prompt experiments:

## Reflection
- The most surprising thing this week: How large projects are bbuilt from small and basic python functions, and how complex the files in a project can get.
- What still feels fuzzy: Everything tbh..little challenging for me as this is my first project ever
- 3 questions for my mentor:
  1. How to manage time with multiple projects?
  2.If stuck in a todo, when is the right time to take help from AI?
  3.How to use AI to save time but at the same time not affect our learning?