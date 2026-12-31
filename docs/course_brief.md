# Course brief

The requirements and timeline the group worked to. Moved here from the README when the project was finished.

## Course requirements

The project is worth 30 percent of the course grade. Full guidelines are in the course materials on Canvas.

### Three pillars

1. **The asset.** A cleaned, integrated dataset in a database (SQLite or similar) with a documented schema, deposited to the course Box folder.
2. **Proof of value.** A datasheet, a "so what" analysis and a stakeholder decision brief.
3. **The human and AI workflow.** A repository with an assistant instruction file, at least one LLM enrichment step with hand validation, and a reflective log.

### Deliverables, due in the final week

1. Dataset and database with a documented schema
2. Reproducible repository: code, instruction file, tests and a readable git history. A grader must be able to rebuild the dataset from raw sources with a single command (`make all`).
3. Datasheet: motivation, composition, collection process, cleaning, recommended uses, limitations and maintenance
4. "So what" analysis: one question the dataset answers, with at least one result or figure
5. Decision brief of one to two pages for a realistic consumer
6. AI workflow log: how AI supported us, failed us and extended us, the hand validation results, API cost and a statement of accountability
7. Final presentation

### Working with AI

* Use AI, but do not submit what AI made. Every artifact must be understood and defensible.
* One required enrichment step, hand validated on a random sample.
* Keep a running log of how AI supported, failed and extended us at each stage.
* Work in git with a project instruction file, keep raw data immutable and out of git, pin dependencies and track API cost.

### Grading

| Component | Weight |
| --- | --- |
| The asset (sources, integration, wrangling, schema, database, reproducibility) | 35% |
| Proof of value (datasheet, "so what" analysis, decision brief) | 30% |
| Human and AI workflow (three questions, enrichment and validation, accountability) | 20% |
| Presentation | 15% |

## Timeline

| Week | Date | Checkpoint |
| --- | --- | --- |
| 7 | Oct 7 | First integration: at least two sources joined and the key reconciliation shown. Setup card due on Canvas Oct 6, 11:59 pm. |
| 9 | Oct 21 | Preliminary cleaned dataset (20 to 30 percent coverage) and a demo of the LLM enrichment step with its hand validated sample |
| 10 | Oct 28 | Schema finalized, database stood up, first queries running |
| 11 | Nov 4 | Datasheet draft, "so what" question chosen, first result sketched |
| 12 | Nov 11 | Decision brief draft, queries and visuals refined |
| 13 | Nov 18 | Polish, dry run presentation, AI workflow log assembled |
| 14 | Dec 2 | Final deliverables submitted and presentations delivered |

