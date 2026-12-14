# Autoresearch: DeepMimic Reverse Phase Curriculum

## 1. 연구 목표

MimicKit의 DeepMimic + PPO를 기반으로 Reference State Initialization(RSI)의
phase sampling distribution을 개선하여 motion tracking policy의 학습 효율을 높인다.

연구 대상은 우선 Unitree G1의 비주기적 reference motion으로 한다.
목표 로봇과 모션은 실험 시작 전에 확정하고, 동일 연구 세션 안에서는 변경하지 않는다.

### 연구 가설

기존 DeepMimic은 reference motion의 초기 phase를 균등 샘플링한다.
학습 초기에 모션 후반부를 더 자주 샘플링하고, 학습이 진행될수록 균등 분포로
전환하면 후반 동작에 대한 policy와 value function을 먼저 학습할 수 있다.
이는 이전 phase의 policy 학습에 유용한 신호를 제공하여 동일한 motion tracking
성능에 도달하는 데 필요한 환경 interaction 및 시간을 줄일 수 있다는 가설이다.

이 접근은 dynamic programming의 backward recursion에서 착안한 reverse curriculum
이며, DP 알고리즘 자체를 구현하는 것은 아니다. 가설은 검증 대상이며 개선을 전제하지 않는다.

### 비교 대상 (Baseline)

기존 DeepMimic의 균등 RSI: motion phase를 [0, 1)에서 균등하게 샘플링한다.
기존 PPO, reward, simulator, robot, observation/action space는 고정한다.

## 2. 실험 시작 전 설정 (Setup)

저장소 루트에서 작업한다. 최초 한 번만 아래 설정을 수행한다.

1. Git 상태, 현재 commit, README, 실행 환경 및 GPU 상태를 확인한다.
   사용자의 기존 변경 사항이 있으면 덮어쓰거나 되돌리지 않는다.
2. 아래 관련 파일들의 실제 경로와 함수, CLI 옵션을 확인한다.
   - `mimickit/run.py`
   - `mimickit/envs/deepmimic_env.py`
   - `mimickit/anim/motion_lib.py`
   - `mimickit/learning/base_agent.py`
   - `mimickit/learning/ppo_agent.py`
   - `data/envs/deepmimic_g1_env.yaml`
   - `data/agents/deepmimic_g1_ppo_agent.yaml`
3. 독립 평가 기능이 이미 있는지 확인한다. 필요하면 초기 설정 단계에서만
   `evaluation/`에 고정 평가 코드 및 benchmark 설정을 준비하는 방안을 제시한다.
   기존 test 모드의 평균 return만으로 충분하다고 가정하지 않는다.
   기존 코드에 평가용 최소 연결 변경이 필요한 경우 정확한 수정 범위를 명시한다.
4. 다음 실험 설정을 사용자와 확정한다. 아래 TBD는 실제 값으로 채워야 한다.
   성능 목표는 기존 지식 또는 baseline pilot을 근거로 정할 수 있지만,
   후보 실험 결과를 확인하기 전에 확정한다.

| 항목 | 설정 |
|---|---|
| 연구 세션 ID | TBD |
| 원본 Git commit | TBD |
| Simulator 및 버전 | TBD (예: Isaac Gym 또는 Isaac Lab) |
| Robot / reference motion | TBD (우선 G1, 비주기적 모션) |
| Engine / env / agent config | 실제 경로 확인 후 확정 |
| GPU 및 num_envs | TBD |
| 실험당 학습 transition 예산 `MAX_SAMPLES` | TBD |
| 고정 평가 간격 `EVAL_INTERVAL` (transitions) | TBD |
| 목표 completion rate `C_MIN` | TBD |
| 목표 body position error `E_MAX` (m) | TBD |
| 최종 품질 허용 열화 범위 | TBD |
| Samples-to-threshold 최소 개선폭 | TBD |
| 목표 성능 연속 충족 평가 횟수 | TBD (제안: 2회) |
| Training seed / evaluation seed 목록 | TBD (서로 분리) |
| 평가 episode 수 및 phase grid | TBD |
| 최대 실험 횟수 / 전체 경과 시간 / 실험별 timeout | TBD |

5. Baseline 및 평가 경로가 재현 가능하고 정상 동작하는지 smoke test한다.
6. 평가 코드, benchmark, 고정 조건 및 실행 명령을 검토하고 확정한다.
   필요한 평가 구현은 사용자의 범위 확인 후 진행한다. 확정 후에는 평가를 변경하지 않는다.
7. 새로운 전용 Git branch 또는 별도 worktree를 사용하고, 초기 기준 commit을 기록한다.
   예: `autoresearch/reverse-phase-<run_id>`.
8. `results.tsv`가 없으면 생성한다. 기존 결과는 덮어쓰지 않는다.

