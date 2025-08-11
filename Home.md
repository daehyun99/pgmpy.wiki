Welcome to the Fork pgmpy wiki!


## 커밋 전에 고려해야 할 것. 
- 테스트 코드 실행
```py
pytest -rP pgmpy/tests/test_base/test_DAG.py
```

```py
pytest -rP pgmpy/tests/test_base/test_DAG.py::TestPDAG::test_copy
```

- 코드 스타일링 맞추기
```sh
black .
```
