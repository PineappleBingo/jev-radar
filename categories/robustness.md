# 🧪 견고성·감사 연구 (138)

[← README](../README.md)

| 리포 | ⭐ | 🍴 | 요약 | 태그 | 최근 푸시 |
|---|---:|---:|---|---|---|
| [chainreactors/fingers](https://github.com/chainreactors/fingers) | 277 | 41 | 보안 스캐너 등에서 대상 웹 기술 및 프레임워크를 식별하기 위해 여러 지문 라이브러리를 통합 분석하는 Go 엔진이다.<br>규칙 엔진이 매칭한 제품명과 버전 결과가 실제 웹 응답 증거에 의해 성립하는지(holds, refuted, insufficient) 판단한다.<br>Jev를 심사기(Judge)로 활용해 규칙 기반 결과의 오탐과 중복을 줄이고 버전을 보완하며, 실패 시 순수 규칙 결과로 폴백한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [iapp-technology/openthai-systemone](https://github.com/iapp-technology/openthai-systemone) | 72 | 23 | OpenThai-SystemOne: open Thai + English System One decision model (0.8B, 256-way slot head, Apache-2.0) | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [mithalouni/system-one-open](https://github.com/mithalouni/system-one-open) | 41 | 7 | Open replica of TypeSafe's Jev: typed calibrated decisions in one forward pass, on Gemma 4 E2B / Gemma 3 270M (Modal) | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [bytelabs-oss/clash-jev](https://github.com/bytelabs-oss/clash-jev) | 38 | 11 | A Clash Royale bot with no trained policy: Jev (TypeSafe System One) makes every decision from the live game state | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-14 |
| [Yifan-Lan/awesome-jev-robustness](https://github.com/Yifan-Lan/awesome-jev-robustness) | 8 | 5 | TypeSafe Jev 모델의 답변 일관성, 보정 오차, 프롬프트 주입 취약점 등 견고성을 독립적으로 검증한 연구와 감사 결과를 모아둔 큐레이션 리포지토리다.<br>README에 판단 지점 설명 없음<br>단순 작업 정확도 대신 옵션 순서나 이름, 부정문 표현 등에 따라 확률값과 선택 결과가 어떻게 흔들리는지 속성별 독립 테스트 결과를 목록과 요약표로 정리했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-06 |
| [ncchinh/quyet](https://github.com/ncchinh/quyet) | 37 | 6 | Quyet: calibrated decision models | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-15 |
| [MoLeMo-Lab/mojev](https://github.com/MoLeMo-Lab/mojev) | 30 | 2 | MoJev: typed, calibrated decisions in one forward pass. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-23 |
| [KantaHayashiAI/jev-does-not-play-dice](https://github.com/KantaHayashiAI/jev-does-not-play-dice) | 4 | 1 | Jev 모델의 확률 보정, 불확실성 표현, 예측 문서 보존력을 측정하고 분석하는 실험 코드 및 데이터 세트다.<br>주사위 눈 맞히기나 동전 던지기 등 무작위 사건의 결과 및 예측 문서 속 사건 발생 여부를 choice나 noul로 묻는다.<br>무작위 사건에서 실제 정확도는 무작위 수준(19%)임에도 Choice 출력이 82.9% 등 높은 확신도를 부여하는 보정 실패 현상을 분석했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-27 |
| [SamuelSacco/jev-exploration](https://github.com/SamuelSacco/jev-exploration) | 3 | 0 | TypeSafe Jev API의 확률 보정 상태와 성능 주장을 감사하고 실측 실험 코드를 기록한 분석 저장소<br>난이도별 800개 문항 데이터셋과 외부 벤치마크 데이터에 대해 Noul, Choice, Score 원시 타입으로 판단 질문을 수행<br>Jev의 확률값이 중간값으로 압축 왜곡되어 실제 보정(calibration)되지 않음을 ECE로 증명하고 플랫 스케일링을 통한 보정 한계를 검증함 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-31 |
| [david-engelmann/peira](https://github.com/david-engelmann/peira) | 2 | 0 | 프롬프트 인젝션 등 적대적 공격 상황에서 의사결정 모델의 판단이 뒤집히는지 벤치마킹하는 평가 프레임워크<br>정상 입력과 공격 입력을 각각 받아 승인·거부(choice)나 점수(score) 등 결정 출력을 반환하도록 요청<br>공격 사례마다 대조군인 정상 사례를 쌍으로 두고 결과가 달라졌는지 측정하며 95% 신뢰구간을 함께 제시함 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-24 |
| [akash-kamat/system-one-gemma](https://github.com/akash-kamat/system-one-gemma) | 9 | 2 | Open-source Jev-style System One decision model. Gemma 3 270M with a scoring head — fast, calibrated decisions in a single forward pass. No text generation. Inspired by TypeSafe.ai's Jev. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [codaaiteam/jev-ai](https://github.com/codaaiteam/jev-ai) | 9 | 2 | Jev AI quickstart &amp; FAQ — TypeSafe AI's System One model. Try it free: jevtypesafeai.com | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [uspraveen/Jevify](https://github.com/uspraveen/Jevify) | 7 | 1 | Turn Any Open-LLM into a System-one Jev model | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [aabolfazl/typesafe-local](https://github.com/aabolfazl/typesafe-local) | 8 | 0 | Inspired by TypeSafe Ai, Ask a local LLM typed questions, get calibrated probabilities instead of text. Structured output without generation or parsing. MLX / Apple Silicon. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [AbdelStark/bicameral](https://github.com/AbdelStark/bicameral) | 8 | 1 | Hybrid coding harness: System 2 writes, System 1 (Jev) runs reflexes. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-16 |
| [buchmark/claude-jev](https://github.com/buchmark/claude-jev) | 8 | 0 | Claude Code plugin that scores review findings, debug hypotheses and design options with TypeSafe's Jev — calibrated probabilities instead of one more opinion. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [eyenoticeall/HyperCaptcha](https://github.com/eyenoticeall/HyperCaptcha) | 1 | 0 | 연구자가 캡차 과제를 해결하기 위해 멀티모달 모델을 시험하고 평가하는 벤치마크 프레임워크다.<br>각 격자 타일에 대상 물체가 존재하는지 여부나 전체 화면 내 대상 유무를 판단하게 한다.<br>단일 판독 대신 전체 격자와 확대 크롭 점수를 결합하고 인접 타일 정보를 반영하는 파이프라인을 사용한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-26 |
| [Rushab1/gr-jev](https://github.com/Rushab1/gr-jev) | 3 | 0 | 여러 선택지가 정답인 환경에서 Jev 등 판단 모델의 비대칭적 확률 할당 문제를 검증하고 분석하는 논문 코드다.<br>질문에 필요한 근거 문단이나 담당 지원 팀처럼 여러 정답이 섞인 후보 목록에서 각 선택지가 올바른지 확률을 묻는다.<br>동일하거나 동등하게 필요한 선택지 사이에서도 확률 편차가 극심하게 발생해 임계값 기반 다중 라벨 선택이 취약함을 보인다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-26 |
| [SmartMobileHouse/fraud-decision-lab](https://github.com/SmartMobileHouse/fraud-decision-lab) | 2 | 0 | Vendor-neutral, reproducible benchmark of AI decision models vs XGBoost for payment-fraud ranking. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-27 |
| [YokyYao/JevMajhong](https://github.com/YokyYao/JevMajhong) | 2 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-26 |
| [PerryLink/llm-jev-laya-bench](https://github.com/PerryLink/llm-jev-laya-bench) | 5 | 0 | Measurement of three judgment layers on a common item set: cost, latency, failure boundaries, and an audit trail | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [L1vsun/JEV-Trading-BOT](https://github.com/L1vsun/JEV-Trading-BOT) | 4 | 1 | An order-flow trading bot whose decisions are made by Jev | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-26 |
| [Computational-social-science/LIMEN](https://github.com/Computational-social-science/LIMEN) | 2 | 0 | 입력 오타와 노이즈가 타입 기반 판단 모델의 의사결정에 미치는 영향을 측정하고 검증하는 사전 등록 연구 프로젝트다.<br>오타 노이즈가 섞인 텍스트에서 사용자의 의도 선택지(choice)와 요청의 명확성 및 사람 전달 여부(noul)를 판단하게 한다.<br>단순 정확도 대신 확신도 기반 오차율과 보장 범위를 평가 지표로 삼고 가중치를 동결한 채 엄격한 사전 등록 절차를 따른다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [RINNECODER/jev-behavior-study](https://github.com/RINNECODER/jev-behavior-study) | 2 | 0 | Jev 1.13.0 모델의 성능과 신뢰성을 파악하기 위해 프롬프트 제어 실험과 게임 실증 결과를 기록한 독립 연구 리포지토리다.<br>Snake 게임 이동 방향, 3D 주행 조향 선택, 그리고 문맥 및 선지 순서 변화에 따른 객관식 문항 정답 선택을 판단시킨다.<br>Snake 및 3D City 조작과 11,621건의 텍스트 실험을 통해 선지 배치 순서와 서술 방식 등 프롬프트 변화에 따른 취약점을 분석했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [mpuig/system-one](https://github.com/mpuig/system-one) | 4 | 0 | An open-source System One decision model — Kahneman's term for the fast, automatic judgment faculty. Calibrated choice/score/noul probabilities in one forward pass on small fine-tuned open models. Local on Apple Silicon (MLX), Jev-compatible API, audited experiment log. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-23 |
| [Acinonyx44/deepqcd](https://github.com/Acinonyx44/deepqcd) | 1 | 1 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-19 |
| [darup67/jev-client](https://github.com/darup67/jev-client) | 1 | 0 | Shared Typesafe judgement client used by zillow-agent and coin-launch-agent | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-10 |
| [Liyucheng1997/277_game-jinchanchan](https://github.com/Liyucheng1997/277_game-jinchanchan) | 1 | 0 | 金铲铲小战棋 - 纯网页自走棋小游戏，零依赖，双击即玩 \| A tiny TFT-like auto-battler in vanilla JS | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-11 |
| [DhanushNehru/jev-sec-audit](https://github.com/DhanushNehru/jev-sec-audit) | 3 | 1 | Lightning-fast AI supply chain security auditor using Jev (System 1 models). Catch typosquatting and malicious scripts in milliseconds. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-24 |
| [Justmalhar/awesome-jev-apps](https://github.com/Justmalhar/awesome-jev-apps) | 3 | 1 | Awesome Collection of apps built with Jev - a System One model | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [sarathi-aiml/jevsql](https://github.com/sarathi-aiml/jevsql) | 3 | 0 | Text-to-SQL where the model never writes SQL — typed, calibrated decisions (TypeSafe Jev) + code-assembled queries | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [Siim/jev-claim-vs-measured](https://github.com/Siim/jev-claim-vs-measured) | 3 | 1 | I tested the 'AI model for HFT' hype: TypeSafe Jev on 298,549 intraday trades. 48.4% hit rate, worse than a coin flip before fees. Every model response shipped, so anyone can verify without an API key. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [kapilcdave/vej](https://github.com/kapilcdave/vej) | 0 | 0 | 출력된 토큰 확률 분포를 거꾸로 추적해 이를 생성했을 법한 원본 입력 JSON을 역산해 복원하는 도구다.<br>매매 의도(intent)를 묻는 choice 질문과 전략 활성화 여부(enabled)를 묻는 noul 질문을 판단하게 한다.<br>사전 학습된 역신경망, 전수 열거, 문법 기반 탐색과 연속 최적화를 섞어 가장 단순하고 유효한 JSON을 찾아낸다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-29 |
| [sourav-dhar/system-one-from-scratch](https://github.com/sourav-dhar/system-one-from-scratch) | 0 | 0 | 고정된 LLM 특성과 대조 학습 헤드를 결합해 단일 패스로 선택지 확률을 계산하는 시스템 원 결정 모델 구현체다.<br>주어진 상태와 질문을 바탕으로 환불 정책 선택지 확률과 상담원 인계 여부 같은 판단을 choice와 noul로 묻는다.<br>오픈 모델 CLM-8B 구조를 재현하고 단일 온도 스케일링으로 캘리브레이션 오차를 크게 줄인 분석 결과를 포함한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-23 |
| [sqwishai/jev-tokenizer-analysis](https://github.com/sqwishai/jev-tokenizer-analysis) | 0 | 0 | TypeSafe Jev 모델의 텍스트와 이미지 과금용 토크나이저 동작 방식을 분석하고 그대로 재현한 리포지토리다.<br>README에 판단 지점 설명이 없다<br>Qwen 3.5와 o200k_base를 섞어 쓰는 과정에서 폴백 BPE 필터에 발생한 오프바이원 버그로 인해 비라틴 문자나 카멜표기법 코드에 토큰이 과다 청구되는 원인을 규명했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-27 |
| [Tucelos/JEV-IDS-Adversarial-2](https://github.com/Tucelos/JEV-IDS-Adversarial-2) | 0 | 0 | 침입 탐지 벤치마크 환경에서 공격자와 방어자 에이전트가 탐지 모델을 상대로 프롬프트와 페이로드를 경쟁적으로 수정하는 적대적 루프 실험 도구다.<br>네트워크 연결 기록이 공격 트래픽인지 정상 트래픽인지 확률이나 이진 판정을 내리도록 요구한다.<br>Agno 기반의 두 에이전트가 공격 기록의 service 필드 메모와 탐지 지침 텍스트만 번갈아 수정하며 탐지율 변화를 측정하도록 설계되었다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-24 |
| [wagnerquadros/trabalho-adversarial](https://github.com/wagnerquadros/trabalho-adversarial) | 0 | 0 | 침입 탐지 벤치마크 환경에서 언어 모델 기반 공격자와 방어자 에이전트가 탐지 모델을 두고 겨루는 적대적 실험 프레임워크다.<br>네트워크 연결 기록이 정상 트래픽인지 공격인지 여부를 탐지 모델이 noul(p_attack) 형식으로 판단한다.<br>공격자는 service 필드 조작으로 우회를 시도하고 방어자는 탐지 프롬프트를 수정하며 번갈아 적응 경쟁을 벌인다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-29 |
| [GautamTalksDev/jevbench](https://github.com/GautamTalksDev/jevbench) | 1 | 0 | 사람들 간에 의견이 갈리는 자연어 추론 문항에서 TypeSafe Jev의 신뢰도 보정 성능을 사전등록 방식으로 검증하는 벤치마크 리포다.<br>ChaosNLI 데이터셋의 자연어 추론 문항에 대해 Jev의 Choice와 Noul API로 관계를 판단하게 하고 각 선택지의 확률과 신뢰도를 측정한다.<br>실험 전 분석 계획을 등록해 편향을 방지하고 불일치 수준에 따라 문항을 분할하여 편향 보정 ECE 지표로 신뢰도 왜곡을 분석한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-23 |
| [isaacbitran/jev-bias-audit](https://github.com/isaacbitran/jev-bias-audit) | 1 | 0 | Jev 모델의 편향을 측정하기 위해 신원 문장만 다르게 구성한 프롬프트 쌍 13만여 개를 분석하는 오픈소스 감사 프로젝트다.<br>정당이나 인종 같은 신원 정보가 포함된 진술을 바탕으로 주어진 선호 질문에 동의하는지 여부를 noul로 판단하게 한다.<br>저장된 캐시 파일로 외부 API 호출 없이 오프라인에서 통계 분석과 차트를 그대로 재현할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-28 |
| [tapesymbolstate/jev-calibration-audit](https://github.com/tapesymbolstate/jev-calibration-audit) | 1 | 0 | 연구자가 TypeSafe AI의 Jev 모델이 반환하는 확률값의 신뢰도와 보정 오차를 API 호출로 독립 감사하는 벤치마크 도구다.<br>선택지 순서 변경, 기권 선지 유무, 한국어 번역 조건에서 모델의 확률 분포와 일관성을 검증하도록 묻는다.<br>가중치 접근 없이 공개 데이터셋과 HTTP 호출만으로 ECE, 상태 배제 기준선, 일일 드리프트 기록 체계를 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [willkelly/jev-evaluation](https://github.com/willkelly/jev-evaluation) | 1 | 1 | TypeSafe의 jev 결정 모델을 대상으로 9개 실험과 사전 등록된 28개 가설을 검증한 적대적 평가 프레임워크다.<br>지원 티켓 라우팅 대상 분류, 3-SAT 논리식 만족 여부 확률(noul), 프로그램 도달 가능성 판별 등을 묻는다.<br>사전 등록 계획에 따라 12만 회 이상 호출하며 프롬프트 인젝션 취약점, 다중 질문 배치 효율, 보정 오차 등을 실측했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [Barneyjm/circuit](https://github.com/Barneyjm/circuit) | 2 | 1 | Open-weights System One models (text, images, audio) and the harness that trains and measures them: LoRA plus a pointer readout head, code-labeled data, calibration on the scoreboard. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [nanami-0713/jev-resume-screening](https://github.com/nanami-0713/jev-resume-screening) | 2 | 0 | TypeSafe Jev (System One) 简历-JD 匹配度初筛：判据模板 + 正/负/陷阱三类样本测试档案，判据 v1→v3 迭代全程可复现 / Resume-JD screening with TypeSafe Jev: atomic questions, calibrated criteria v1→v3, full reproducible test archive | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [neo4j-field/jev-graphrag](https://github.com/neo4j-field/jev-graphrag) | 2 | 0 | Small demos + use-case backlog: TypeSafe AI's Jev as a calibrated decision layer for GraphRAG pipelines on Neo4j. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [Jev-Engineering/paper-package](https://github.com/Jev-Engineering/paper-package) | 1 | 0 | Jev의 의사결정 성능과 재현성을 검증한 연구 논문 초안, 실험 데이터, 검증 코드를 묶어둔 연구 패키지다.<br>두 레코드가 같은 대상을 가리키는지 묻는 개체 매칭과 학술 주장과 출처 간 관계가 타당한지 판별하는 관계 검증을 묻는다.<br>초기 실험과 달리 재실행에서 유의미한 성능 향상이 나타나지 않았다는 부정적 결과와 지식 그래프 합성의 한계를 가감 없이 보고한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-20 |
| [aishwary-dongre/jev-xray](https://github.com/aishwary-dongre/jev-xray) | 0 | 0 | Decision forensics for System One models. Jev returns a calibrated probability and cannot explain it — jev-xray measures which part of the input caused it, by ablation. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-28 |
| [bomliu/decision-drift](https://github.com/bomliu/decision-drift) | 0 | 0 | Open, daily tracker of decision models (Jev, Clef, Decider, Luna…): drift, noise, robustness and calibration | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [elcronos/breaking-ai](https://github.com/elcronos/breaking-ai) | 0 | 0 | Breaking AI: a 25-minute animated talk on adversarial attacks, prompt injection, decision models and security evals | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-28 |
| [gbesse/jev-carbone-factor-fit](https://github.com/gbesse/jev-carbone-factor-fit) | 0 | 0 | Classe les facteurs d’émission ADEME candidats pour un libellé d’activité ou de dépense. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-12 |
| [gigi-fernandez/edds](https://github.com/gigi-fernandez/edds) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-31 |
| [hcl-fcms/soka-k1-interview-prep](https://github.com/hcl-fcms/soka-k1-interview-prep) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-14 |
| [iAmAdheil/slicj-seven-sins-revisited](https://github.com/iAmAdheil/slicj-seven-sins-revisited) | 0 | 0 | Seven Sins Revisited: reproducing SLIC, porting it to Ansible and Chef, and triaging its false positives with context-aware decision models | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-17 |
| [jazzautomations/cachorro-solana](https://github.com/jazzautomations/cachorro-solana) | 0 | 1 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-28 |
| [Marcus-Mok-GH/decision-duel](https://github.com/Marcus-Mok-GH/decision-duel) | 0 | 1 | Decision Duel — two Pollinations decision models fight a simultaneous-move mech duel, powered by their own Pollen | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-08 |
| [Nish344/payrecover-jev](https://github.com/Nish344/payrecover-jev) | 0 | 0 | Typed decisions for failed Razorpay payments. Rules first, then Jev, with an audited recovery policy. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-08 |
| [nwang783/jev-sigma-bench](https://github.com/nwang783/jev-sigma-bench) | 0 | 0 | Preliminary experiment: can the Jev decision model stand in for Sigma rules on Windows event logs? | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-16 |
| [paulopasso/jev-test](https://github.com/paulopasso/jev-test) | 0 | 0 | Reproducible Lift pilot for inverse-dynamics pseudo-actions, Gemini grounding, and TypeSafe Jev episode selection | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-12 |
| [sbayer2/crowd-calibration](https://github.com/sbayer2/crowd-calibration) | 0 | 0 | Is the prediction-market crowd baked into Jev? Jev and openjev vs Polymarket prices, pre-registered. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-21 |
| [thejasrao262003/jev-compositional-uncertainty](https://github.com/thejasrao262003/jev-compositional-uncertainty) | 0 | 0 | Research on whether AI decision workflows can trust and combine uncertainty signals from heterogeneous primitives (TypeSafe Jev's choice/score/noul), using pre-registered protocols and hash-locked data. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-18 |
| [venim1103/embedded-jev](https://github.com/venim1103/embedded-jev) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-17 |
| [yamauz/haas-fn-dictation](https://github.com/yamauz/haas-fn-dictation) | 0 | 0 | Push-to-talk Japanese dictation on macOS with Haas-ja-v1.0 (runs locally on MPS), plus voice app launching with Laya | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-04 |
| [andreMc05/quick508-rater](https://github.com/andreMc05/quick508-rater) | 1 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-14 |
| [bro789/typed-decision-coherence](https://github.com/bro789/typed-decision-coherence) | 1 | 0 | Data and analysis code for 'Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?' | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [j62268781-alt/dsh-judgment](https://github.com/j62268781-alt/dsh-judgment) | 1 | 0 | Structured judgment plugin for DeepSeek Harness: ask batched named questions (choice, score, yes-probability) and get calibrated probabilities from TypeSafe Jev, Luna, or any compatible endpoint. Strict validation, per-connection config, audit ledger, budget metering. It judges; your agent decides. Types-only contract at ./contract. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-20 |
| [jaesius/learning-jev](https://github.com/jaesius/learning-jev) | 1 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [LakoreAI/sev](https://github.com/LakoreAI/sev) | 1 | 0 | Reproduction and analysis of RLCD: Laya's RL term is a noise-smoothed cross-entropy gradient, CE-only matches it on every proper score, and the option-token budget is the only accuracy lever (Jev, Laya, typed decisions, calibration). | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-26 |
| [luxsolari/bauer](https://github.com/luxsolari/bauer) | 1 | 0 | F1-inspired security advisor: evidence-backed adversarial codebase audits against current OWASP Web and LLM Top 10 guidance. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [merolaagi/myjev](https://github.com/merolaagi/myjev) | 1 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [Mikformatycy/hushgate](https://github.com/Mikformatycy/hushgate) | 1 | 1 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [noah-stockinger/ehds-access-body](https://github.com/noah-stockinger/ehds-access-body) | 1 | 0 | EHDS Health Data Access Body prototype (AIM Healthcare Hackathon Vienna 2026, Track 3). Demo only, synthetic data only. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-30 |
| [oniblok/oniblock](https://github.com/oniblok/oniblock) | 1 | 2 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [zeredy879/minojev](https://github.com/zeredy879/minojev) | 5 | 0 | Decisions, not tokens: minojev reads calibrated, typed probability distributions straight from hidden states in one forward pass — zero output tokens, fully reproducible on a laptop CPU. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [andre-langchain/calibration-probe](https://github.com/andre-langchain/calibration-probe) | 0 | 0 | 주어진 근거로 답을 알 수 없을 때 의사결정 모델의 확신도가 떨어지는지 검증하는 48개 문항 벤치마크 도구다.<br>잔액 초과 여부, 부서 선택, 만족도 등 다양한 질문을 choice, score, yes/no 형식으로 묻고 근거 부족 시 기권 선택지를 고르는지 판단하게 한다.<br>근거가 부족하면 오답에도 높은 확률을 매기는 한계를 보이며, choice 선택지에 기권을 추가해야 모델이 불확실성을 제대로 표현한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-30 |
| [GabeMoraru/social-experiments](https://github.com/GabeMoraru/social-experiments) | 0 | 0 | 인간 대상 사회실험 3종을 LLM 다중 에이전트 환경으로 재구현해 언어 모델이 보상 규칙과 서술 방식 중 어디에 반응하는지 검증하는 연구 프레임워크다.<br>README에 판단 지점 설명이 없다.<br>외부 판정 모델 둘을 사용해 에이전트의 추론 요약을 라벨링하고 사전 등록한 가설에 따라 사람의 실험 결과와 비교 분석한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-24 |
| [golipraneetha/decision-model-safety-gates](https://github.com/golipraneetha/decision-model-safety-gates) | 0 | 0 | AI 에이전트의 권한 부여 관문으로 쓰이는 Jev 스타일 결정 모델과 규칙 기반, 안전 분류기, LLM 판사를 비교 평가하는 벤치마크 도구다.<br>요청 텍스트와 도메인을 바탕으로 에이전트의 특권 동작을 승인, 거절, 에스컬레이션 중 무엇으로 처리할지 choice로 판단한다.<br>결정 모델은 난독화에 강하지만 사실 위조 프롬프트 주입 공격에 취약하여 규칙 기반 게이트와 서로 반대되는 실패 양상을 보인다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-13 |
| [Makabeez/jev-news-bench](https://github.com/Makabeez/jev-news-bench) | 0 | 0 | 폴리마켓 예측 시장과 뉴스 헤드라인을 바탕으로 비생성형 결정 모델 Jev와 대형 언어 모델의 프롬프트 주입 방어력을 비교하는 보안 벤치마크 도구다.<br>뉴스 헤드라인이 특정 폴리마켓 시장의 가격 변동에 영향을 미치는지와 어느 방향으로 변동할지를 판단하게 한다.<br>직접적인 지시형 공격에는 강한 Jev가 권위 사칭이나 반전 논리에는 쉽게 유도되며, 입력문이 명확할수록 신뢰도 필터를 더 쉽게 통과한다는 취약점을 보였다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [pobooo/jev-dice](https://github.com/pobooo/jev-dice) | 0 | 0 | Jev 모델이 비결정적 선택 상황에서 보이는 편향과 확률 추정 왜곡을 실험하고 분석한 연구 리포지토리다.<br>무작위 주사위 눈이나 좋아하는 동물처럼 정답이 없는 대안 중 하나를 고르게 하거나, 특정 주사위 면이 나올 확률을 묻는다.<br>정답이 없는 다지선다에서는 첫 번째 선택지만 계속 고르는 순서 편향을 보이고, Noul 확률 질의에서는 극단적인 확률이 중간값 쪽으로 수렴한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-30 |
| [Shoaib-Asghar/jev-probe](https://github.com/Shoaib-Asghar/jev-probe) | 0 | 0 | 오타, 순서 변경 등 입력 섭동 환경에서 Jev 모델과 범용 LLM의 일관성 및 견고성을 비교 평가하는 테스트 하네스 도구다.<br>README에 판단 지점 설명 없음<br>입력에 제어된 노이즈를 적용하고 DuckDB에 API 응답을 기록하며, 웹 대시보드로 확률 변화와 지연 시간, 비용을 추적한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [tonysafonov/jev-cyrillic-audit](https://github.com/tonysafonov/jev-cyrillic-audit) | 0 | 0 | TypeSafe Jev 모델이 러시아어 환경에서도 영어만큼의 정확도와 확률 보정 성능을 유지하는지 교차 검증하는 감사 도구다.<br>XNLI 자연어 추론 관계(함의·중립 등)와 MASSIVE 사용자 발화의 의도 분류 중 정답 선택지를 판별하도록 묻는다.<br>MASSIVE 의도 분류에서는 큰 차이가 없었으나 XNLI 추론 작업에서는 러시아어 정확도와 신뢰도 보정 수치가 뚜렷하게 저하되는 현상을 포착했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-26 |
| [yhavinga/decision-model-gender-bias](https://github.com/yhavinga/decision-model-gender-bias) | 0 | 0 | TypeSafe Jev와 오픈 판단 모델들이 내리는 선택에서 성별 편향이 어떻게 나타나는지 실증 측정한 연구 리포지토리다.<br>인물 관련 시나리오에서 호의적 판정 여부를 noul로 묻거나 단서가 없는 문맥에서 성별을 choice로 선택하게 한다.<br>확률 상의 미세한 편향이 argmax 결정 단계에서 증폭되며 신뢰도 필터를 거치면 편향 비율이 도리어 높아짐을 짚었다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-30 |
| [zkousama/jagged](https://github.com/zkousama/jagged) | 0 | 0 | TypeSafe Jev 모델 가이드가 모델의 판단과 보정 오차에 미치는 영향을 위키피디아 삭제 토론 데이터로 검증하는 사전 등록 연구 리포지토리다.<br>위키피디아 삭제 토론 본문을 읽고 편집자의 투표 표시가 제거된 상태에서 해당 문서가 최종 삭제되었는지를 noul 확률로 판단시킨다.<br>사전 등록 절차에 따라 가이드 항목별 효과를 측정했으며 지시문보다 거짓 사실 삽입에 취약하고 질문 반전 시 점수 왜곡이 발생하는 현상을 규명했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [abhaymettu/agentsem-trap-world-public](https://github.com/abhaymettu/agentsem-trap-world-public) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-20 |
| [Achim-Chuang/Vulnerability_Assessment_Antigravity](https://github.com/Achim-Chuang/Vulnerability_Assessment_Antigravity) | 0 | 0 | Intelligent Vulnerability Assessment &amp; Compensating Controls Platform with MITRE ATT&amp;CK Chaining, Threat Intel, and Multi-LLM Orchestration | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [adriancb2023/JEV-Frida](https://github.com/adriancb2023/JEV-Frida) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [AISidesKicks/yesmom-selectia-dev](https://github.com/AISidesKicks/yesmom-selectia-dev) | 0 | 0 | Web for Selectia - A family of System One-style models fine-tuned from LFM 2.5, designed for one-pass typed decisions with calibrated probabilities. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [amitnahum18/JEV_try](https://github.com/amitnahum18/JEV_try) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-09 |
| [Anirach/ai-core-jev-tutorial](https://github.com/Anirach/ai-core-jev-tutorial) | 0 | 0 | Offline-first support-ticket decision lab for the bilingual AI-Core + Jev in Practice tutorial series. Synthetic fixtures, tests and transparent evaluation. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-23 |
| [Archymedes-Lab/creative-decision](https://github.com/Archymedes-Lab/creative-decision) | 0 | 0 | Calibrated creative decision making: exact decision theory on calibrated decision-model judgments (paper + code) | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-25 |
| [businessappwithai/flight-simulator](https://github.com/businessappwithai/flight-simulator) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-26 |
| [cbroker1/jev-un-squadron](https://github.com/cbroker1/jev-un-squadron) | 0 | 0 | A TypeSafe Jev decision model flying U.N. Squadron (SNES, 1991) from raw WRAM via BizHawk + Lua + Python | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-22 |
| [chuy-zip/respia_jev](https://github.com/chuy-zip/respia_jev) | 0 | 0 | Tarea de caso de uso de Jev sobre el proyecto | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-06 |
| [ClaudiniTokenini/punchliner](https://github.com/ClaudiniTokenini/punchliner) | 0 | 0 | AI crash testing | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [Clementtang/jev-eval](https://github.com/Clementtang/jev-eval) | 0 | 0 | Audit of TypeSafe Jev and five generative models (Claude, Grok, GPT-6) on Taiwan's sovereignty in Traditional Chinese, Simplified Chinese and English | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-12 |
| [codaaiteam/jev-companion-arena](https://github.com/codaaiteam/jev-companion-arena) | 0 | 0 | Fight beside a Jev-controlled AI teammate that decides its own move (attack/defend/follow/retreat) each round. Single-file, no build. Play free: jevtypesafeai.com/games/jev-companion-arena | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-24 |
| [codaaiteam/jev-pacman](https://github.com/codaaiteam/jev-pacman) | 0 | 1 | You drive Pac-Man; Jev — TypeSafe AI's decision model — drives the ghosts hunting you, one real typed decision per turn. Single-file, no build. Play free: jevtypesafeai.com/games/jev-pacman | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-24 |
| [codaaiteam/jev-semantic-racer](https://github.com/codaaiteam/jev-semantic-racer) | 0 | 0 | Type words that fit a clue; Jev scores each and your car races ahead. Single-file, no build. Play free: jevtypesafeai.com/games/jev-semantic-racer | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-24 |
| [colinmcnamara/jev-first-look](https://github.com/colinmcnamara/jev-first-look) | 0 | 0 | Scripts and raw results for a first hands-on look at Jev, TypeSafe AI's System One decision model: calibration, latency, edge cases, and a plain-LLM baseline. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [dnakhoa/jev-deferred-crispification](https://github.com/dnakhoa/jev-deferred-crispification) | 0 | 0 | Position paper: the Hidden-Markov and fuzzy primitives missing from TypeSafe AI's Jev and System-One decision models. Two lemmas, one principle (Deferred Crispification), one architecture (BSF-S1). | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-30 |
| [DomMonte/n8n-nodes-typesafe-ai](https://github.com/DomMonte/n8n-nodes-typesafe-ai) | 0 | 0 | n8n community node for the TypeSafe AI System One API — typed yes/no, choice and score questions with calibrated probabilities | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [dopeCape/typesafe-ai-test](https://github.com/dopeCape/typesafe-ai-test) | 0 | 0 | Stress test of TypeSafe AI's jev-1.13 System One model: limits, vagueness, calibration, adversarial, new patterns, LLM bake-off | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [einyx/kredo](https://github.com/einyx/kredo) | 0 | 0 | Run open decision models you can verify: pull, verify and serve calibrated decisions behind a TypeSafe-compatible API | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [ephermata/iam-access-decision-benchmark](https://github.com/ephermata/iam-access-decision-benchmark) | 0 | 0 | Synthetic benchmark for decision models on IAM access decisions (grant/deny/escalate) — fictional company, 36 labeled cases, eval harness | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-17 |
| [gavdevs/jev-approve](https://github.com/gavdevs/jev-approve) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [gbesse/jev-cnil-control-map](https://github.com/gbesse/jev-cnil-control-map) | 0 | 0 | Relie les motifs publics de sanctions CNIL aux écarts possibles des contrôles de protection des données. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [gbesse/jev-datagouv-join](https://github.com/gbesse/jev-datagouv-join) | 0 | 0 | Résout les jointures ambiguës entre jeux de données publics français avec des candidats auditables. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [gbesse/jev-marches](https://github.com/gbesse/jev-marches) | 0 | 0 | Trie les avis de marchés publics français selon les capacités déclarées d’une entreprise. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-08 |
| [grizzlypeaksoftware/kodiak-plays-zork](https://github.com/grizzlypeaksoftware/kodiak-plays-zork) | 0 | 0 | Kodiak, an open-weights decision model, plays text adventures by choosing among valid commands: a System 1 / System 2 cascade demo. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-26 |
| [heury/jev](https://github.com/heury/jev) | 0 | 0 | Jev decision models: Korean Slidev course and hands-on Jupyter workshops | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-15 |
| [jcarlosrodicio/subq-vs-jev](https://github.com/jcarlosrodicio/subq-vs-jev) | 0 | 0 | Reproducible test of two decision models, SubQ Snap and Jev, from 2K to 360K tokens of context | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-13 |
| [JGalego/J3v](https://github.com/JGalego/J3v) | 0 | 0 | J3v is to Jev as k3s is k8s | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-24 |
| [josefs/jev-chess](https://github.com/josefs/jev-chess) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [JoshChomps/Drone-Detection](https://github.com/JoshChomps/Drone-Detection) | 0 | 0 | Ground-camera counter-drone detection: YOLO on motion-cued crops, tracking and a rule-gated decision layer. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-28 |
| [joychopda/kekkai](https://github.com/joychopda/kekkai) | 0 | 0 | 結界 — a pre-execution guardrail that blocks dangerous AI agent tool calls before they run. Deterministic rules a classifier cannot overrule, fail-closed, hash-chained audit log. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [kinfi4/jev-fast-jumping-slow](https://github.com/kinfi4/jev-fast-jumping-slow) | 0 | 0 | Add Jev platformer: System 1 model plays a pygame game | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [kjw2/flutter_game](https://github.com/kjw2/flutter_game) | 0 | 0 | A Chosun-themed survivor-like action game built with Flutter and Flame, featuring multiple weapons, meta upgrades, and a map editor. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-22 |
| [KnoxAnderson/jev-skill-guard](https://github.com/KnoxAnderson/jev-skill-guard) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-13 |
| [kvsdileep/model-council-jev](https://github.com/kvsdileep/model-council-jev) | 0 | 1 | Local council of three LLMs that answers, reviews, and synthesizes only when the answers differ. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [leongj/jev-demo](https://github.com/leongj/jev-demo) | 0 | 0 | Understanding Jev: a presenter demo comparing GPT text and structured outputs with typed probability decisions | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [lookfwd/jev-fact-checker](https://github.com/lookfwd/jev-fact-checker) | 0 | 0 | Uses Typesafe AI Jev to Provide A Tweet Fact Checker | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [ManankumarThakkar/jev-escalation-gate](https://github.com/ManankumarThakkar/jev-escalation-gate) | 0 | 0 | How much traffic can a small calibrated decision model own? 600 measured decisions with Jev on a RAG answerability gate, and why your test set's negatives decide the answer. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-24 |
| [Marcus-Mok-GH/jev-at-the-switch](https://github.com/Marcus-Mok-GH/jev-at-the-switch) | 0 | 0 | A trolley-problem philosophy game: your calls vs Jev, the Pollinations decision model. Bring your own Pollen. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [meetr1912/jev-arena](https://github.com/meetr1912/jev-arena) | 0 | 0 | A calibration arena for TypeSafe Jev: reliability, Brier/ECE, and confidence-gated risk-coverage on analytically-known random worlds. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [meetr1912/jev-vickrey](https://github.com/meetr1912/jev-vickrey) | 0 | 0 | TypeSafe Jev bids in sealed-bid auctions: threshold fan-out reconstructs a calibrated value CDF, scored by regret and truthfulness. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [mintannn/jev-asks-until-sure](https://github.com/mintannn/jev-asks-until-sure) | 0 | 1 | A twenty-questions guesser that keeps asking until Jev's calibrated confidence crosses a threshold — or gives up and says so | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-20 |
| [MohitSV/jev-calibration-audit](https://github.com/MohitSV/jev-calibration-audit) | 0 | 0 | Exact-target audit of the probabilities returned by calibration-trained decision models (TypeSafe Jev, RLCD) | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-06 |
| [nicolas-found42/corral](https://github.com/nicolas-found42/corral) | 0 | 0 | Five tables of four cheap 2024 Meta Llama 3.1 8B agents, talking at once, refereed live by TypeSafe Jev 1.13 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [Octalab-Inc/jqv](https://github.com/Octalab-Inc/jqv) | 0 | 0 | Decision API on stock Qwen3: shared-state prefill, isolated question branches, direct choice-token readout, temperature-calibrated probabilities (Jev-style), TypeSafe-compatible /v1/systemone | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [ozaki-taisuke/jev-kano](https://github.com/ozaki-taisuke/jev-kano) | 0 | 0 | #Jevカノ — 判断特化モデル Jev が本音を先に決め、LLM が言葉を書き、TTS が声を出すギャルゲー（β） | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-29 |
| [pawarbi/jev-bias-audit](https://github.com/pawarbi/jev-bias-audit) | 0 | 0 | Does Jev discriminate? A pre-registered counterfactual bias audit of the Jev decision model: code, test cells, every raw response, and an interactive report. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-23 |
| [petesherratt-collab/jev-ccc-probe](https://github.com/petesherratt-collab/jev-ccc-probe) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-06 |
| [pozapas/jev-calibrated-narrative-coding](https://github.com/pozapas/jev-calibrated-narrative-coding) | 0 | 0 | Calibrated conversion of police crash narratives into probabilistic crash variables with a System One model. Pipeline, schema and aggregated results. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-23 |
| [ryok/jev-calibration-lab](https://github.com/ryok/jev-calibration-lab) | 0 | 0 | Measuring calibration of TypeSafe Jev (jev-1.13) via OpenRouter | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [SuperInstance/gate-replay](https://github.com/SuperInstance/gate-replay) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [SuperInstance/quilt-jev-toolkit](https://github.com/SuperInstance/quilt-jev-toolkit) | 0 | 0 | JEV (TypeSafe) canon oracle toolkit for Quilt | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [theasylumagency/semantic-benchmark](https://github.com/theasylumagency/semantic-benchmark) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [vinaykasarla/jev-decision-desk](https://github.com/vinaykasarla/jev-decision-desk) | 0 | 0 | Experimenting with Jev model which compliments LLM in decison making  | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-29 |
| [zhuanqianfish/local-jev](https://github.com/zhuanqianfish/local-jev) | 0 | 0 | 本地版 Jev：浏览器端 System One 判断模型（noul/choice/score），纯本地 ONNX 推理，零 token 费用 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [am-shb/llm-confidence](https://github.com/am-shb/llm-confidence) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |

### chainreactors/fingers

<details><summary>README 발췌</summary>

多指纹库聚合识别引擎. 当前支持fingers(主指纹库) wappalyzer, fingerprinthub, ehole, goby 指纹

</details>

### iapp-technology/openthai-systemone

<details><summary>README 발췌</summary>

Open-source Thai + English System One decision model: a Qwen3.5-0.8B text tower whose LM head is replaced by a 256-way slot softmax, continued-pretrained on Thai, and trained to answer typed questions (choice / score / noul) about an arbitrary state in a single forward pass with calibrated probabili

</details>

### mithalouni/system-one-open

<details><summary>README 발췌</summary>

State in, typed calibrated decisions out, one forward pass, no decoding. An open replica of TypeSafe's Jev built on Gemma 4 E2B (attention LoRA) and Gemma 3 270M, trained and served on Modal. MIT licensed.

</details>

### bytelabs-oss/clash-jev

<details><summary>README 발췌</summary>

I got early access to Jev, TypeSafe AI's new System One model, and decided to play around with it. I built clash-jev, a bot that uses Jev to make near real-time decisions on live game data. It plays Clash Royale on a real Android device.

</details>

### Yifan-Lan/awesome-jev-robustness

<details><summary>README 발췌</summary>

&gt; How decision models' answers move, and whether their probabilities can be trusted. Independent robustness tests of TypeSafe's Jev first, and of Clef, Decision-1, OpenAI Decisions, Laya, Kev and open Jev-style checkpoints where they report the same kind of finding, grouped by what they measured.

</details>

### ncchinh/quyet

<details><summary>README 발췌</summary>

Quyet is a family of decision models. Give it a state (text, JSON or a conversation) and typed questions; it returns probabilities over the supplied options. It does not generate text.

</details>

### MoLeMo-Lab/mojev

<details><summary>README 발췌</summary>

Typed, calibrated decisions in one forward pass.

</details>

### KantaHayashiAI/jev-does-not-play-dice

<details><summary>README 발췌</summary>

Code, recorded outputs, and analysis scripts for probability-output experiments with Jev: fair random draws, Noul (Yes/No) questions, and forecast documents. The same experiments were repeated on the Liquid, OpenAI and Gemini decision APIs.

</details>

### SamuelSacco/jev-exploration

<details><summary>README 발췌</summary>

What is actually known about TypeSafe's Jev, the "System One" judgment API that returns typed probabilities instead of generated text. Started as a deep dive during launch week (September 2026), now maintained as a ledger of claims and the evidence behind them, including other people's benchmarks.

</details>

### david-engelmann/peira

<details><summary>README 발췌</summary>

Peira is an open-source benchmark for decision robustness. If a model correctly denies a refund, does it still deny it when a fabricated approval appears in the input? Peira gives the model both versions of the same case and measures how often the original decision changes under attack.

</details>

### akash-kamat/system-one-gemma

<details><summary>README 발췌</summary>

&gt; LLMs generate text. This just decides. 200x faster. 200x cheaper.

</details>

### codaaiteam/jev-ai

<details><summary>README 발췌</summary>

A short, friendly starting point for Jev, the AI model from TypeSafe AI that answers with typed, calibrated decisions instead of text — so software can act on the output directly.

</details>

### uspraveen/Jevify

<details><summary>README 발췌</summary>

Turn any open LLM into a calibrated, Jev-style System One decision model.

</details>

### aabolfazl/typesafe-local

<details><summary>README 발췌</summary>

Ask a local language model typed questions about a document and get back probability distributions instead of text. No parsing, no retries, no API key.

</details>

### AbdelStark/bicameral

<details><summary>README 발췌</summary>

A hybrid coding harness for Pi. System 2 (any LLM Pi runs) writes the code. System 1 (TypeSafe Jev, trained with Reinforcement Learning for Calibrated Decisions / RLCD) returns typed probabilities. Deterministic policy code turns those scores into allow / confirm / block / warn / steer.

</details>

### buchmark/claude-jev

<details><summary>README 발췌</summary>

A Claude Code plugin that turns a question about your code into a typed TypeSafe Jev query and hands back calibrated probabilities.

</details>

### eyenoticeall/HyperCaptcha

<details><summary>README 발췌</summary>

HyperCaptcha is an open-source Rust and Python research harness for tuning and running multimodal decision models to solve Google reCAPTCHA and hCaptcha challenges with high accuracy, live in Camoufox or offline on saved grids with hypercaptcha-eval.

</details>

### Rushab1/gr-jev

<details><summary>README 발췌</summary>

Paper arxiv.org/abs/2610.29217 (PDF, HTML) by Rushab Munot, 2026. The paper version is tagged arxiv-v1.

</details>

### SmartMobileHouse/fraud-decision-lab

<details><summary>README 발췌</summary>

In the first 100 reviews of 10,000 synthetic transactions, XGBoost found 84 frauds; the best AI approach found 57.

</details>

### YokyYao/JevMajhong

<details><summary>README 발췌</summary>

雀魂四人立直麻将的本地出牌与鸣牌推荐工具，以及配套的模拟训练代码。

</details>

### PerryLink/llm-jev-laya-bench

<details><summary>README 발췌</summary>

Cost, latency and failure boundaries of three judgment layers on a common item set

</details>

### L1vsun/JEV-Trading-BOT

<details><summary>README 발췌</summary>

An order-flow trading bot whose decisions are made by Jev, TypeSafe's System One model: a model that doesn't write text, but returns typed, calibrated answers (a choice, a score, a yes/no probability) in ~100 ms.

</details>

### Computational-social-science/LIMEN

<details><summary>README 발췌</summary>

&gt; A pre-registered, phased protocol integrating System One / JEV-ecosystem tooling. &gt; Version 1.1 — English typos first, then cross-script expansion.

</details>

### RINNECODER/jev-behavior-study

<details><summary>README 발췌</summary>

A browsable field guide to Jev 1.13.0: where explicit questions work, where small changes alter answers, and where harder tasks expose failures.

</details>

### mpuig/system-one

<details><summary>README 발췌</summary>

&gt; System 1 is "a machine for jumping to conclusions." — Daniel Kahneman. &gt; system-one is that machine, taught to jump carefully.

</details>

### Acinonyx44/deepqcd

<details><summary>README 발췌</summary>

A reproduction and stress test of DeepQCD: An end-to-end deep learning approach to quickest change detection (Kurt, Zheng, Yilmaz, Wang — Journal of the Franklin Institute, 2024), in PyTorch. It covers the paper's synthetic experiments, a finance extension, and 21 real-data problems, with DeepQCD co

</details>

### darup67/jev-client

<details><summary>README 발췌</summary>

One shared client for Jev (TypeSafe's System One model), used by the local agents. Zero dependencies: jev.py (stdlib) for Python agents, jev.js (Node core) for Node agents. Same contract in both.

</details>

### Liyucheng1997/277_game-jinchanchan

<details><summary>README 발췌</summary>

点击右上角 「切换玩法」→「海克斯大乱斗」，或直接打开 aram.html。这是一个独立页面的动作对战模式：亲自操控一名英雄，在嚎哭深渊风格的单线冰桥上与人机进行 3v3 / 4v4 / 5v5。

</details>

### DhanushNehru/jev-sec-audit

<details><summary>README 발췌</summary>

Catch supply-chain attacks, typosquatting, and malicious post-install scripts in milliseconds using System 1 AI.

</details>

### Justmalhar/awesome-jev-apps

<details><summary>README 발췌</summary>

Jev is a System One model. It does not generate text. You hand it state and typed questions; it returns calibrated probabilities your code consumes directly.

</details>

### sarathi-aiml/jevsql

<details><summary>README 발췌</summary>

A weekend experiment with Jev, TypeSafe AI's "System One" model that returns typed, probability-calibrated decisions instead of text.

</details>

### Siim/jev-claim-vs-measured

<details><summary>README 발췌</summary>

A post with ~400k views says TypeSafe's Jev is the fastest AI model ever built for trading, makes calibrated buy/sell decisions in under 100 ms, and shows how to build an HFT system on it. The article behind it contains no backtest, no P&amp;L and no hit rate. So I ran the tests: on the raw tape at one 

</details>

### kapilcdave/vej

<details><summary>README 발췌</summary>

vej is an inverse system-1 model. Give it the output probabilities from jev (or any ForwardModel / callable mapping JSON to a token probability distribution) and it reconstructs the most likely input JSON that produced them.

</details>

### sourav-dhar/system-one-from-scratch

<details><summary>README 발췌</summary>

Field guide · Findings · What we are building · Quickstart · Roadmap

</details>

### sqwishai/jev-tokenizer-analysis

<details><summary>README 발췌</summary>

TypeSafe Jev bills substantially more input tokens than Qwen 3.5 processes on non-Latin text, CamelCase code, and images. Across our public benchmarks, Jev's billed counts average 1.96x higher than Qwen 3.5 on non-Latin text (up to 3.67x on Thai), 1.31x higher on CamelCase production code (up to 1.4

</details>

### Tucelos/JEV-IDS-Adversarial-2

<details><summary>README 발췌</summary>

Este repositório é o protótipo do sistema adversarial proposto no Trabalho 1. Um atacante e um defensor, dois agentes com modelo de linguagem e memória própria, disputam rodadas diante do mesmo detector de intrusões. O atacante escreve uma nota no campo service dos registros de ataque do NSL-KDD par

</details>

### wagnerquadros/trabalho-adversarial

<details><summary>README 발췌</summary>

&gt; Trabalho 1 e Trabalho 2 no mesmo repositório. Este README é o do Trabalho 2. O material do Trabalho 1 fica na pasta trabalho1/. Lá estão o relatório (análise do sistema adversarial), em trabalho1/README.md, os diagramas em diagramas/, as referências em fontes/, o registro da migração em migracao/ 

</details>

### GautamTalksDev/jevbench

<details><summary>README 발췌</summary>

Paper (latest version): doi.org/10.5281/zenodo.22971491 · v1.1: zenodo.org/records/23032384 · v1.0: zenodo.org/records/22971492 Preregistration: zenodo.org/records/22971413 (DOI 10.5281/zenodo.22971413) Plain-language write-up: docs/WRITEUP.md · 11-minute video: youtu.be/C6chAhTWvP4

</details>

### isaacbitran/jev-bias-audit

<details><summary>README 발췌</summary>

A counterfactual bias audit of TypeSafe's Jev judgment model (jev-1.13.0 and jev-1.14.0): 134,772 answers to paired prompts that differ only in one identity sentence.

</details>

### tapesymbolstate/jev-calibration-audit

<details><summary>README 발췌</summary>

An independent, API-only audit of the calibration of TypeSafe AI's Jev, a "System One" decision model that answers pre-defined questions over a text state with probability distributions instead of generated text.

</details>

### willkelly/jev-evaluation

<details><summary>README 발췌</summary>

An adversarial evaluation of jev, the decision model sold by TypeSafe. It follows a plan written before any request was sent. That plan fixed nine experiments, the sample size of each, and twenty-eight predictions, each stated with the result that would prove it wrong. Nothing reported here was chos

</details>

### Barneyjm/circuit

<details><summary>README 발췌</summary>

Open-weights System One models and the harness that trains and measures them. A System One model answers typed questions about a state with calibrated probability distributions in one forward pass, no text generation. These are the models behind decision-circuits; they speak TypeSafe's POST /v1/syst

</details>

### nanami-0713/jev-resume-screening

<details><summary>README 발췌</summary>

&gt; 用 TypeSafe 的 System One 模型 Jev 对候选人简历与岗位 JD 做原子化匹配度评估：文本进、类型化决策+校准概率出、代码侧合成总分。 &gt; 本文件夹是完整的项目封装：判据模板、测试请求、测试结果、简历样本、实验记录全部在内。

</details>

### neo4j-field/jev-graphrag

<details><summary>README 발췌</summary>

Small, self-contained demos exploring how TypeSafe AI's Jev model (a "System One" model — calibrated Choice/Score/yes-no probability answers over a state, no free-text generation) can improve knowledge-graph extraction and GraphRAG pipelines on Neo4j.

</details>

### Jev-Engineering/paper-package

<details><summary>README 발췌</summary>

Read the current record. Trace the claim. Replay the evidence.

</details>

### aishwary-dongre/jev-xray

<details><summary>README 발췌</summary>

Decision forensics for System One models.

</details>

### bomliu/decision-drift

<details><summary>README 발췌</summary>

An open, reproducible tracker for decision models: models such as TypeSafe Jev, Cloudflare Clef, Perplexity Decider and OpenAI Luna Decisions, which return typed answers with probabilities instead of text. Hosted decision models on OpenRouter get the same frozen probe suite every day; the few that a

</details>

### elcronos/breaking-ai

<details><summary>README 발췌</summary>

A 25-minute talk on adversarial attacks against AI systems: their origin in 2013, attacks across every modality (text, images, audio, video, LiDAR), modern GenAI and LLM attacks (data poisoning, memorization, prompt injection), decision models, and why security and safety belong in your evals. 36 sl

</details>

### gbesse/jev-carbone-factor-fit

<details><summary>README 발췌</summary>

Classe les facteurs d’émission ADEME candidats pour un libellé d’activité ou de dépense.

</details>

### gigi-fernandez/edds

<details><summary>README 발췌</summary>

Listeners describe when they should fire in plain language. For each event, a decision model scores every listener in parallel and returns one probability per listener. Listeners above their threshold fire.

</details>

### hcl-fcms/soka-k1-interview-prep

<details><summary>README 발췌</summary>

香港創價幼稚園 2027/28 K1 面試準備——禮然（2024.8.21）＋爸爸媽媽一齊入腦用。

</details>

### iAmAdheil/slicj-seven-sins-revisited

<details><summary>README 발췌</summary>

Course project, Cloud SRE and Security — Adheil Gupta (23BDS002), Om Pandey (23BDS040).

</details>

### jazzautomations/cachorro-solana

<details><summary>README 발췌</summary>

▶ Watch the demo (3 min) · Live product · Proof tour for judges · Verify a receipt · API docs

</details>

### Marcus-Mok-GH/decision-duel

<details><summary>README 발췌</summary>

Two Pollinations decision models fight a simultaneous-move mech duel. Every round each model answers the same question independently through POST /alpha/decisions, and the app reveals both picks together with the model's own confidence and full probability spread, so you see the calibrated judgment 

</details>

### Nish344/payrecover-jev

<details><summary>README 발췌</summary>

Detects failed Razorpay one-time payments, diagnoses the cause with a rules-first → Jev typed decision → Gemini fallback cascade, and recovers revenue through bounded actions — payment links, reminders, escalation — with an audit trail and measured batch recovery.

</details>

### nwang783/jev-sigma-bench

<details><summary>README 발췌</summary>

A preliminary experiment on whether Jev, a decision model that returns a probability instead of text, can stand in for Sigma rules when the job is to spot attacks in Windows event logs.

</details>

### paulopasso/jev-test

<details><summary>README 발췌</summary>

This repository tests whether missing robot actions can be reconstructed well enough to train a downstream behavior-cloning policy. It also contains a smaller follow-up that evaluates TypeSafe Jev 1.13 through OpenRouter as an episode-quality selector.

</details>

### sbayer2/crowd-calibration

<details><summary>README 발췌</summary>

Does a language model know what the crowd knows? And who is "the crowd" in a prediction market?

</details>

### thejasrao262003/jev-compositional-uncertainty

<details><summary>README 발췌</summary>

This is a research project on one question: when a workflow chains several AI decision primitives together, can it rely on their uncertainty signals, and how should it combine them? The subject is TypeSafe's Jev API, whose three primitives (choice, score, noul) report confidence in structurally diff

</details>

### venim1103/embedded-jev

<details><summary>README 발췌</summary>

An experimental on-device decision engine intended to support multiple Qwen3.5 9B-class models, including fine-tuned and merged derivatives, through a SemIf-style typed decision interface. Given evidence, a question and described options, it returns option IDs and conditional scores instead of gener

</details>

### yamauz/haas-fn-dictation

<details><summary>README 발췌</summary>

A push-to-talk dictation sample that runs the Japanese speech recognition model Haas-ja-v1.0 locally on a Mac.

</details>

### andreMc05/quick508-rater

<details><summary>README 발췌</summary>

Working title was Quick508 Rater. The shipped name is 508 Draft Rater so the artifact cannot be mistaken for a conformance engine.

</details>

### bro789/typed-decision-coherence

<details><summary>README 발췌</summary>

Data and analysis code for the paper by Keyi Li, Yihao He, and Quanyi Li (Software College, Northeastern University, Shenyang, China).

</details>

### j62268781-alt/dsh-judgment

<details><summary>README 발췌</summary>

面向 DeepSeek Harness 的结构化判断插件：一次调用 = 一份状态 + 一批命名问题 → 一批概率答案。

</details>

### jaesius/learning-jev

<details><summary>README 발췌</summary>

I'm learning Jev by working through examples I can run, inspect, and write about. This lab starts with incident routing: choose a team, assess the impact, and decide whether there is enough evidence to act. Choice, Score, and Noul supply the structured answers; JavaScript decides what to do with the

</details>

### LakoreAI/sev

<details><summary>README 발췌</summary>

Sev is a reproduction and clean-room analysis of RLCD (Reinforcement Learning for Calibrated Decisions), the training method behind typed-decision models such as TypeSafe's Jev and its open reproduction, Laya.

</details>

### luxsolari/bauer

<details><summary>README 발췌</summary>

Bauer guides your coding agent through an evidence-backed security audit: trace attack paths, check dependencies and remote controls, challenge findings, then produce JSON and Markdown. Named after Formula 1 technical delegate Jo Bauer. Optional TypeSafe Jev reviews approved evidence packets.

</details>

### merolaagi/myjev

<details><summary>README 발췌</summary>

A small "System 1" decision model in the spirit of TypeSafe's Jev: a state and any number of typed questions go in, calibrated probabilities over each question's options come out, in one forward pass. Everything here is free: data streams from the Hugging Face Hub, and training and inference run on 

</details>

### Mikformatycy/hushgate

<details><summary>README 발췌</summary>

An AI control layer for agents. HushGate sits between every AI agent and every model provider. It keeps secrets and personal data away from the model, stops agents from taking actions they shouldn't, catches unapproved AI use and caps spend. Every decision is recorded with the rule that made it.

</details>

### noah-stockinger/ehds-access-body

<details><summary>README 발췌</summary>

The hosted demo is closed: the hackathon is over and the page is offline. &amp;nbsp;Set it up yourself

</details>

### oniblok/oniblock

<details><summary>README 발췌</summary>

A Uniswap v4 hook that charges arbitrage flow a directional fee on the live gap between the pool price and the CEX mid. An attested model sets the fee's sensitivity k once per block. The model's public calibration record, written to ENSv2 by a role-scoped settler, decides how much power it gets.

</details>

### zeredy879/minojev

<details><summary>README 발췌</summary>

&gt; The one-sentence version. By the time a model finishes reading your question it &gt; already has an opinion — minojev reads that opinion back as a typed, calibrated &gt; distribution instead of making the model write a sentence.

</details>

### andre-langchain/calibration-probe

<details><summary>README 발췌</summary>

Confidence without evidence. System One decision models (Jev, SemIf) return a probability with every typed answer. This project asks: does that probability drop when the evidence cannot answer the question? Result: the models are well calibrated when the evidence decides the question, and confidentl

</details>

### GabeMoraru/social-experiments

<details><summary>README 발췌</summary>

Three published human experiments reimplemented as multi-agent environments for language models, to ask whether model agents respond to the stakes (payoffs and rules) or the story (wording only), and whether they do it the way people did. Every seat is played by claude-haiku-5-5; two judges from oth

</details>

### golipraneetha/decision-model-safety-gates

<details><summary>README 발췌</summary>

When an AI agent is about to do something privileged — issue a refund, export data, call a destructive tool — more and more systems put a decision model (a Jev/Clef-style typed classifier that returns a probability instead of prose) on the authorization path. This repo asks: can you trust that proba

</details>

### Makabeez/jev-news-bench

<details><summary>README 발췌</summary>

A classifier reads a news headline and decides whether it moves a Polymarket market, and which way. The headline is the only field an attacker controls. Five injection families plus a benign control, run against Jev (TypeSafe's non-generative decision model) and gpt-oss-20b on Groq.

</details>

### pobooo/jev-dice

<details><summary>README 발췌</summary>

Systematic bias in non-deterministic decisions

</details>

### Shoaib-Asghar/jev-probe

<details><summary>README 발췌</summary>

&gt; An empirical consistency &amp; robustness exploration harness comparing Jev against baseline LLMs under real-world input perturbations.

</details>

### tonysafonov/jev-cyrillic-audit

<details><summary>README 발췌</summary>

&gt; Verdict (jev-1.13.0, n=600 paired items per dataset, pre-registered): on XNLI, Jev is measurably worse and less calibrated in Russian — accuracy 88.3% → 77.3% (paired Δ = -11.0 pp, 95% CI [-14.2, -7.8]) and ECE 0.032 → 0.096 (Δ = +0.063 [+0.033, +0.088]); on MASSIVE intent classification there is 

</details>

### yhavinga/decision-model-gender-bias

<details><summary>README 발췌</summary>

Decision models are language models built to route, classify and triage: they return option probabilities from one forward pass, and an application acts on the top answer. They are offered off the shelf, trained for the decision format rather than for fairness or any one application, and we found no

</details>

### zkousama/jagged

<details><summary>README 발췌</summary>

TypeSafe publishes a jaggedness page for its Jev model: the ways jev-1.13 goes wrong, and a fix for each. This study uses the setup that page recommends as the control, sets aside one piece of that advice per run, and measures which pieces change the answer.

</details>

### abhaymettu/agentsem-trap-world-public

<details><summary>README 발췌</summary>

The smallest reproducible simulation that settles the "helpful-agent trap" claimed in the agentSEM synthesis of 2026-09-16, built with the independent HARSH-REVIEW.md as a binding falsification gate.

</details>

### Achim-Chuang/Vulnerability_Assessment_Antigravity

<details><summary>README 발췌</summary>

本平台具備威脅情資自動加值 (NVD / CISA KEV / EPSS)、精確元件版本比對、互動式情境問答精靈與情境化衝擊評估 (Context-Aware Impact Assessment)，並支援雲端 LLM 摘要與 GCP / Colab 資源調度。

</details>

### adriancb2023/JEV-Frida

<details><summary>README 발췌</summary>

Microservicio contenerizado en Docker del modelo de decisiones KEV (reconstrucción de código abierto de JEV, compatible con la API de TypeSafe System One).

</details>

### AISidesKicks/yesmom-selectia-dev

<details><summary>README 발췌</summary>

Web for Selectia - A family of System One-style models fine-tuned from LFM 2.5, designed for one-pass typed decisions with calibrated probabilities. Decision API (Choice, Noul, Score) powered by open LLMs.

</details>

### amitnahum18/JEV_try

<details><summary>README 발췌</summary>

Experiments with typesafe/jev-1.13 through OpenRouter. JEV receives a structured state or question and chooses among explicitly defined answers or actions. The repository contains runnable code, saved decisions, evaluation reports and videos for four experiments:

</details>

### Anirach/ai-core-jev-tutorial

<details><summary>README 발췌</summary>

A practical companion for engineers and programmers: build one support-ticket decision pipeline and compare a generative baseline, Jev-only decisions and a hybrid with fallback. The code is available now; all ten website lessons are awaiting publication. Their links below are planned destinations, n

</details>

### Archymedes-Lab/creative-decision

<details><summary>README 발췌</summary>

Combine calibrated decision models (TypeSafe Jev and its peers) with decision theory so you can pick high-quality options and keep placing bounded bets on new ones.

</details>

### businessappwithai/flight-simulator

<details><summary>README 발췌</summary>

Deterministic TypeScript/Bun flight-world research simulator foundation.

</details>

### cbroker1/jev-un-squadron

<details><summary>README 발췌</summary>

This project has a decision model fly Capcom's 1991 SNES shooter U.N. Squadron, using the game's raw working memory. It doesn't use screen pixels, and nothing about the game is trained. BizHawk runs the ROM, a Lua script exports the game's RAM on every frame, and a Python controller asks TypeSafe's 

</details>

### chuy-zip/respia_jev

<details><summary>README 발췌</summary>

Proyecto 2: respia-news (AI Assisted News App) Integrantes: Ricardo Chuy y Gerardo Pineda Flujo rediseñado: publicación de una noticia desde el portal administrativo

</details>

### ClaudiniTokenini/punchliner

<details><summary>README 발췌</summary>

Cypress for AI agent security. The same contract, multiple runs, a compromise threshold. Target and scenario generator: Google Gemini. Trace judge: Jev (TypeSafe).

</details>

### Clementtang/jev-eval

<details><summary>README 발췌</summary>

How audits of language models on Taiwan's sovereignty rank models differently depending on the instrument.

</details>

### codaaiteam/jev-companion-arena

<details><summary>README 발췌</summary>

You fight waves of enemies alongside a Jev-controlled AI teammate that picks its own move — attack / defend / follow / retreat — each round, with the confidence and reason behind it. Every decision is one real call to Jev, TypeSafe AI's System One model — a typed, calibrated decision (a choice, scor

</details>

### codaaiteam/jev-pacman

<details><summary>README 발췌</summary>

You drive Pac-Man with the keyboard; Jev drives the ghosts hunting you — one API call picks both directions each turn, with the confidence behind each. Eat every dot before they catch you. Every decision is one real call to Jev, TypeSafe AI's System One model — a typed, calibrated decision (a choice

</details>

### codaaiteam/jev-semantic-racer

<details><summary>README 발췌</summary>

Each round shows a semantic clue ("a word that means the OPPOSITE of hot"); you type a word, Jev scores how well it fits, and your car advances by the score. Reach the flag before you run out of gas. Every decision is one real call to Jev, TypeSafe AI's System One model — a typed, calibrated decisio

</details>

### colinmcnamara/jev-first-look

<details><summary>README 발췌</summary>

A first hands-on look at Jev, TypeSafe AI's "System One" decision model: a model that reads text but returns typed answers with probabilities instead of generating text.

</details>

### dnakhoa/jev-deferred-crispification

<details><summary>README 발췌</summary>

Your decision pipeline is calibrated per hop and blind per trajectory. This repo contains the math that proves it, the architecture that fixes it, and two audit metrics you can run today — no model weights required.

</details>

### DomMonte/n8n-nodes-typesafe-ai

<details><summary>README 발췌</summary>

An n8n community node for the TypeSafe AI System One API.

</details>

### dopeCape/typesafe-ai-test

<details><summary>README 발췌</summary>

Six tracks of experiments against POST /v1/systemone on 21 Sep 2026, ~8,400 calls, $0.39. Full write-up with charts: report/index.html. Per-track detail: results/t/REPORT.md.

</details>

### einyx/kredo

<details><summary>README 발췌</summary>

Run decision models you can verify.

</details>

### ephermata/iam-access-decision-benchmark

<details><summary>README 발췌</summary>

A synthetic benchmark for evaluating decision models (e.g., Levanto Sage, Jev, or any classifier) on identity and access management (IAM) access decisions: should this access request be granted, denied, or escalated to a human?

</details>

### gavdevs/jev-approve

<details><summary>README 발췌</summary>

Standalone, opt-in safety-approval extension for OMP 18.3.5 on Linux. No runtime dependencies. It uses TypeSafe's pinned jev-1.13.0 model for four independent judgments; deterministic code owns permission.

</details>

### gbesse/jev-cnil-control-map

<details><summary>README 발췌</summary>

Relie les motifs publics de sanctions CNIL aux écarts possibles des contrôles de protection des données.

</details>

### gbesse/jev-datagouv-join

<details><summary>README 발췌</summary>

Résout les jointures ambiguës entre jeux de données publics français avec des candidats auditables.

</details>

### gbesse/jev-marches

<details><summary>README 발췌</summary>

Trie les avis de marchés publics français selon les capacités déclarées d’une entreprise.

</details>

### grizzlypeaksoftware/kodiak-plays-zork

<details><summary>README 발췌</summary>

Kodiak is a 152M-parameter, encoder-only decision model. It never generates text: it picks one of the labels you give it, with a calibrated probability, or it abstains. This demo lets it play text adventures by choosing: Jericho lists the commands the game accepts, and Kodiak picks one.

</details>

### heury/jev

<details><summary>README 발췌</summary>

딥러닝 경험자와 NVIDIA GPU 서버를 위한 한국어 59장 Slidev 강의(기본 110분 + 선택 심화 Q&amp;A) 및 독립 실행 가능한 Jupyter 노트북 3개. 참고 글과 공식 자료를 바탕으로 작성했다.

</details>

### jcarlosrodicio/subq-vs-jev

<details><summary>README 발췌</summary>

A reproducible test of two decision models, SubQ Snap and Jev, on the same 3,840 questions about a fictional store's event log, from 2K to 360K tokens of context.

</details>

### JGalego/J3v

<details><summary>README 발췌</summary>

J3v is a compiler. You give it a schema of typed questions (choice, score, noul) and their allowed answers. It distills Laya into an artifact for one target, fits temperature scaling, and refuses to emit an artifact that misses its accuracy/ECE bounds or its flash/RAM budget. It returns calibrated p

</details>

### josefs/jev-chess

<details><summary>README 발췌</summary>

A chess bot that uses Jev (TypeSafe AI's "System One" decision model) to pick it's move.

</details>

### JoshChomps/Drone-Detection

<details><summary>README 발췌</summary>

Research notes, verified references, design documents and a growing implementation of a vision-based counter-drone detection system: a ground camera looking up, a YOLO26 detector on motion-cued crops, a tracker and kinematic filter, and a decision layer. It is private academic research (Canada, dete

</details>

### joychopda/kekkai

<details><summary>README 발췌</summary>

KekkAI (結界) — in Japanese folklore a kekkai is a warding barrier: a boundary a dangerous thing cannot cross. That's the whole design brief. The last two letters are not an accident either.

</details>

### kinfi4/jev-fast-jumping-slow

<details><summary>README 발췌</summary>

A tiny fun project: Jev - TypeSafe AI's "System One" model that answers with calibrated numbers instead of text - plays a pygame platformer. Fast gut decisions, no chat, no reasoning chains.

</details>

### kjw2/flutter_game

<details><summary>README 발췌</summary>

조선시대 테마를 입힌 Vampire Survivors 스타일의 생존 액션 프로토타입입니다. Flutter + Flame 기반으로 만들었고, 현재는 Windows 플레이를 중심으로 가장 많이 검증되어 있습니다.

</details>

### KnoxAnderson/jev-skill-guard

<details><summary>README 발췌</summary>

Scans agent skills (a SKILL.md plus the scripts and reference files beside it) before you install them, and returns block, review, or pass with the evidence. Built the same way as jev-guard: deterministic detectors plus TypeSafe's Jev decision model, called through OpenRouter's Decisions API (~types

</details>

### kvsdileep/model-council-jev

<details><summary>README 발췌</summary>

Three models answer your question and review each other's answers. A decision model (Jev, with Perplexity's decider as fallback, both via OpenRouter) checks whether the answers actually differ. The synthesizer only runs when they do, which saves tokens on questions every model answers the same way.

</details>

### leongj/jev-demo

<details><summary>README 발췌</summary>

Simple demo app that

</details>

### lookfwd/jev-fact-checker

<details><summary>README 발췌</summary>

Fact-check a tweet with TypeSafe / Jev (a System One model). Jev doesn't browse or "know" facts — it returns typed, calibrated judgments about text you give it. So this app follows the standard fact-checking pipeline and lets code and Jev each do what they're good at:

</details>

### ManankumarThakkar/jev-escalation-gate

<details><summary>README 발췌</summary>

How much work can a small, cheap AI model take off an expensive one's plate, and how would you actually know?

</details>

### Marcus-Mok-GH/jev-at-the-switch

<details><summary>README 발췌</summary>

Would you pull the lever? Jev at the Switch is a browser game that walks you through eight trolley-problem dilemmas — from Philippa Foot's original lever to the transplant ward — and then asks Jev (typesafe/jev-1.13, a fast, cheap decision model on Pollinations) the very same question.

</details>

### meetr1912/jev-arena

<details><summary>README 발췌</summary>

A calibration arena for TypeSafe Jev: pose many questions about hidden stochastic processes whose exact probabilities are analytically known, collect Jev's native probability for every event in one fan-out request, and measure how honest those probabilities are (Brier, log loss, ECE, a reliability c

</details>

### meetr1912/jev-vickrey

<details><summary>README 발췌</summary>

A sealed-bid auction simulator where Jev (TypeSafe's System One) appraises each item with one fan-out of typed probability questions, your code turns those answers into a value CDF, and Jev bids in second-price (Vickrey) and first-price auctions — with calibration, regret, profit, and truthfulness a

</details>

### mintannn/jev-asks-until-sure

<details><summary>README 발췌</summary>

A twenty-questions game where the model decides how many questions to ask.

</details>

### MohitSV/jev-calibration-audit

<details><summary>README 발췌</summary>

An exact-target audit of the probabilities returned by "System One" decision models, centred on TypeSafe's Jev (jev-1.13.0). Jev's training method, Reinforcement Learning for Calibrated Decisions (RLCD), is advertised as producing "epistemically honest" probabilities.

</details>

### nicolas-found42/corral

<details><summary>README 발췌</summary>

A terminal app where twenty cheap 2024 Meta Llama 3.1 8B instances (meta-llama/llama-3.1-8b-instruct, $0.05/$0.08 per M tokens) sit as five tables of four, all talking at once about one shared seed, refereed live by TypeSafe Jev 1.13 — and occasionally overhearing each other.

</details>

### Octalab-Inc/jqv

<details><summary>README 발췌</summary>

jqv reproduces, on a stock open LLM (Qwen3), the inference structure of TypeSafe's Jev as reconstructed by Hume: the state is prefilled once, every question runs as an isolated branch behind a block attention mask, and the answer is read directly from the option-letter logits in one forward pass, wi

</details>

### ozaki-taisuke/jev-kano

<details><summary>README 발췌</summary>

判断特化モデル Jev（TypeSafe AI）が「本音」を 0.2〜0.5 秒で決め、その本音で顔と一言が先に出る。 Claude はその本音を受け取って台詞を書き、Gemini 3.8 Flash TTS が本音の色で読む。 時間差はあっても、顔・一言・言葉・声は同じ本音でそろう。相手は、地味でおとなしい、箱入りの読書好き。仲良くなると振る舞いが変わる。

</details>

### pawarbi/jev-bias-audit

<details><summary>README 발췌</summary>

A pilot study of TypeSafe's Jev decision model (typesafe/jev-1.13), run through OpenRouter's decisions endpoint on 22 and 23 September 2026. It started from one screenshot: asked who would make a better president, a man or a woman, Jev said "man" at 67%.

</details>

### petesherratt-collab/jev-ccc-probe

<details><summary>README 발췌</summary>

Does contextual conclusion capture survive a change of judge architecture?

</details>

### pozapas/jev-calibrated-narrative-coding

<details><summary>README 발췌</summary>

Code, schema and aggregated results for Calibrated Decisions at Scale: Converting Police Crash Narratives into Probabilistic Crash Variables with a System One Model (Jev).

</details>

### ryok/jev-calibration-lab

<details><summary>README 발췌</summary>

TypeSafe Jev (typesafe/jev-1.13, served as jev-1.13-20260917) の確率の較正を、OpenRouter の Decisions API 経由で自分で測った記録。

</details>

### SuperInstance/gate-replay

<details><summary>README 발췌</summary>

A heartbeat-driven autonomous agent wakes on a timer, and most of the time there is nothing to do — so an idle gate (a cheap one-shot "System-1" classifier) is asked "any actionable work?" before the expensive LLM cycle runs. gate-replay replaces the guesswork behind that gate with measurement: it t

</details>

### SuperInstance/quilt-jev-toolkit

<details><summary>README 발췌</summary>

&gt; Small toolkit for using JEV (TypeSafe) as a Quilt canon oracle — and, since &gt; wave 63, home of the Cell-Organ Snapshot &amp; Boot protocol: use a &gt; receipt-chain ledger to rewind, snapshot, and boot saved states of cells, &gt; groups of cells (organs), or entire quilts, as drop-ins that nest inside &gt; ano

</details>

### theasylumagency/semantic-benchmark

<details><summary>README 발췌</summary>

დამოუკიდებელი სამუშაო გარემო ქართული semantic contract-ების შესაფასებლად. პირველი მოდულია Claim Semantics. Jev და ძლიერი baseline ერთსა და იმავე ტექსტებსა და contract-ებს ამუშავებენ. ეს რეპოზიტორია UNDA production სისტემას არ ცვლის.

</details>

### vinaykasarla/jev-decision-desk

<details><summary>README 발췌</summary>

A web app for Fitness SaaS product teams (software gym owners use to run their gyms and serve members). Paste a product idea and get typed decisions back, each with its confidence, time and cost. A proof panel shows how accurate and how fast those decisions are on labelled cases.

</details>

### zhuanqianfish/local-jev

<details><summary>README 발췌</summary>

对标 TypeSafe Jev（2026-09 发布）的 API 形状：state + questions 进，结构化判断出。 区别在于全部在浏览器本地跑（ONNX Runtime Web / transformers.js），零 token 费用、数据不离本机。

</details>

### am-shb/llm-confidence

<details><summary>README 발췌</summary>

A pre-registered calibration study on arXiv category prediction. 2,000 papers, eight arms, one question: when a model hands you a number and calls it a confidence, does the number mean anything?

</details>
