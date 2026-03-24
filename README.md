# Understanding SASCA

SASCA(Soft Analytical Side-Channel Attacks)를 이해하기 위한 단계별 Jupyter 노트북 예제 모음.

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

## 노트북

| # | 파일 | 내용 |
|---|---|---|
| 1 | `notebooks/01_message_passing.ipynb` | 메시지 패싱 직관 (줄 세기, 경로 세기, 최단 경로) |
| 2 | `notebooks/02_factor_graph_bp.ipynb` | Factor Graph, Sum-Product, LDPC 디코딩 |
| 3 | `notebooks/03_sasca_aes.ipynb` | SASCA로 AES 공격 시뮬레이션 |
| 4 | `notebooks/04_sasca_hqc.ipynb` | SASCA로 HQC RS 코드 공격 시뮬레이션 |

## 참고 자료

- D. MacKay, *Information Theory, Inference and Learning Algorithms*, Cambridge University Press, 2003. (Ch.16, Ch.26)
- N. Veyrat-Charvillon et al., "Soft Analytical Side-Channel Attacks", ASIACRYPT 2014.
- G. Goy, J. Maillard et al., "Single trace HQC shared key recovery with SASCA", IACR TCHES, Vol.2024, No.2.
- S. Lin, J. Li, *Channel Codes: Classical and Modern*, Cambridge University Press. (Ch.11: LDPC codes and BP decoding)

## 요구 환경

- Python 3
- numpy, matplotlib, scipy