설정이 완료되기 전에는 대규모 반복 학습을 시작하지 않는다.
필수 TBD가 해결되지 않았거나, G1의 적절한 비주기적 reference motion을 확보하지
못했거나, 평가 지표의 신뢰성을 확인하지 못했다면 그 문제를 먼저 보고한다.

## 3. 수정 가능한 코드 범위 (Mutable Scope)

가설을 검증하기 위한 변수는 오직 **학습 중 reference phase의 초기 상태 분포**이다.

| 파일 | 허용하는 수정 |
|---|---|
| `mimickit/envs/deepmimic_env.py` | `_sample_motion_times()` 및 이에 필요한 curriculum 초기화, 상태 변수, 보조 함수 |
| `mimickit/learning/base_agent.py` | 누적 training transition 수를 환경에 전달하는 최소 변경만 허용 |
| `data/envs/deepmimic_g1_env.yaml` | Phase curriculum 관련 설정값 추가 및 변경만 허용 |

실제 checkout에서 경로가 다르면 setup 단계에서 확인하여 허용 목록을 확정한다.
추가 파일이나 기능을 변경해야 한다면 실험을 시작하기 전에 범위를 확인받는다.

- `rand_reset=False`이면 기존 고정 초기화 동작을 유지한다.
- Test/evaluation mode에서는 학습 curriculum을 적용하지 않는다.
- Training progress는 누적 training transition 수를 기준으로 계산한다.
  평가 rollout은 training progress에 포함하지 않는다.
- Reference motion ID의 sampling weight는 고정하고, motion ID가 정해진 이후의
  시작 phase만 변경한다.
- 기존 학습 코드의 계산을 변경하지 않고 baseline 대비 최소 diff를 유지한다.
- Curriculum을 비활성화하면 기존 uniform RSI 동작과 호환되어야 한다.

## 4. 수정 금지 범위 (Immutable Scope)

명시적으로 허용된 부분을 제외한 기존 코드 및 설정은 읽기 전용이다.

다음 항목을 변경하여 평가 지표나 학습 효율을 인위적으로 개선해서는 안 된다.

- Reference motion, motion loading, retargeting 및 모션 가중치
- Robot asset, physics engine, timestep, actuator/PD gains 및 simulation 설정
- Motion tracking reward 및 reward weight/scale
- Observation/action space, reference target 및 phase 진행 방식
- Episode length, reset 규칙(phase sampling 제외), termination 및 success 판정
- PPO loss, GAE, optimizer, learning rate, network architecture 및 batch 설정
- 학습 예산, 평가 간격, seed, 평가 데이터, 평가 계산 및 성능 threshold
- `evaluation/` 내 확정된 평가 코드와 benchmark 설정
- 의존성 및 실행 환경
- `program.md` 자체

`results.tsv`, 각 실험의 로그, checkpoint 및 결과 보고서는 생성하거나 추가할 수 있다.
평가 함수가 `deepmimic_env.py` 같은 수정 허용 파일 내부에 있더라도 그 함수는
수정 금지이다. 각 후보 학습 전에 Git diff를 검토하여 허용 범위를 위반하지 않았는지 확인한다.

## 5. 초기 실험 후보

아래는 우선 수행할 비교 실험이다.

| ID | 초기 phase sampling | 검증 목적 |
|---|---|---|
| E0 | Uniform RSI (기존 구현) | Baseline |
| E1 | 고정된 후반부 편향 | 후반 집중 자체의 효과 |
| E2 | 후반부 편향 → Uniform | Reverse curriculum 가설 |
| E3 | 초반부 편향 → Uniform | 학습 방향의 효과를 검증하는 대조군 |

E0을 가장 먼저 실행한다. E1~E3은 같은 seed 및 학습 예산으로 비교한다.
E2가 E0보다 유의미하게 개선되는지 확인하되 E1, E3 대비 차이도 분석한다.

첫 E2 구현의 제안:
- 정규화 phase `phi = t / motion_length`, `phi ∈ [0, 1)`.
- `u ~ Uniform(0, 1)`, `phi = u^(1/alpha)`로 Beta(alpha, 1) 분포를 샘플링한다.
- `alpha_init = 5.0`, `curriculum_ratio = 0.4`를 초기 탐색값으로 사용한다.
- `progress = min(training_samples / MAX_SAMPLES, 1)`.
- `alpha = 1 + (alpha_init - 1) * max(0, 1 - progress / curriculum_ratio)`.
- Curriculum 종료 이후에는 alpha=1, 즉 균등 분포를 사용한다.
- E1은 동일한 초기 alpha를 유지한다.
- E3는 E2를 좌우 반전한 동일한 강도/스케줄의 초반부 편향을 사용한다.

