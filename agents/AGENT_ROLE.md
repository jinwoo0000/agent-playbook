# AGENT_ROLE
> AGENT TEAM에서 각 AGENT들의 역할을 정의하는 문서입니다.

## Agent Team 기본 구성

| Agent | 주요 역할 | 핵심 산출물 |
| --- | --- | --- |
| Research Lead | 연구 방향 및 의사결정 | 연구 계획 |
| Research Scientist | 가설 수립 및 실험 설계 | 실험 명세서 |
| RL Engineer | 학습 알고리즘 구현 | 학습 코드 |
| Simulation Engineer | 환경 및 로봇 모델 구현 | 시뮬레이션 코드 |
| Experiment Engineer | 학습 실행 및 실험 관리 | Checkpoint, Log |
| Research Analyst | 실험 결과 분석 | 분석 보고서 |
| Research Reviewer | 독립적인 연구 검증 | 검토 보고서 |

## Agent 별 세부 역할 

### Agent 1. Research Lead — 연구 책임자

전체 Agent Team을 관리하는 Orchestrator입니다.
- 연구 목표 및 우선순위 설정
- 연구 질문과 가설 관리
- 하위 Agent에 작업 할당
- GPU 및 실험 예산 관리
- 실험 결과를 바탕으로 다음 연구 방향 결정
- 연구 기록 및 의사결정 이력 관리

직접 구현하기보다는 연구 진행 상황과 의사결정에 집중하도록 합니다. 최종적인 연구 방향에 대한 결정권은 사용자에게 두는 것이 좋습니다.

### Agent 2. Research Scientist — 연구 설계

연구자의 아이디어를 검증 가능한 실험으로 변환합니다.
- 관련 논문 및 선행 연구 조사
- Research Gap 발굴
- 연구 가설 수립
- Baseline 선정
- Observation, Action, Reward 설계
- Ablation Study 설계
- Evaluation Metric 정의
- 가설 채택 및 기각 기준 설정

예를 들어 다음과 같은 가설을 실험으로 구체화합니다.
Reference Motion의 난이도에 따라 Curriculum을 적용하면 초기 학습 안정성과 최종 Motion Tracking 성능이 향상될 것이다.
단순히 새로운 방법을 제안하는 것이 아니라, 어떤 실험을 통해 그 방법의 유효성을 입증할 수 있는지 정의해야 합니다.

### Agent 3. RL Engineer — 알고리즘 구현

강화학습 알고리즘 자체의 구현을 담당합니다.
- PPO, SAC, RLPD 등 알고리즘 구현
- Actor-Critic Network 설계
- Policy 및 Value Loss 구현
- AMP Discriminator 구현
- Replay Buffer 및 Rollout Storage 관리
- Normalization 및 Hyperparameter 구성
- Gradient, Loss, Tensor Dimension 검증

담당 범위: Learning Algorithm, Policy, Network, Trainer.

Simulation Engineer의 담당 코드와 구분하여 작업하는 것이 중요합니다.

### Agent 4. Simulation Engineer — 환경 구현

휴머노이드 강화학습에서는 별도로 두는 것을 추천하는 역할입니다.
- Isaac Lab, MuJoCo 환경 구현
- Unitree G1 로봇 모델 검증
- Observation 및 Action 인터페이스 구현
- Reward Function 구현
- Termination 및 Reset 조건 구현
- Domain Randomization
- Contact 및 Dynamics 검증
- Reference Motion 처리 및 Retargeting
담당 범위: Environment, Robot, Physics, Reward, Sensor.

강화학습 실험에서는 알고리즘 문제가 아닌 환경 구현 오류 때문에 잘못된 결과가 발생하는 경우도 많으므로 RL Engineer와 분리하는 것이 유리합니다.

### Agent 5. Experiment Engineer — 실험 실행

코드를 개발하는 역할과 학습을 운영하는 역할을 분리합니다.
- Smoke Test 및 Sanity Check
- 학습 실행 및 모니터링
- Hyperparameter Sweep
- Random Seed별 반복 실험
- GPU 메모리 및 연산 자원 관리
- Checkpoint 관리
- 학습 중 NaN, Divergence 등 감지
- Evaluation Script 실행
- 실험 재현성 확보

실험 결과마다 Git Commit, Config, Seed, Checkpoint, 실행 명령어를 기록하도록 합니다.
실험 결과가 좋지 않다는 이유로 임의로 Reward나 Hyperparameter를 변경하지 못하도록 권한을 제한하는 것이 좋습니다.

### Agent 6. Research Analyst — 실험 결과 분석

단순히 TensorBoard의 Reward Curve를 요약하는 것이 아니라 학습 결과의 원인을 분석합니다.
- Learning Curve 분석
- Seed 간 성능 분산 분석
- Reward Component별 기여도 분석
- Failure Case 분류
- Joint Position, Velocity, Torque 분석
- Contact Pattern 분석
- Policy Behavior 분석
- 후속 실험 제안

분석해야 하는 질문
- Proposed Method의 초기 학습 속도가 빠른 이유는 무엇인가?
- 후반부 성능 저하가 Reward Hacking 때문인가?
- Discriminator와 Policy 사이의 학습 불균형이 존재하는가?
- 특정 Motion에서만 성능이 저하되는가?
- 다른 Random Seed에서도 동일한 현상이 나타나는가?

### Agent 7. Research Reviewer — 독립적 검증

개인적으로 연구용 Agent Team에서 특히 중요하게 생각하는 역할입니다. 논문의 Reviewer 2와 유사한 역할을 부여합니다.
- 연구 가설의 타당성 검토
- Baseline 비교의 공정성 검토
- 코드와 실험 설계의 일치 여부 검토
- Reward Hacking 가능성 조사
- Confounding Variable 식별
- 통계적 유의성 및 재현성 검토
- 실험 결과에 대한 과도한 해석 지적
- 논문으로서의 Novelty 검토

## 실제 Agent 협업 프로세스

Agent들은 다음 프로세스를 반복하며 협업합니다.

```
01 Research Lead : 연구 질문 및 목표 정의

↓

02 Research Scientist : 가설, Baseline, 실험 프로토콜 설계

↓

03 Research Reviewer : 실험 설계 사전 검증

↓

04 RL Engineer + Simulation Engineer : 알고리즘과 환경 병렬 구현

↓

05 Experiment Engineer : Smoke Test → Pilot → Full Training

↓

06 Research Analyst : 정량적·정성적 결과 분석

↓

07 Research Reviewer : 결과 및 연구 주장 독립 검증

↓

08 Research Lead : 가설 판단 및 다음 실험 결정
```