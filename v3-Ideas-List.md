## Whoosh Profiling Data

```bash
  Indexing documents... ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1352/1352 0:01:41 0:00:00
/usr/local/lib/python3.12/site-packages/django/utils/connection.py:15: UserWarning: Limit for query logging exceeded, only the last 9000 queries will be returned.
  return getattr(self._connections[self._alias], item)

============================================================
  Profile: block
============================================================
  Wall time:    133.6874s
  Queries:      9000 (0.4350s)
  Memory delta: 11585.5 KiB
  Peak memory:  194369.8 KiB

  Top 5 allocations:
    /usr/local/lib/python3.12/site-packages/django/db/backends/sqlite3/operations.py:193: size=6721 KiB (+6721 KiB), count=8999 (+8999), average=765 B
    /usr/local/lib/python3.12/contextlib.py:105: size=815 KiB (+815 KiB), count=6956 (+6956), average=120 B
    /usr/local/lib/python3.12/site-packages/whoosh/codec/whoosh3.py:863: size=608 KiB (+608 KiB), count=6275 (+6275), average=99 B
    /usr/local/lib/python3.12/site-packages/django/db/backends/utils.py:146: size=562 KiB (+562 KiB), count=8999 (+8999), average=64 B
    <frozen importlib._bootstrap>:488: size=539 KiB (+539 KiB), count=4417 (+4417), average=125 B
============================================================
```