이 값들은 초기 탐색 후보이며 효과를 보장하지 않는다.
비주기적 모션에서 phase 1 부근의 즉시 종료나 극단적으로 짧은 rollout을 관찰한다.
최소 잔여 모션 길이 정책을 도입해야 한다면 baseline과 모든 후보에 동일하게 적용하고
원래 RSI와 다른 통제 조건임을 명시한다. 주기적 모션의 endpoint는 별도 연구로 다룬다.

후속 실험에서는 alpha, curriculum 종료 시점, schedule 및 혼합분포를 탐색할 수 있다.
각 실험은 가능한 한 하나의 연구 변인만 변경한다.
이미 실패한 동일 조건을 이유 없이 반복하지 않는다.

## 6. 학습 및 고정 평가 (Evaluation)

### 학습

기존 MimicKit 실행 경로(`python mimickit/run.py --mode train ...`)를 재사용한다.
별도의 train.py wrapper를 만들 필요는 없다. 실제 CLI 옵션은 checkout에서 확인한다.

각 실험은 동일한 GPU, simulator, num_envs, training transition 예산을 사용하고,
매번 동일한 방식으로 초기화하여 독립 학습한다. 이전 실험의 checkpoint 또는 optimizer
상태를 이어 학습하지 않는다. Seed 목록은 비교 조건 사이에서 동일하게 사용한다.

### 평가 프로토콜

- 기존 `run.py --mode test`를 활용하거나, setup에서 확정한 독립 평가 기능을 사용한다.
- 기존 `compute_tracking_error()` 및 `record_diagnostics()`의 재사용 가능성을 확인한다.
  `log_tracking_error: True`만 설정한다고 모든 지표가 자동 출력된다고 가정하지 않는다.
- 각 평가 checkpoint에서 deterministic policy action을 사용하고,
  동일한 평가 seed, reference motion, phase grid 및 episode 수를 사용한다.
- Policy architecture 및 normalizer와 호환되는 checkpoint를 사용한다.
- Phase 0에서 시작해 전체 비주기적 motion을 끝까지 추종하는 평가를 primary로 수행한다.
- 고정 phase grid에서 시작하는 평가로 phase별 tracking 성능을 보조 분석한다.
- 평가에는 reverse/forward sampling curriculum을 적용하지 않으며 학습 업데이트를 하지 않는다.
- Motion 완료의 정의(정상 종료, 실패 종료, timeout 처리), 위치 오차의 프레임,
  단위(m), 집계 방식, 실패 episode 처리 방식을 평가 사양에 명시한다.
- 조기 실패로 짧은 궤적만 추종할 때 error가 과도하게 낮아지는 문제를 방지한다.
  실패와 완료 여부를 함께 집계하며, 완료된 episode만으로 성공률을 계산하지 않는다.
- 동일한 sample-count checkpoint에서 평가한다.
  평가 주기가 후보마다 변경되지 않도록 한다.
- 평가 시점의 누적 training samples, 학습 소요 시간, 평가 시간, end-to-end 경과 시간을 기록한다.

### Primary metric: Samples-to-threshold (낮을수록 좋음)

동일한 고정 평가에서 아래 조건을 처음 만족하는 학습 transition 수를 기록한다.

- Completion rate >= `C_MIN`
- Body position error <= `E_MAX`

일회성 변동으로 인한 조기 판정을 피하도록, 두 조건이 연속해서 만족되어야 하는
평가 횟수(예: 2회)를 setup에서 확정하고 모든 실험에 동일하게 적용한다.
목표 성능 미도달은 `NA`(not reached)와 별도 상태로 기록하며, 0으로 기록하지 않는다.
미도달 후보를 비교할 때에는 고정 예산 내 learning curve와 최종 성능을 참고한다.

### Secondary metrics

- Time-to-threshold (training-only 및 end-to-end)
- Completion rate의 learning curve AUC (동일 transition 예산)
- Training budget 종료 시 completion rate와 body position error
- Body rotation error 및 root tracking error
- Phase-wise tracking error / completion rate
- Phase별 reset histogram 및 실제 rollout phase visitation histogram
- Peak GPU memory 및 총 실험 소요 시간

### 채택 기준

- 동일한 평가 조건에서 baseline 또는 현재 채택 후보보다 samples-to-threshold가
  사전에 확정한 최소 개선폭 이상 감소하는 것을 우선한다.
- 최종 completion rate와 tracking quality가 고정된 허용 범위를 벗어나면 채택하지 않는다.
- 단일 seed 결과는 탐색용으로만 취급한다. 유망한 후보를 최소 3개,
  가능하면 5개 training seed에서 재검증하고 seed별 결과와 평균/분산을 기록한다.
- Threshold에 도달하지 못한 경우 AUC 및 최종 성능으로 후보 순위를 참고하되,
  primary metric 개선이 입증된 것으로 주장하지 않는다.
