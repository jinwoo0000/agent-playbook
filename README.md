# Agent Playbook

강화학습 프로젝트에 맞춰 에이전트가 스스로 연구팀을 구성하고 자동 연구(autoresearch) 하네스를 구축하는 방법을 탐구합니다.

목표는 에이전트가 PLAYBOOK 또는 COOKBOOK을 따라 대상 프로젝트를 분석하고, 필요한 서브에이전트의 역할과 협업 방식을 정의할 수 있도록 하는 것입니다. 하네스는 가설 수립부터 학습, 평가, 결과 기록까지 자동화하고 실험 결과를 다음 가설에 반영합니다.

## 1차 구현 계획 — AutoResearch Playbook

첫 번째 산출물은 `AUTORESEARCH_PLAYBOOK.md`입니다. 에이전트가 다음 여섯 단계에 따라 대상 강화학습 프로젝트에 맞는 AutoResearch 하네스를 구축할 수 있도록 절차를 정리합니다.

1. **Project Discovery** — 기존 코드 구조, 학습 진입점, 설정 파일과 적용 방식, 평가 절차와 지표를 파악합니다.
2. **Research Interface Identification** — 실험 간 비교를 위해 고정할 코드·설정과 에이전트가 가설을 검증하기 위해 수정할 부분을 구분합니다.
3. **Baseline Establishment** — 기존 학습과 평가를 반복 실행해 기준 성능과 변동 폭을 확인하고, 재현에 필요한 명령어·설정·시드를 기록합니다.
4. **Harness Construction** — 기존 도구를 활용하고, 학습 실행·평가·결과 기록을 자동화하는 데 부족한 인터페이스를 구현합니다.
5. **Program Generation** — 연구 목표, 수정 허용 범위, 실험 예산, 중단 조건, 변경 사항의 채택(Keep)·폐기(Discard) 기준을 담은 `program.md`를 생성합니다.
6. **Dry Run & Verification** — 소규모 실험으로 학습부터 평가와 결과 기록까지 검증합니다. Keep이면 변경 사항이 유지되고 Discard이면 이전 상태로 복원되는지 확인합니다.

## 2차 구현 계획 — 에이전트 연구팀 구성

1차 계획에서 구축한 하네스와 `program.md`를 바탕으로 다섯 역할의 에이전트가 협업하는 연구팀을 구성합니다.

| 역할 | 주요 책임 |
| --- | --- |
| Research Lead | 연구 방향과 우선순위를 정하고, 에이전트 간 작업 배분과 인계를 조율합니다. |
| Research Scientist | 관련 논문을 조사하고, 검증할 가설을 세워 비교 실험을 설계합니다. |
| Implementation Engineer | RL Engineer와 Simulation Engineer의 역할을 겸해 실험 설계에 필요한 강화학습 알고리즘과 시뮬레이션 환경의 변경 사항을 구현합니다. |
| Experiment & Analysis Engineer | 하네스로 학습과 평가를 실행하고, 결과를 수집해 기준 성능과 비교·분석합니다. |
| Research Reviewer | 코드 변경 사항과 실험 기록을 독립적으로 검토하고, 결과가 연구 결론을 뒷받침하는지 검증합니다. |

Research Lead는 분석 결과와 독립 검토 의견을 바탕으로 `program.md`의 Keep/Discard 기준을 적용하고 다음 연구 방향을 정합니다.
