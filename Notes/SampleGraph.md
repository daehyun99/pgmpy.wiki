- path: `pgmpy/base/SampleGraph.py`
- Sample graph class for developing the `_CoreGraph` class

## 1. SampleDAG
### 1-1. spec:
- Single edge possible between two nodes.
- Only directed edges can be added.

### 1-2. sample class code:
```py
from typing import Hashable, Iterable, Optional

from pgmpy.base import _CoreGraph


class SampleDAG(_CoreGraph):

    def __init__(
        self,
        ebunch: Optional[Iterable[tuple[Hashable, Hashable]]] = None,
        exposures: set[Hashable] = set(),
        outcomes: set[Hashable] = set(),
        latents: set[Hashable] = set(),
        roles=None,
    ):
        super().__init__(ebunch)
```

## 2. SampleADMG
### 2-1.spec:
- Multiple edges possible between two nodes.
- directed, bidirected edges can be added.

### 2-2. sample class code:
```py

```

## 3. SamplePDAG
### 3-1. spec:
- Single edge possible between two nodes.
- directed, undirected edges can be added.

### 3-2. sample class code:
```py

```
