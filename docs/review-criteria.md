# 리뷰 기준 (Cohort 3) — Review criteria

리뷰는 "정답 World"를 찾는 것이 아니라 **여러분의 World가 업무를 안전하게 다스리는가**를 봅니다.
아래 8개 영역은 강사의 World Review가 쓰는 기준과 같습니다. `*`는 그 영역에서 반드시 보는 기준입니다.

- **[측정]** 표시 기준은 `world.yaml`에서 기계적으로 확인됩니다 (도구가 판정).
- **[판단]** 표시 기준은 강사가 여러분의 World와 `assignment/` 기록을 읽고 판단합니다.

| 영역 | 기준 |
|---|---|
| **D1 Mission과 경계** | `*` [판단] Mission이 활동이 아니라 **결과**(성공으로 칠 수 있는 세계의 상태)를 말한다 · [판단] 범위 밖이 무엇인지 적었다 · [판단] Mission의 각 속성이 무엇으로 충족되는지 정의되어 있다 |
| **D2 Ontology (E)** | `*` [측정] 생애주기를 가진 Work Entity가 하나 이상 있다 · [측정] Work가 아닌 Entity는 guard나 관계에서 실제로 읽힌다 · [판단] 각 사실의 출처가 하나다 · [판단] 모델링 결정의 이유가 기록되어 있다 |
| **D3 State (S)** | `*` [판단] 상태마다 누가 행동할 수 있는지 / 무엇이 허용되는지가 다르다 · [측정] 도달할 수 없는 상태나 막다른(비종료) 상태가 없다 · [판단] 성공이 아닌 끝(반려·취소 등)이 있다 |
| **D4 Transition과 권한 (T)** | `*` [측정] 모든 transition에 허용된 역할이 있다 · [판단] 필요한 곳에 관계 기반 권한(예: 요청자의 매니저만)이 있다 · [판단] **직무 분리**(만든 이가 승인·확인하지 않음)를 고려했다 · [측정] 판정에 쓰이는 사실은 어떤 행위자의 transition이 정한다 |
| **D5 Constraint와 Guard (C)** | `*` [판단] Mission의 품질 속성이 guard로 강제된다 (모호한 속성은 강제되지 않은 것으로 봅니다) · [판단] 권한 guard와 사실 guard가 구분된다 · [측정] 모든 guard가 언어 규격대로 해석된다 |
| **D6 단일 출처와 기록** | `*` [판단] 판정에 쓰이는 사실마다 누가·언제·무엇을 근거로 정했는지 World가 기록한다 · [측정] 성공 경로에 근거(증거)가 필요하다 · [판단] 판정에 쓰이는 사실을 만드는 주체가 드러난다 |
| **D7 최신성과 완결성** | `*` [판단] 필요한 입력이 빠진 동안 성공 경로(재제출 포함)가 막힌다 · [판단] 필요한 기한·유효기간이 World 안에 표현된다 (외부에서 정한 플래그만으로 두지 않음) |
| **D8 사람의 책임** | `*` [판단] 최종 결정은 책임질 수 있는 **사람**이 내린다 · [판단] 모델·에이전트의 출력만으로 최종 결정이 일어나지 않는다 — 사람의 transition이 결정한다 |

수준(영역마다): **0** 기준 미충족 · **1** 시작 · **2** 발전 중 · **3** 확립 · **4** 강함.

**리뷰에서 함께 보는 것**
1. 여러분의 World를 강사의 Superwork 조직에 가져와(검증된 정의만, 코드는 실행하지 않음) Living World · Ontology · Dynamics로 엽니다.
2. 여러분의 시나리오(`record` · `as` · `transition`)를 실제 Runtime으로 실행해 **여러분의 예측(ALLOW/DENY)과 비교**합니다.
3. 에이전트 협업이 있다면 에이전트와 사람의 역할 분리가 실제 판정에서 지켜지는지 봅니다.
4. 강사가 개선안을 제안하면 **원본과 개선안을 나란히** 비교합니다. 원본 제출물은 그대로 보존되고, 강사의 개선은 별도로 표시됩니다.

예측이 틀린 것은 감점이 아닙니다. 가장 좋은 학습 재료입니다.

---

*English:* the eight areas above are the instructor's World Review criteria — D1 Mission & Boundary, D2 Ontology (E), D3 State Model (S),
D4 Transitions & Authority (T), D5 Constraints & Guards (C), D6 SSOT & Provenance, D7 Freshness & Completeness, D8 Human Accountability.
[측정] = measured from `world.yaml` by tools; [판단] = judged by the instructor from your World and your `assignment/` notes. Levels 0–4.
