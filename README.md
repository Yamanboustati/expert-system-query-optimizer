# SQL Optimization Expert

**An expert system that recommends how to optimize a SQL query.** It interviews you like a DBA, checks your answers for contradictions, turns them into facts and runs an [Experta](https://github.com/nilp0inter/experta) rule engine to produce a prioritized optimization report.

Built with Python, Experta and Streamlit. The Streamlit app uses a dark "glassmorphism" chat interface: one question at a time, a progress sidebar and a full report at the end.

## How it works

```text
44-question interview → consistency validation → fact building → Experta inference → report
```

1. **Interview** — 44 questions (yes/no and multiple choice) covering query structure, table size, indexes, joins, subqueries, partitioning, statistics, workload and more. Questions are conditional: details about joins are only asked when the query actually has joins, and so on.
2. **Consistency validation** — 10 checks catch contradictory answers before inference, for example:
   - table marked *small* but joined tables marked *large*, or *small* with 3+ joins;
   - joins marked *No* but join details answered;
   - subqueries marked *No* with `EXISTS`/`IN`/`NOT IN` answered;
   - table not partitioned but "partition key used" answered;
   - `ORDER BY` marked *No* but "data already sorted" answered;
   - `UNION` marked *No* but `UNION ALL` answered;
   - write-heavy workload with no filter indexes (index/write trade-off warning).

   The user can go back and correct answers or continue anyway.
3. **Fact building** — answers become facts (`Fact(join=True)`, `Fact(table=t1, large=True)`, `Fact(write_heavy=True)`, …): query-structure facts, table-qualified facts, derived facts (join strategies, scan scenarios) and workload facts.
4. **Inference** — `QueryOptimizerRules` (Experta, Rete algorithm) contains 68 rules grouped into categories such as JOIN, INDEX, SUBQUERY, GROUP BY, DISTINCT, CTE, UNION, PARTITION, STATISTICS, WILDCARD, CURSOR, STORED PROCEDURES, WORKLOAD, EXPLAIN, PAGINATION and SCAN SELECTION. Each recommendation carries a category, a priority (**HIGH / MEDIUM / LOW**), reasoning and expected impact.
5. **Conflict resolution** — `engine/optimizer.py` removes duplicate recommendations, keeps only the best access-path recommendation per query, suppresses contradictory pairs (e.g. "review join order" when the join structure is already suitable) and guards recommendations that do not apply to write-heavy workloads.
6. **Report** — query profile, generated facts, optimization strengths, execution summary, recommendations, a priority action plan and the sources referenced.

## Quick start

Requires Python 3.10+.

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Streamlit opens the app at `http://localhost:8501/`.

### Using the app

1. Answer each question with **Yes** / **No** or choose an option and press **Confirm** — the sidebar tracks progress and answered questions.
2. If validation finds contradictions, fix them with **Correct Answers** or proceed with **Continue Anyway**.
3. Read the report: expand **Query Profile** and **Generated Facts**, then review **Optimization Strengths**, **Recommendations** and the **Priority Action Plan**.
4. **Start New Analysis** (or **Reset Session** in the sidebar) clears the session and begins again.

## Project structure

| Path | Purpose |
|---|---|
| `app.py` | Streamlit interface: questions, chat history, validation stage, report rendering |
| `validation.py` | Consistency checks on the interview answers |
| `fact_builder.py` | Converts answers into Experta facts |
| `optimizer_engine.py` | Entry point: runs the rule engine on the generated facts |
| `report_generator.py` | Builds the plain-text report (profile, facts, strengths, recommendations, action plan) |
| `engine/facts.py` | `RecommendationFact` |
| `engine/rules.py` | The 68-rule `QueryOptimizerRules` knowledge engine |
| `engine/optimizer.py` | `QueryOptimizer` wrapper plus priority sorting and conflict resolution |
| `docs/report.md` | Full project report (Arabic) covering the pipeline, facts and rule categories |
| `docs/diagrams.md` | Architecture and flow diagrams |
| `requirements.txt` | `streamlit`, `experta`, `frozendict`, `schema`, `sqlparse` |

## Docs

- [`docs/report.md`](docs/report.md) — full report in Arabic: problem statement, pipeline, fact types, inference engine, conflict prevention and reporting.
- [`docs/diagrams.md`](docs/diagrams.md) — diagrams of the system.
