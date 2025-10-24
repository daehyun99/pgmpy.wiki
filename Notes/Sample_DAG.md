```py
from typing import Hashable, Iterable, Optional

from pgmpy.base import CoreGraph


class SAMPLE_DAG(CoreGraph):
    ALLOWED_EDGES = {">", "-"}
    IS_DIRECTED = True
    IS_MULTIGRAPH = False

    def __init__(
        self,
        ebunch: Optional[Iterable[tuple[Hashable, Hashable]]] = None,
        exposures: set[Hashable] = set(),
        outcomes: set[Hashable] = set(),
        latents: set[Hashable] = set(),
        roles=None,
    ):
        super().__init__(ebunch)

    def _graph_type_marker(self):
        return "bad"

```
