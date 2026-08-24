## 2026-08-24 - [Loop Fusion for File-Based JSON Stores]
**Learning:** Because the system leverages a file-based JSON store, analyzing large datasets involves loading flat JSON lists directly into memory. Using multiple Python list comprehensions and iterations causes an O(N*M) behavior, leading to severe CPU bottlenecks during metrics and aggregations.
**Action:** Always utilize loop fusion (consolidating multiple Python list comprehensions and iterations into a single O(N) pass) rather than multiple passes to prevent CPU bottlenecks when working with flat JSON lists.
