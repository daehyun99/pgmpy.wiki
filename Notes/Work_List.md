
## 1. Fix edge view
- code:
```py
from pgmpy.base import _CoreGraph

G1 = _CoreGraph()

G1.add_edge("A", "B", "->")

print(G1["A"]["B"]) 
print(G1["B"]["A"]) 
```
- output:
```
{0: {'type': '->'}}
{0: {'type': '->'}}
```

- expected output:
```
{0: {'type': '->'}}
{0: {'type': '<-'}}
```
