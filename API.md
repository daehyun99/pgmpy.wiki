- init Class's API
### `FunctionalBayesianNetwork`

| Method | Hyperparameters | Input | Return |
| - | - | - | - |
| `__init__(structure, cpds=None, auto_validate=True)` | - | - | - |
| `add_cpds(*cpds)` | None | `FunctionalCPD` objects | `None` |
| `remove_cpds(*cpds)` | None | `FunctionalCPD` objects | `None` |
| `get_cpd(variable)` | None | `variable: str` | `FunctionalCPD` |
| `get_cpds()` | None | None | `list[FunctionalCPD]` |
| `check_model()` | None | None | `bool` |
| `transform(data, mode="fit")`| `mode`:<br>`"fit"`, `"inference"`, `"simulate"` | `data: pandas.DataFrame` | `data: BaseData` |
| `fit(data, batch_size=256)` | `batch_size`:<br>batch size / shuffle / parallel options | `data: pandas.DataFrame` | `FunctionalBayesianNetwork` |
| `inference(query, evidence=None, method="auto")` | `method`: inference strategy selector | `query: Sequence[str]`,<br>`evidence: Mapping[str, Any]` | `dict[str, Any]`<br>containing distributions<br>or inference results |
| `simulate(n_samples=1, evidence=None, random_state=None)` | `n_samples`,<br>`random_state` | `evidence: Mapping[str, Any]` | `list[dict[str, Any]]` |

### `FunctionalCPD`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |
| `__init__(variable, tag="functional", fn=None, evidence, state_name= dict(), estimator="AUTO", adapter=None)` | `tag`: `"functional"`, `"skpro"`, `"sklearn"`, `"other"`<br>`estimator`: `"MLE"`, `"SVI"`, `"AUTO"`, `"CUSTOM"` | `variable`,<br>`tag`,<br>`fn`,<br>`state_name`,<br>`estimator`,<br>`adapter` | `FunctionalCPD` instance |
| `validate()` | None | None | `None` |
| `fit(data)` | None | `data: BaseData` | `FunctionalCPD` |
| `predict_proba(data)` | None | `data: BaseData` | Conditional distribution object |
| `sample(data, n_samples=1, random_state=None)` | `n_samples`,<br>`random_state` | `data: BaseData` | `data: BaseData` |
| `state_dict()` | None | None | `dict[str, Any]` |

### `MaximumLikelihoodEstimator`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |
| `get_parameters()` | - | - | - |
| `estimate_cpd(node, weighted, batch_size)` | - | - | - |

### `_BaseAdapter`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |
| `transform_in(data, mode)` | `data: BaseData`<br>`mode`:<br> `"fit"`,<br> `"inference"`,<br> `"simulate"` | `obj`: model output | `BaseData` |
| `transform_out(obj, mode)` | `mode`:<br>`"fit"`, `"inference"`, `"simulate"` | `obj`: model output | `BaseData` |

### `SkproAdapter`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |
| `transform_out(obj, cpd, mode)` | `mode` | `obj`: skpro prediction output | `BaseData` |

### `OtherAdapter`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |
| `transform_out(obj, cpd, mode)` | `mode` | `obj`: model prediction output | `BaseData` |

### `Scheduler/BatchController`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |

### `Scheduler/DataConverter`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |

### `Scheduler/Operator`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |

### `BaseData`
| Method | Hyperparameters | Input | Return |
| - | - | - | - |
