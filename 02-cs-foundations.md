# 02 · CS Foundations: OS, Networks and DSA

**Goal:** understand what your applications depend on beneath Python.

## Operating systems
- A **process** has its own execution resources and typically its own virtual address space; threads within a process share its memory.
- Concurrency means multiple tasks make progress during overlapping periods. Parallelism means work actually executes simultaneously. A race occurs if concurrent operations depend incorrectly on timing. A lock serializes access to a shared critical section.
- Virtual memory maps addresses used by a process to physical memory (and, when appropriate, backing storage). Page faults can require expensive disk access.
- Files, directories, permissions and file descriptors provide interfaces to resources. Use context managers to close opened files.
- A deadlock can occur when tasks wait indefinitely for resources held by one another. Consistent lock ordering is one mitigation.
- Linux basics: paths, pwd, ls, cd, mkdir, grep, pipes, processes, permissions. On PowerShell use the corresponding commands and inspect their help.

## Networking
DNS resolves hostnames; IP routes packets; TCP provides reliable ordered byte streams; TLS protects transport; HTTP defines request/response semantics. UDP has no built-in delivery guarantee. An API client needs timeouts and retry limits, not infinite retries.

## Data structures and algorithms
| Structure | Useful for | Typical operation |
| --- | --- | --- |
| Array/list | Ordered sequences | Index O(1); search O(n) |
| Hash map/dictionary | Lookup by key | Average lookup O(1), not a worst-case guarantee |
| Set | Uniqueness and membership | Average membership O(1) |
| Stack | Last-in-first-out | Push/pop at end |
| Queue | First-in-first-out | deque append/popleft |
| Heap | Efficient highest/lowest priority | Push/pop O(log n) |
| Tree/graph | Relationships, dependencies | Traverse using DFS/BFS |

Big-O describes how resource usage grows with input size; measure real performance as well. Learn sorting, binary search on sorted data, prefix sums, recursion, graphs, and basic dynamic programming by solving small problems.

### Example — breadth-first traversal
```python
from collections import deque

def reachable(graph, start):
    seen = {start}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph.get(node, []):
            if neighbor not in seen:
                seen.add(neighbor)
                queue.append(neighbor)
    return seen

assert reachable({"A": ["B"], "B": ["C"], "C": ["A"]}, "A") == {"A", "B", "C"}
```
With adjacency lists this is O(V+E) over the visited subgraph. A pipeline DAG is a directed graph without cycles; its tasks can run when dependencies are satisfied.

## Challenges
- Use a queue to schedule mock tasks. Reject tasks after a retry limit.
- Count errors by endpoint in a log file without importing a big framework.
- Explain a race condition using two workers incrementing a shared counter.
- Trace what happens from entering a URL to receiving an HTTP response.

## Resources
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Python collections](https://docs.python.org/3/library/collections.html)
- [MDN HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
