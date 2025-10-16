## 1. Abstract
- We define methods common to all graph models defined in `pgmpy`.
- It does not depend on any external libraries and is developed within `pgmpy` if needed.

---

## 2. Method's list
| method | arguments | description | Reference |
| --- | --- | --- | --- |
| `get_[]` | - | Common methods starting with `get` are defined. (ex- `get_ancestors`, `get_parents`, `get_neighbor`) | - |
| `from_[]` | - | Common methods starting with `from` are defined. (ex- `from_dagitty`, `from_lavaan`) | [`DAG.from_dagitty` in pgmpy](https://github.com/pgmpy/pgmpy/blob/7b52e562b4e1e79eb6a2769a939ca060bca0e9f0/pgmpy/base/DAG.py#L192) |
| `to_[]` | - | Common methods starting with `to` are defined. (ex- `to_dag`, `to_dagitty`) | [`DAG.to_dagitty` in pgmpy](https://github.com/pgmpy/pgmpy/blob/7b52e562b4e1e79eb6a2769a939ca060bca0e9f0/pgmpy/base/DAG.py#L1514) |
| `is_[]` | - | Common methods starting with `is` are defined. | - |
| `has_[]` | - | Common methods starting with `has` are defined. | - |
| `__eq__` | `other` | - | [`DAG.__eq__` in pgmpy](https://github.com/pgmpy/pgmpy/blob/7b52e562b4e1e79eb6a2769a939ca060bca0e9f0/pgmpy/base/DAG.py#L1606) |
