## 1. Abstract
- It is the base class for all graph models in pgmpy.
- It inherits from `nx.MultiGraph`, `_GraphAlgorithmMixin`, and `_GraphRolesMixin`, and can use all methods defined in those classes.
- It converts edge and node-related methods (e.g., `add_node`, `add_edge`, ...) defined in `networkx` into a usable form in `pgmpy` (if changes are necessary).
- It manages and takes responsibility for the `networkx` library dependency.
- In this project, it will be developed so that `pgmpy`'s graph models can have common edge-related functionalities.

---

## 2. Method's list
| method | arguments | description | Reference |
| --- | --- | --- | --- |
| `__init__` | `ebunch: Iterable[str]`, <br>`latents: set[Hashable] = set()`, <br>`roles=None` | This should be applicable to all graph models in `pgmpy`. <br> We need to define the allowed edges for each model. | [`DAG.__init__` in pgmpy](https://github.com/pgmpy/pgmpy/blob/7b52e562b4e1e79eb6a2769a939ca060bca0e9f0/pgmpy/base/DAG.py#L151) <br> [#2330 in pgmpy (comment)](https://github.com/pgmpy/pgmpy/issues/2330#issuecomment-3279325571)|
| `add_edge` | `u: Hashable`, <br>`v: Hashable`, <br>`type: str`, <br>`key=None`, <br>`**kwargs` | The `add_edge` method in `pgmpy` should have a `type` argument. | [#2330 in pgmpy (comment)](https://github.com/pgmpy/pgmpy/issues/2330#issuecomment-3268981766) |
| `add_edges_from` | `ebunch: Iterable[tuple[Hashable, Hashable]]`, <br>`types: Iterable[tuple[str, str]]`, <br>`keys=None`, <br>`**kwargs` | Refer to the description for `add_edge` | Refer to the `add_edge`'s Ref. |
| `remove_edge` | `u: Hashable`, <br>`v: Hashable`, <br>`type: tuple`, <br>`key=None`, <br>`**kwargs` | `networkx.MultiGraph.remove_edge` deletes an edge based on the `key` argument. This should be modified to delete based on the `type` argument. | [`MultiGraph.remove_edge` in networkx](https://github.com/networkx/networkx/blob/36d7ba36a46e88dec16fca0a2640d479d2c4f833/networkx/classes/multigraph.py#L624) |
| `remove_edges_from` | `ebunch: Iterable[tuple[Hashable, Hashable]]`, <br>`types: Iterable[tuple[str, str]]`, <br>`keys=None`, <br>`**kwargs` | Refer to the description for `remove_edge` | Refer to the `remove_edge`'s Ref. |
| `copy` | do not have arguments | This should be applicable to all graph models in `pgmpy`. | [`MultiGraph.copy` in networkx](https://github.com/networkx/networkx/blob/36d7ba36a46e88dec16fca0a2640d479d2c4f833/networkx/classes/multigraph.py#L1023), <br>[`DAG.copy` in pgmpy](https://github.com/pgmpy/pgmpy/blob/7b52e562b4e1e79eb6a2769a939ca060bca0e9f0/pgmpy/base/DAG.py#L1596) |
| `__eq__` | `other` | - | [`DAG.__eq__` in pgmpy](https://github.com/pgmpy/pgmpy/blob/7b52e562b4e1e79eb6a2769a939ca060bca0e9f0/pgmpy/base/DAG.py#L1606) |
| `_validating_and_formatting_edges_value` | `ebunch: Iterable[Union[tuple[Hashable, Hashable, Hashable], tuple[Hashable, Hashable, Hashable, Hashable]]]` | Helper method for `add_edges_from()`, `remove_edges_from()` | --- |
| `_is_unknown_edge_type()` | --- | Checks if the edge type has unknown ("o"). | --- |
| `_is_multigraph()` | --- | Checks if there can be multiple edges between two nodes. | --- |
| `_add_directed_edge()` | --- | --- | --- |
| `_add_undirected_edge()` | --- | --- | --- |
| `_add_bidirected_edge()` | --- | --- | --- |
| ~~`_validating_edges_value`~~ | `ebunch: Iterable[Union[tuple[Hashable, Hashable, Hashable], tuple[Hashable, Hashable, Hashable, Hashable]]]` | ~~Helper method for `add_edge()`, `remove_edge()`~~<br>Unify with `_validating_and_formatting_edges_value()`. | --- |
| ~~`is_multigraph`~~ | do not have arguments | We decided not to develop this method in Pull Request #2402. <br> ~~This should be modified to be applicable to all graph models in `pgmpy`.<br>`@abstractmethod` decorator is required.~~ | [`MultiGraph.is_multigraph` in networkx](https://github.com/networkx/networkx/blob/36d7ba36a46e88dec16fca0a2640d479d2c4f833/networkx/classes/multigraph.py#L1015) |
| ~~`is_directed`~~ | do not have arguments | We decided not to develop this method in Pull Request #2402. <br> ~~This should be modified to be applicable to all graph models in `pgmpy`. <br>`@abstractmethod` decorator is required.~~| [`MultiGraph.is_directed` in networkx](https://github.com/networkx/networkx/blob/36d7ba36a46e88dec16fca0a2640d479d2c4f833/networkx/classes/multigraph.py#L1019) |

