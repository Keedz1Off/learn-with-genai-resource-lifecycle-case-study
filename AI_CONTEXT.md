# AI context: Learn with GenAI

Reviewed documentation snapshot: 2026-12-04. Read `GUIDE.md`, `MATRICES.md`, `README.md`, and the linked source/evidence before making a claim.

- Classification: Application lifecycle bug; local fix verified.
- Recorded observation: Completed chats retained SQLite connections and workers; the same nine regression tests passed after a local cleanup patch.
- Current CI mode: Saved evidence + regression checksum.
- Limits: Это дефект приложения на LangGraph, а не установленная уязвимость самой библиотеки. Истощение сервиса и upstream merge не подтверждены этим пакетом.
- Catalog source snapshot: `a72c412712cf15f3b46e2cee27d00f9c362f8d4a`; target revisions are recorded separately in the case.
- Main method and full portfolio state: https://github.com/Keedz1Off/MatrixBound/blob/main/AI_CONTEXT.md
- Graph: green = normal, pink = negative; color is not pass/fail. PLANNED = execution unconfirmed. GRAPH.md contains the picture and legend; source records remain in docs/graph-scenarios.json.

This file is not a live run result. Inspect current HEAD and Actions for a new execution claim. Preserve historical evidence and distinguish local fixes, known bugs, original findings and seeded faults. Refresh the readable matrix view with `python scripts/render_matrix_view.py`; check it using `--check`.
