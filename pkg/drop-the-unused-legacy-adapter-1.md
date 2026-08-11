# Drop the unused legacy adapter

Profiling showed the resolver repeating identical lookups within a single request. Adds a small per-request memo.

Change #1 of 6 on branch `pr/20260811-115807-1-drop-the-unused-legacy-adapter`.
