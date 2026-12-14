# 문서 구성 분석

## 섹션

| 섹션 | 정의하는 내용 |
| --- | --- |
| Setup | 초기 연구 환경 및 상태 설정 |
| Experimentation | 연구 목표, 탐색 범위, 제약 조건 |
| Output format | 실험 결과 인터페이스 |
| Logging results | 연구 이력 관리 규칙 |
| The experiment loop | 자율 연구 알고리즘 및 예외 처리 |

## 1. Setup — 연구 초기화

에이전트가 연구를 시작하기 전에 다음 절차를 수행한다.
1. 인간과 실험 식별자(run tag) 결정
2. 전용 Git 브랜치 생성
3. 연구 관련 파일을 읽고 전체 맥락 파악
4. 학습·평가 명령, 실행 환경 및 필수 자원(데이터, 시뮬레이터, 에셋 등) 확인
5. results.tsv 초기화
6. 인간의 확인을 받은 후 실험 시작

**중요** : 초기 설정 단계와 자율 연구 단계를 분리. 초기에는 인간이 연구 범위와 실행 환경을 확인하지만, 실험 루프가 시작된 이후에는 개별 실험마다 인간의 승인을 요구하지 않는다.

## 2. Experimentation — 연구 문제 정의

연구 목표에 따라 변경 범위와 고정 조건을 정한다. 아래는 학습 알고리즘을 비교하는 예시다.

| 변경 허용 | 변경 금지 |
| --- | --- |
| 모델 아키텍처 | 평가 함수 |
| Optimizer | 평가 환경 및 시나리오 |
| Learning rate | 학습·평가 시드 목록 |
| Batch size | 의존성 추가 |
| 학습 알고리즘 | 고정 학습 예산 |

실험 전에 주 지표의 개선 방향, 최소 개선폭, 시드별 결과 집계 방식과 허용 변동 폭을 정한다.

## 3. Output format — 표준화된 실험 결과 인터페이스

기존 학습·평가 결과에서 핵심 지표만 추출한다. 아래는 성공률을 주 지표로 삼은 예시다.

| Metric | Value |
| --- | --- |
| 성공률 (주 지표) | 85% |
| 환경 상호작용 수 (transitions) | 1,000,000 |
| 학습 시간 | 300.1 s |
| 전체 소요 시간 | 325.9 s |
| Peak VRAM | 44.0 GiB |

## 4. Logging results — 연구 메모리

`results.tsv`에 다음과 같은 필드를 저장한다.

| 필드 | 의미 |
| --- | --- |
| commit | 해당 실험 코드의 Git commit |
| seed | 학습 시드 |
| primary_metric | 프로젝트에서 정한 주 지표의 측정값 |
| memory_gb | 최대 GPU 메모리 사용량 |
| status | 채택, 폐기, 실행 실패 |
| description | 실험 아이디어 요약 |

폐기하거나 실패한 실험도 기록한다. 코드 롤백 후에도 이력을 보존하도록 `results.tsv`는 실험 코드와 함께 커밋하지 않는다.

## 5. The experiment loop — 자율 연구 알고리즘

기준 실험과 후보에 동일한 시드 목록과 예산을 적용하고, 여러 시드의 결과를 사전에 정한 기준으로 비교한다.

```python
best = run_baseline(seeds=seeds, budget=budget, timeout=timeout)

while not interrupted:
    hypothesis = generate_idea(history)

    candidate = modify(best.code, hypothesis)
    commit = git_commit(candidate)

    result = train_and_evaluate(candidate, seeds=seeds, budget=budget, timeout=timeout)

    if result.crashed:
        log(result, status="crash")
        rollback()

    elif meets_criteria(result, best, criteria):
        best = result
        log(result, status="keep")

    else:
        log(result, status="discard")
        rollback()
```
