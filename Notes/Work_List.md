
## 1. Fix edge view(1)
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

## 2. Fix edge view(2)
- code:
```py
from pgmpy.base import _CoreGraph

edges = [("A", "B", "->"), ("A", "B", "->"), ("B", "C", "->"), ("C", "D", "oo")]

graph2_1 = _CoreGraph(ebunch=edges)
graph2_2 = graph2_1.copy()

```
- output(`graph.edges`):
```py
graph2_1.edges
```
> MultiEdgeView([('A', 'B', 0), ('A', 'B', 1), ('B', 'C', 0), ('C', 'D', 0)])

- output(`graph.edges()`):
```py
graph2_1.edges()
```
> MultiEdgeDataView([('A', 'B'), ('A', 'B'), ('B', 'C'), ('C', 'D')])

- output(`graph.edges(data=True)`):
```py
graph2_1.edges(data=True)
```
> MultiEdgeDataView([('A', 'B', {'type': '->'}), ('A', 'B', {'type': '->'}), ('B', 'C', {'type': '->'}), ('C', 'D', {'type': 'oo'})])

## 3. Test Granularization
- Test Granularization

## 4. Add test code for `key` parameter of `add_edge()`
- Add test code for `key` parameter of `add_edge()`

## 5. Update comments.
- EdgeView
