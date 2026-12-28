# SoulPaw

성격 검사 결과와 거주 환경을 입력하면 어울리는 반려동물을 추천하는 웹 서비스입니다. 3인 팀 졸업작품으로 만들었습니다.

<img src="docs/images/02_bigfive_result.png" width="720" alt="Big Five 분석 결과로 견종을 추천한 화면">

## 주요 기능

- **Big Five 추천**: 성격 5요인 점수와 주거 형태, 마당 유무로 53개 견종 중에서 추천
- **MBTI 추천**: MBTI, 주거 환경, 선호·비선호 동물을 입력받아 20종의 동물 중에서 추천
- **반려동물 Q&A**: Gemini를 이용한 질문과 답변
- **추천 이력, 통계, 게시판**, 이메일·Google·카카오 로그인

## 구조

```mermaid
flowchart LR
    U[브라우저] --> W[Flask 웹 서버]
    W --> M[MBTI 추천 서버<br/>FastAPI]
    W --> B[Big Five 추천 서버<br/>FastAPI]
    W --> G[Gemini Q&A]
    W --> D[(Oracle DB)]
    M --> L1[Llama-3-8B<br/>+ MBTI LoRA]
    B --> S[견종 기질 점수 매칭]
    S --> L2[Llama-3-8B<br/>+ Big Five LoRA]
```

웹 서버와 추론 서버를 나눠, 모델을 불러오는 무거운 작업을 웹 화면과 분리했습니다.

## Big Five 추천 방식

품종 선택은 점수 계산이 맡고, LLM은 설명만 씁니다. LLM이 없는 품종을 지어내지 않게 하고, 추천 이유를 점수로 설명할 수 있게 하기 위해서입니다.

1. 견종마다 에너지, 친화력, 짖음 같은 기질 점수를 성격 5요인으로 변환
2. 사용자 점수와의 거리를 계산하고 주거 형태와 마당 유무를 반영
3. 상위 10개 견종 중 점수가 높을수록 잘 뽑히도록 1개를 선택
4. LLM이 추천 이유, 주의점, 양육 가이드를 작성

기질을 성격 5요인으로 바꾸는 식은 팀에서 정한 가정이며, 검증된 심리학 모델은 아닙니다.

## 모델 학습

| 항목 | MBTI | Big Five |
|---|---|---|
| 기본 모델 | Llama-3-8B (4bit) | Llama-3-8B (4bit) |
| 학습 방법 | LoRA, 5 epoch | LoRA, 3 epoch |
| 학습 데이터 | 동물 20종 품종 자료로 생성 | 3,000건 |

추론 서버는 RTX 4070 12GB 한 대에서 실행했습니다. 자세한 설정은 [학습 과정 문서](docs/07_training_pipeline.md)에 있습니다.

## 역할

| 이름 | 담당 |
|---|---|
| **김성섭** | Flask 웹 서버, FastAPI 추론 서버, Oracle DB 설계, 모델 학습, 화면 템플릿(공동) |
| 팀원 A | 화면 디자인(CSS), 화면 템플릿(공동), 자료 조사 |
| 팀원 B | 카카오·Google 로그인 연동, 자료 조사 |

## 한계와 개선 방향

- **MBTI 추천의 근거가 약합니다.** 학습 데이터를 만들 때 MBTI를 무작위로 넣어, 추천이 MBTI를 제대로 반영하지 못합니다. Big Five처럼 점수로 먼저 고르고 LLM은 설명만 쓰게 바꾸는 것이 개선 방향입니다.
- **같은 기본 모델을 두 번 불러옵니다.** 추론 서버마다 모델을 따로 올려 12GB 메모리가 거의 찹니다. 모델을 하나만 올리고 LoRA만 바꿔 끼우면 줄일 수 있습니다.

그 밖의 버그는 [알려진 문제](docs/99_known_issues.md)에 정리했습니다.

## 실행

> 모델 가중치와 학습 데이터는 용량 때문에 저장소에 없습니다. 코드만 받아서는 추천 기능이 동작하지 않습니다.

```bash
# 환경변수 준비
cp Gemini_test/Gemini_test/test/.env.example Gemini_test/Gemini_test/test/.env

# 터미널 3개에서 각각 실행
python ai_server.py                              # MBTI 추천, 8000
python bigfive_ai_server.py                      # Big Five 추천, 8001
python Gemini_test/Gemini_test/test/app.py       # 웹, 2121
```

Oracle DB와 NVIDIA GPU가 필요합니다. 모델 경로는 두 서버 파일 위쪽에서 환경에 맞게 바꿔야 합니다.

## 문서

[웹 서버](docs/01_flask_web.md) · [데이터베이스](docs/02_database.md) · [MBTI 서버](docs/03_mbti_ai_server.md) · [Big Five 서버](docs/04_bigfive_ai_server.md) · [모델](docs/05_model_and_data.md) · [데이터셋](docs/08_datasets.md) · [화면](docs/09_ui_screens.md)
