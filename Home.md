## 브랜치 관리

| 브랜치명 | 설명 |
| --- | --- |
| `dev` | - |
| `feature/[issue_number]`, `fix/[issue_number]` | PR 오픈용 |
| `forked/dev` | `DH_exp/` |
| `forked/dev_[issue_number]`, `forked_work_[issue_number]` | Gemini 리뷰용 |

## 개발 중 고려해야 할 것.
- Test 코드 수정은 최소화하기.

- 빠른 테스트 코드 실행
```sh
pytest pgmpy/tests/ --ignore=pgmpy/tests/test_estimators/test_expert.py
```

## 커밋 전에 고려해야 할 것. 
- 테스트 코드 실행
```sh
pytest -rP pgmpy/tests/test_base/test_DAG.py
```

- 코드 스타일링 맞추기
```sh
black .
```
