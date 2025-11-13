1. Consider user use cases.(general and edge cases)
2. Write a failing test code.
3. Write code logic that makes the test successful.
4. Check if changes affect others.
5. Code review with Gemini in a Fork repository.
6. Code review with Contributors.

---

## 1. Things to consider during development.
- Minimize test code modification.
- Run fast test code
```sh
pytest pgmpy/tests/ --ignore=pgmpy/tests/test_estimators/test_expert.py
```
- Write the comment based on [numpydoc](https://numpydoc.readthedocs.io/en/latest/format.html#overview)

## 2. Things to consider before commit.
- Run test code
```sh
pytest -rP pgmpy/tests/test_base/test_DAG.py
```
- Check code style
```sh
black .
```

## 3. Things to do before a Pull Request
1. Code review with Gemini in a Fork repository.
