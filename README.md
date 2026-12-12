# 한국어 문장 자동완성

같은 학습량에서 문자 단위와 BPE 중 어느 쪽이 짧은 한국어 메모를 더 잘 이어 쓸까?

## 데이터

민감정보를 뺀 자작 문장을 문서 단위로 분리한다. 학습 문서만으로 사전을 만든다.

## 설계

한국어 문장 → 자체 토크나이저 → 디코더 블록 → 어휘 점수 → 샘플링

## 평가

같은 검증 원문에서 총 음의 로그우도를 비트로 환산해 UTF-8 바이트 수로 나눈다. 생성 예시와 반복 오류도 남긴다.

## 개발 환경

Python 3.12 환경에서 아래 명령으로 시작한다.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

실험은 `notebooks/`, 모델 코드는 `src/`, 검증 코드는 `tests/`에 둔다. `data/`와 `checkpoints/`에는 로컬 데이터와 학습 가중치만 보관한다.
