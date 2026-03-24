# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

SASCA(Soft Analytical Side-Channel Attacks)를 이해하기 위한 연구 저장소.
논문 이해를 위한 단계별 Jupyter 노트북 예제를 만들어가는 프로젝트이다.

## 학습 경로

```
MacKay Ch.16 (Message Passing)
        ↓
MacKay Ch.26 (Factor Graph + Sum-Product Algorithm)
        ↓
ASIACRYPT'14 (SASCA 원논문: BP로 AES 공격)
        ↓
TCHES'24 (SASCA 응용: HQC의 RS 코드 공격)
```

## 참고 논문

- `resources/Mackay03_*.pdf` — Ch.16: Message Passing, Ch.26: Exact Marginalization in Graphs
- `resources/[ASIACRYPT14]_*.pdf` — Veyrat-Charvillon et al., "Soft Analytical Side-Channel Attacks"
- `resources/[TCHES24]_*.pdf` — Goy, Maillard et al., "Single trace HQC shared key recovery with SASCA"
- `resources/Shu Lin, Juane Li  LDPC_BP.pdf` — Ch.11: LDPC 코드 소개 및 BP 디코딩 (SPA/MSA in LLR domain)

## 노트북 설계안

### Notebook 1: `01_message_passing.ipynb` — 메시지 패싱 직관 (MacKay Ch.16)

Ch.16은 message passing의 핵심 직관을 "전역 계산을 지역 메시지 교환으로 분해"하는 관점에서 설명한다.

**셀 구성:**

1. **줄 세기 (Counting on a chain)**
   - 일렬로 선 병사들이 메시지 전달로 전체 인원수를 세는 예제
   - 체인 구조에서 forward message passing 구현
   - 트리 구조로 확장 (Rule-set B): 이웃 수 N, 수신 메시지 N-1개이면 전달

2. **그리드 경로 세기 (Path counting — Sum-Product)**
   - 삼각 그리드에서 A→B 경로 수 세기
   - Forward pass: 각 노드에 도달하는 경로 수 누적
   - Backward pass: 각 노드를 지나는 경로 수 계산
   - 시각화: 노드별 통과 확률 히트맵 (Figure 16.11 재현)
   - **핵심 통찰**: 이것이 곧 sum-product 알고리즘의 원형

3. **최단 경로 (Shortest path — Min-Sum / Viterbi)**
   - Ambridge→Bognor 경로 예제 (Figure 16.12)
   - Min-sum 알고리즘 구현: 각 노드의 최소 비용 계산
   - Backtracking으로 최적 경로 복원
   - **핵심 통찰**: sum-product에서 (sum, product)를 (min, sum)으로 바꾸면 최적화 문제

4. **정리: Sum-Product vs Min-Sum**
   - 두 알고리즘의 공통 구조 비교 표
   - "어떤 문제에 어떤 알고리즘?" → marginalization vs optimization

---

### Notebook 2: `02_factor_graph_bp.ipynb` — Factor Graph와 Belief Propagation (MacKay Ch.26)

Ch.26은 SASCA의 수학적 핵심인 factor graph 위의 sum-product 알고리즘을 다룬다.
ASIACRYPT'14 논문의 Section 2.2가 직접 참조하는 챕터.

**셀 구성:**

1. **Factor Graph 기초**
   - 함수의 인수분해: P*(x) = ∏ f_m(x_m)
   - Factor graph 정의: 변수 노드(원) + 팩터 노드(사각형) + 엣지
   - MacKay의 3변수 예제 (eq.26.4) 구현 및 시각화
   - 전수조사(brute force)로 marginal 계산 → 정답 기준 확보