- 최종 분석에는 평가 조건 및 실패 사례를 함께 남긴다.

## 7. 결과 기록 (results.tsv)

저장소 루트의 `results.tsv`가 존재하지 않으면 다음 헤더로 생성한다.
아래 컬럼은 탭으로 구분한다.

```tsv
run_id	experiment_id	commit	hypothesis	change	seed	max_samples	samples_to_threshold	train_seconds_to_threshold	wall_seconds_to_threshold	auc_completion	final_completion_rate	final_body_pos_err_m	peak_vram_gb	status	log_dir	checkpoint	reason
```

- E0부터 모든 실험을 기록한다. 실패, timeout, 미도달 및 폐기한 실험도 빠짐없이 기록한다.
- 실제 측정값만 기록한다. 확인할 수 없는 값은 `NA`로 작성한다.
- 한 행은 하나의 실행 및 seed에 대응한다. 결과값을 추정하거나 임의로 보정하지 않는다.
- `status`: baseline / candidate / keep / discard / not_reached / crash / timeout.
- `reason`: 성능 변화, 채택/폐기 이유 또는 실패 원인을 간결히 기재한다.
- `hypothesis`와 `change`에는 탭과 줄바꿈을 넣지 않는다.
- 기존 행은 변경하거나 삭제하지 않고 append-only로 기록한다. 다중 seed 최종 비교와
  채택 결정은 별도 리뷰 기록으로 남긴다.
- `results.tsv` 및 실험 로그는 후보 코드의 Git rollback과 분리하여 보존한다.
  결과 파일을 코드 commit의 일부로 포함하지 않으며 로그를 덮어쓰지 않는다.

각 실험에 고유한 출력 경로를 사용한다.
예: `output/autoresearch/<run_id>/<experiment_id>/seed_<seed>/`
실행 명령, 사용한 설정 파일, 코드 commit, 학습 곡선, 평가 지표 및 checkpoint를 보존한다.

## 8. 자율 실험 루프 (Experiment Loop)

Setup이 확정되면 아래 순서로 반복한다.

1. 현재 채택된 기준 commit 및 기존 `results.tsv`를 확인한다.
2. 아직 검증하지 않은 가설 하나를 선택한다.
3. 허용 범위 내에서만 코드를 수정하고 변경 목적을 기록한다.
4. Git diff와 smoke test를 통해 범위 및 curriculum 분포를 검증한다.
   학습 시작/종료 시 분포, test mode 동작 및 비활성화 시 baseline 호환성을 확인한다.
5. 후보 commit을 생성하고 실제 commit ID를 기록한다.
6. 고정된 학습 명령으로 실행하고 정해진 checkpoint에서 평가한다.
7. 평가 결과를 파싱하여 `results.tsv`에 추가한다.
8. 채택 기준에 따라 후보를 유지하거나 폐기한다.
   폐기 시 실험 코드만 전용 branch에서 이전 채택 상태로 복원한다.
   사용자의 변경 사항과 실험 결과 파일을 삭제하지 않는다.
9. 결과를 분석해 다음 가설을 선택한다.

기본적인 구현 오류는 동일 후보 내에서 수정하고 재실행할 수 있다.
본질적으로 실패한 가설, OOM, timeout은 결과에 기록하고 새로운 후보로 이동한다.
실험 예산을 몰래 늘리거나 평가 지표를 바꿔 성공을 만들지 않는다.
허용 범위 위반, 재현성 문제, GPU/환경 이상 또는 전체 예산 소진 시 중단한다.
확정된 예산 내에서는 매 실험마다 사용자의 확인을 요청하지 않고 자율적으로 수행한다.

## 9. 최종 보고

연구 세션 종료 시 다음 내용을 보고한다.

- Baseline 및 각 후보의 sample efficiency와 wall-clock time 비교
- 채택된 변경사항과 Git commit
- Full-budget 품질 및 multi-seed 결과
- Phase별 학습 곡선 및 reset/visitation 분포 분석
- 가설을 지지하는 증거와 반례, 실패 사례
- 통계적 불확실성 및 비주기적/주기적 모션에 대한 적용 한계
- 추가 검증 또는 후속 연구 제안

연구의 성과는 가설 채택 여부뿐만 아니라 재현 가능한 실험과
가설을 지지하거나 반박하는 증거로 판단한다.

## 참고

- MimicKit: https://github.com/xbpeng/MimicKit
- DeepMimic: https://xbpeng.github.io/projects/DeepMimic/
- Autoresearch: https://github.com/karpathy/autoresearch
- Reverse Curriculum Generation for Reinforcement Learning: https://proceedings.mlr.press/v78/florensa17a.html
- Learning Montezuma's Revenge from a Single Demonstration: https://arxiv.org/abs/1812.03381
