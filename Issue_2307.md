- main issue:
    - #2307

---

## 고려/논의 사항
- None

---

## 개발 프로세스
### 1. `add_node`, `add_nodes_from` 메서드 구현
- [x] `add_node`, `add_nodes_from` 메서드 테스트 기획 및 구현
- [x] `add_node`, `add_nodes_from` 메서드 로직 구현
- [x] 코드 리팩토링
- [x] 코드 정리
- [x] PR 생성하기

### 2. `add_edge`, ~~`add_edges_from`~~ 메서드 구현
- [x] `add_edge`, ~~`add_edges_from`~~ 메서드 테스트 기획 및 구현
    - `add_edges_from` 구현 X(의존성 문제 발생?)
- [x] `add_edge`, ~~`add_edges_from`~~ 메서드 로직 구현
    - `add_edges_from` 구현 X(의존성 문제 발생?)
- [x] 코드 리팩토링
- [ ] `add_directed_edges`, `add_undirected_edges` 메서드 테스트 기획 및 구현
- [ ] `add_directed_edges`, `add_undirected_edges` 메서드 로직 구현
- [ ] 코드 리팩토링
- [ ] 코드 정리
- [ ] PR 생성하기

---
### 모델 별 `edge` 메서드 비교
| graph | parameter | add a single edge method | add multiple edges method |
| --- | --- | --- | --- |
| DAG | edges | `add_edge` | `add_edges_from` |
| PDAG | | - | `add_directed_edges`, `add_undirected_edges`|
| ADMG | | - | `add_directed_edges`, `add_bidirected_edges`|