2. **Sum-Product 알고리즘 구현**
   - Variable→Factor 메시지: q_{n→m}(x_n) = ∏_{m'∈M(n)\m} r_{m'→n}(x_n)
   - Factor→Variable 메시지: r_{m→n}(x_n) = Σ_{x_m\n} [f_m(x_m) ∏_{n'∈N(m)\n} q_{n'→m}(x_{n'})]
   - Tree 그래프에서의 정확한 수렴 확인 (brute force 결과와 비교)
   - On-the-fly normalization 적용

3. **Repetition Code 디코딩 예제**
   - BSC(Binary Symmetric Channel)에서 repetition code R_3
   - Prior (채널 likelihood) → factor graph 구성 → BP로 bitwise decoding
   - 결과: 각 비트의 사후 확률 계산
   - **연결**: 이것이 Ch.25의 forward-backward/BCJR 알고리즘의 일반화

4. **Loopy BP: 사이클이 있는 그래프**
   - 간단한 사이클 포함 factor graph 예제
   - Loopy BP 실행: 수렴 여부, 정확도 관찰
   - **핵심**: 정확하지 않지만 실용적으로 잘 동작 → SASCA에서 사이클 있는 그래프에 BP 적용하는 근거

5. **XOR Factor 예제 (SASCA 준비)**
   - A ⊕ B = C를 factor graph로 표현
   - XOR factor function 정의: f(a,b,c) = 1 if a⊕b=c, 0 otherwise
   - noisy prior를 넣고 BP로 marginal 복원
   - 여러 XOR를 체인으로 연결 → LDPC/SASCA의 기본 구조 소개

6. **LDPC 디코딩으로 보는 BP 실전** (Shu Lin Ch.11)
   - Tanner graph = parity-check matrix H의 factor graph 표현
     - Variable Node (VN, 코드 비트) + Check Node (CN, 패리티 체크) 구조
   - **LLR 도메인 Sum-Product Algorithm 구현**
     - 확률 도메인 BP (셀 2)와 LLR 도메인 BP 비교
     - 채널 LLR 초기화: BI-AWGN (L_j = 2y_j/σ²), BSC (log((1-p)/p))
     - VN update: L_{j→i} = L_j + Σ_{i'≠i} L_{i'→j} (eq 11.32)
     - CN update: tanh rule (eq 11.31) 또는 φ-function (eq 11.36)
     - 수렴 판정: v̂·H^T = 0 이면 종료
   - **Min-Sum Algorithm**: CN update를 min으로 근사 (eq 11.40)
     - SPA vs MSA 성능 비교 (Figure 11.9 스타일)
   - 간단한 (10,6) LDPC 코드 예제로 전 과정 실행
   - **핵심 연결**: LDPC의 CN update(XOR constraint의 BP)가 SASCA에서 XOR factor 처리와 동일

---

### Notebook 3: `03_sasca_aes.ipynb` — SASCA로 AES 공격하기 (ASIACRYPT'14)

원논문의 핵심 아이디어를 단순화된 예제로 재현한다.
"암호 알고리즘의 중간값들을 factor graph로 연결하고, 부채널 누설을 prior로 넣어 BP로 키를 복원"하는 전체 파이프라인.

**셀 구성:**

1. **Side-Channel Attack 기초**
   - Divide & Conquer (DPA/CPA) vs Analytical (ASCA/SASCA) 비교
   - Hard information vs Soft information: 왜 확률 분포가 중요한가
   - Hamming weight 누설 모델: x = α·HW(v) + N(0, σ²)

2. **AES 1라운드의 Factor Graph 구성**
   - AES 1라운드 연산 흐름: Plaintext ⊕ Key → SubBytes → ShiftRows → MixColumns
   - 각 연산을 factor로 정의:
     - XOR(A, B, C): 1 if A⊕B=C
     - SBOX(A, B): 1 if A=S(B)
     - XTIME(A, B): 1 if A=Xt(B)
   - 1바이트 경로의 factor graph 구성 및 시각화
   - Table 1 (논문) 스타일의 assembly → factor graph 대응

3. **누설 시뮬레이션과 Template**
   - 알려진 키로 AES 1라운드 실행, 중간값 생성
   - Hamming weight 모델로 누설 시뮬레이션 (σ 조절 가능)
   - 누설로부터 사후 확률 분포 Pr[X=v|L] 계산 (template)
   - 시각화: σ에 따른 분포의 변화 (σ 작으면 피크가 뾰족)

4. **BP로 키 바이트 복원**
   - Factor graph에 prior 주입 (plaintext: 확정, key: uniform, 중간값: template 결과)
   - Sum-product 알고리즘 실행
   - Key 바이트의 marginal 확률 추출 → argmax로 키 추정
   - σ에 따른 성공률 그래프 (단일 trace)

5. **다중 Trace 활용**
   - 여러 plaintext에 대한 trace를 하나의 factor graph에 결합
   - 키 노드 공유, 나머지 독립 → 그래프 복제 + 키 연결
   - Trace 수에 따른 성공률 변화

6. **DPA 대비 SASCA의 장단점 정리**
   - Data complexity vs Time complexity 비교
   - SASCA의 강점: 단일/소수 trace로 전체 키 복원 가능
   - SASCA의 한계: 정확한 구현 지식(white-box profiling) 필요

---

### Notebook 4: `04_sasca_hqc.ipynb` — SASCA로 HQC 공격하기 (TCHES'24)

논문의 핵심 공격을 시뮬레이션으로 재현한다. HQC/RS 코드 자체는 이미 알고 있다고 가정.

**셀 구성:**

1. **gf_mul의 부채널 누설 분석**
   - gf_mul(a, b)에서 operand a가 많이 조작됨 → 누설 큼
   - operand b와 output의 Hamming weight 누설
   - LRA(Linear Regression Analysis) 시뮬레이션
   - Template accuracy 재현: operand 0 ≈ 93.89%, HW of output ≈ 51.78%

2. **RS Decoder/Encoder Factor Graph 구성**
   - 신드롬 계산의 factor graph (Figure 4)
   - gf_mul sub-graph: log → add → exp 분해 (Figure 5)
   - RS Encoder factor graph (Figure 7)

3. **Hamming Weight 누설 시뮬레이션 및 BP 공격**
   - 누설 모델: x = α·HW(v) + N(β, σ²)
   - Factor graph에 prior 주입 → BP 실행 → codeword 바이트 복원
   - Combine & Conquer + Re-decoding 전략
   - σ에 따른 성공률 그래프 재현 (Figure 6, 8)

4. **대응책 분석**
   - Codeword masking: encoder 공격, noise 민감도 차이 (사이클)
   - Shuffling 대응책: Fine/Coarse/Window/Full
   - Window shuffling 역전: Hungarian algorithm
   - Full shuffling의 조합 복잡도 → 효과적 대응책

5. **Decapsulation 공격**
   - FO transform → decoder + encoder 누설 결합 (Figure 9)
   - 최종 성공률: 모든 HQC 보안 레벨에서 σ=2~3까지 공격 가능

## 개발 환경

- Python 3, Jupyter Notebook
- 주요 라이브러리: numpy, matplotlib, networkx (factor graph 시각화), scipy
- 모든 노트북은 `notebooks/` 디렉토리에 위치
