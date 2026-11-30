# 🎮 게임·인터랙티브 (247)

[← README](../README.md)

| 리포 | ⭐ | 🍴 | 요약 | 태그 | 최근 푸시 |
|---|---:|---:|---|---|---|
| [fhshaik/typesafe-mario](https://github.com/fhshaik/typesafe-mario) | 466 | 64 | 구조화된 에뮬레이터 RAM 상태 데이터를 바탕으로 Super Mario Bros. 게임 컨트롤러 입력을 직접 결정하는 Jev 기반 에이전트 실험 프로젝트다.<br>게임 상태 JSON을 입력받아 컨트롤러 매크로 선택(Choice), 현재 전방 점프의 유용성 여부(Noul), 즉각적인 위험도 등급(Score)을 판단한다.<br>스크린샷 대신 에뮬레이터 RAM과 텔레메트리를 구조화된 JSON으로 파싱해 전달하며, 타이밍 계산은 코드가 수행하고 Jev가 직접 입력을 결정한다. | [✅](../README.md#legend "코드 확인: 코드에서 Jev API 호출을 찾았습니다") | 2026-09-16 |
| [standardagents/jevpilot](https://github.com/standardagents/jevpilot) | 241 | 46 | TypeSafe Jev 모델을 사용해 자율주행(오토파일럿) 행동을 시뮬레이션하는 Three.js 기반의 드라이빙 시뮬레이터 데모다.<br>주변 교통, 도로 경계, 신호, 정지선 및 목표 경로 정보를 바탕으로 샘플링된 주행 경로 후보(조향 및 속도 조합)와 정지 여부 중 최적의 행동을 선택하도록 묻는다.<br>후보 경로 생성과 기하학적 제어 연산은 로컬 웹 워커에서 처리하고, 컴팩트한 상태 테이블만 서버를 통해 Jev API로 전달해 초당 1.5~4회 주행 경로를 선택한다. | [✅](../README.md#legend "코드 확인: 코드에서 Jev API 호출을 찾았습니다") | 2026-09-17 |
| [TianyuCodings/NanoJev](https://github.com/TianyuCodings/NanoJev) | 2606 | 263 | Qwen3-0.6B 백본 기반으로 토큰 디코딩 없이 병렬 판단 확률 분포를 출력하도록 구현된 오픈소스 Jev 복제 모델 및 훈련 파이프라인이다.<br>게임 상태와 질문이 주어졌을 때 동적 선택지 중 최적 행동 확률(Choice), 명제 참/거짓 확률(Boolean), 정렬 등급 점수(Score)를 판단시킨다.<br>텍스트 토큰 생성 대신 상태·질문·후보군을 한 번의 포워드로 인코딩하고 전용 헤드로 확률 분포를 직접 출력해 4개 게임 제어에 적용했다. | [❌](../README.md#legend "코드에서 못 찾음: 코드 검색으로는 Jev 호출이 보이지 않습니다. 문서에서만 언급했을 수 있습니다") | 2026-10-16 |
| [wingedsheep/argentum-engine](https://github.com/wingedsheep/argentum-engine) | 89 | 48 | Kotlin 기반으로 MTG(Magic: The Gathering) 규칙을 구현한 게임 엔진이자 온라인 멀티플레이 플랫폼이다.<br>게임 내 AI 상대 모드(GAME_AI_MODE=jev)에서 게임 액션 및 플레이 선택지를 판단한다.<br>결정론적 룰 엔진, RL/MCTS 학습용 Gym 환경, 오라클 텍스트 파서 Assay와 함께 트리 탐색·LLM·Jev AI 컨트롤러를 제공한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [christianmat/jev-pokemon](https://github.com/christianmat/jev-pokemon) | 139 | 11 | 인공지능 모델 Jev가 포켓몬스터 레드를 직접 플레이하도록 에뮬레이터와 연동해 의사결정을 수행하는 프로젝트다.<br>이동 목적지, 대화 상대, 전투 기술, 포켓몬 교체, 메뉴 선택 등 게임 내 가능한 행동 목록 중에서 하나를 고른다.<br>하네스가 메모리를 읽어 규칙상 가능한 선택지와 정보를 구성하고, 길 찾기 같은 단순 조작만 처리하며 진행을 전적으로 모델 판단에 맡긴다. | [❌](../README.md#legend "코드에서 못 찾음: 코드 검색으로는 Jev 호출이 보이지 않습니다. 문서에서만 언급했을 수 있습니다") | 2026-09-28 |
| [virajbhartiya/laya-vs-jev](https://github.com/virajbhartiya/laya-vs-jev) | 120 | 12 | Laya vs Jev: local MLX and hosted AI decisions playing T-Rex side by side, with live metrics and replay recording | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [Prophetlab/JevPokerBench](https://github.com/Prophetlab/JevPokerBench) | 45 | 7 | 텍사스 홀덤 환경에서 의사결정 모델의 실력을 순위표로 평가하고 직접 대전이나 수 분석을 진행하는 벤치마크 플랫폼이다.<br>주어진 포커 핸드와 베팅 이력 상황에서 폴드, 체크, 콜, 레이즈 중 어떤 행동을 선택해야 하는지 묻는다.<br>외부 API 키 연동과 서버 측 128건 동시성 제어 풀을 갖추고 있으며, 리플레이와 실시간 어드바이저 기능을 웹 화면으로 제공한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [emrickgarrett/OneVOneJev](https://github.com/emrickgarrett/OneVOneJev) | 43 | 9 | Three.js와 Node.js 기반 브라우저 1v1 FPS 환경에서 TypeSafe System One 기반 AI 봇과 스나이퍼 대결을 펼치는 게임이다.<br>서버가 약 9Hz 주기로 구조화된 게임 상태를 바탕으로 이동, 조준각(yaw, pitch), ADS, 발사, 점프 여부를 Choice와 Noul로 질의한다.<br>API 장애 시 매치가 멈추지 않도록 동일한 액션 인터페이스를 공유하는 휴리스틱 로직을 폴백으로 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [NevaMind-AI/JevTown](https://github.com/NevaMind-AI/JevTown) | 55 | 6 | jev based AI town simulation | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-09 |
| [phyous/tsai-sc](https://github.com/phyous/tsai-sc) | 29 | 4 | 구조화된 스타크래프트 셰어웨어 게임 상태를 관찰하고 TypeSafe Jev 모델의 판단으로 키보드와 마우스 입력을 제어하는 하네스 리포지토리다.<br>정리된 아군 및 시야 상태를 바탕으로 유닛 생산, 자원 채취, 탐색, 업그레이드, 전투 등 어떤 명령을 실행할지 choice 형태로 선택하게 한다.<br>화면 캡처가 아닌 구조화된 게임 데이터를 사용하며, 상태 읽기와 추론 중 게임을 일시정지하고 경제와 군사 결정을 분리해 원본 미션 승리를 달성했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-16 |
| [Somnius/shadowrealms-ai](https://github.com/Somnius/shadowrealms-ai) | 21 | 2 | Self-hosted AI Storyteller for World of Darkness: Classic (oWoD Revised) and V5 rules, dice pools from your character sheet, Discord-style chat with voice (listen and speak, local TTS and Whisper), local LLMs (LM Studio / Ollama) with RAG memory, English and Greek. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-24 |
| [joch/jevman](https://github.com/joch/jevman) | 8 | 15 | TypeSafe jev 의사결정 모델을 이용해 팩맨이나 유령의 이동 방향을 실시간으로 조작하는 웹 기반 팩맨 게임이다.<br>갈림길마다 계산된 거리와 유령 상태 정보를 바탕으로 캐릭터가 다음에 이동할 적절한 방향을 choice로 선택하게 한다.<br>사이드 패널에서 모델의 결정 확률과 지연 시간 및 누적 비용을 보여주며, 응답 실패 시 탐욕 알고리즘으로 대체한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-28 |
| [BunsDev/river-oaks](https://github.com/BunsDev/river-oaks) | 7 | 1 | 휴스턴 리버오크스 지구를 배경으로 주민 NPC의 행동과 상호작용을 구현한 3D 시뮬레이션 프로젝트다.<br>자동 방문 모드에서 캐릭터가 이동할 장소와 만날 대상, 도움 방식을 선택하거나 주민의 즉각적인 반응을 판단한다.<br>지도 기반 건물 내부와 거리를 렌더링하고 백엔드 브리지를 붙여 주민 반응과 경제 시나리오를 처리하도록 설계했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-23 |
| [ZeroTang05/Situation-Puzzle](https://github.com/ZeroTang05/Situation-Puzzle) | 22 | 2 | AI 모델 Jev가 사회자를 맡아 플레이어 질문에 답하며 정답을 추리하도록 돕는 오픈소스 바다거북스프 추리 게임 웹 서비스다.<br>플레이어 질문에 대해 '예/아니오/무관/판단불가' 중 하나를 선택하고, 전체 추리 답변이 진상에 부합하는지 성공 여부를 판단한다.<br>판단 확신도가 낮을 때 스스로 인정하며, 판정 의문 시 거대 언어 모델로 교차 검증하거나 방 내 사람이 직접 사회 권한을 넘겨받을 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-23 |
| [wonseokjung/connect-tycoon](https://github.com/wonseokjung/connect-tycoon) | 12 | 22 | 기업 운영 시뮬레이터 환경에서 강화학습과 사람의 피드백으로 의사결정 모델을 학습시키는 오픈소스 도구다.<br>주문·환불·사기 거래 등 주어진 회사 상황(state)에서 어떤 조치를 취할지 보기(criteria) 중 하나를 고르는 choice 판단을 요구한다.<br>시뮬레이터에서 PPO로 학습한 뒤 확신도가 낮을 때만 사람에게 묻는 방식을 쓰고 소형 언어 모델 증류까지 지원한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-29 |
| [lawsirlawsir-png/jev-holdem](https://github.com/lawsirlawsir-png/jev-holdem) | 4 | 0 | 웹 브라우저에서 인공지능 상대 Jev와 일대일로 노리밋 텍사스 홀덤을 겨루는 카드 게임 프로젝트다.<br>Jev에게 족보와 보드 위험도를 점수로 매기고 블러프나 폴드 여부를 판단하게 한 뒤 행동 라인과 베팅 크기를 고르게 한다.<br>로컬 엔진이 게임 규칙을 통제하고 모델 응답이 불확실하거나 API 오류가 생기면 규칙 기반 휴리스틱으로 대체해 게임을 계속 진행한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-17 |
| [0mis/astra-jev-new-vegas](https://github.com/0mis/astra-jev-new-vegas) | 2 | 0 | 폴아웃: 뉴 베가스 게임을 플레이할 때 Jev API와 안전장치를 연동해 메인 스토리를 완주하도록 돕는 파이썬 기반 감독 제어 에이전트다.<br>상호작용, 대화, 이동 등 게임 상황에 맞춰 에이전트가 실행할 다음 플레이 행동을 선택지 형태로 질의한다.<br>API 비용을 1달러 한도로 관리하는 원장과 녹화 상태 확인, 루프 방지 와치독을 두어 안전한 입력 제어를 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-02 |
| [abelardodiaz/doom-in-claude-code](https://github.com/abelardodiaz/doom-in-claude-code) | 2 | 0 | Claude Code 터미널 패널 안에서 ViZDoom을 실행하고 AI가 플레이하도록 돕는 플러그인이다.<br>실제 게임 화면 이미지와 상태 텍스트를 보고 싸움, 회피, 전진 중 어떤 전술을 쓸지와 어떤 목표를 쫓을지 판단한다.<br>초당 약 2.5회 Jev를 호출해 전술을 정하고 상위 두 선택지의 확률 차가 0.2 이상일 때만 판단을 채택한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-31 |
| [baseba/token-clash](https://github.com/baseba/token-clash) | 2 | 0 | PokeTokenBar에서 육성한 포켓몬 데이터를 가져와 다른 플레이어 또는 AI와 턴제 배틀을 즐기는 웹 게임이다.<br>턴마다 플레이어의 시야 정보와 가능한 유효 행동 목록을 바탕으로 어떤 공격 기술을 쓰거나 어떤 포켓몬으로 교체할지 선택지 형태로 묻는다.<br>Skynet 난이도 AI가 Jev API를 호출해 행동을 결정하며 4초 안에 응답이 없으면 자체 고난도 휴리스틱 알고리즘으로 대체한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [desplega-ai/system-one](https://github.com/desplega-ai/system-one) | 2 | 0 | 타입 기반 의사결정 모델 API를 제공하고 모델끼리 대결하는 게임 환경을 갖춘 개발 프로젝트다.<br>플레이어 상태와 이미지를 바탕으로 문을 열려는 행동 여부, 분위기, 핵심 아이템, 위험 등급을 묻는다.<br>다양한 프로바이더를 단일 규격으로 묶고 프레임 지연을 줄이기 위해 스트림 호출 기능을 제공한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-16 |
| [ignitewala/football-agent](https://github.com/ignitewala/football-agent) | 2 | 1 | 선수를 드래프트하고 전술을 설정해 19개 인공지능 구단과 38라운드 리그를 치르는 웹 축구 시뮬레이션 게임이다.<br>상대 구단의 전력, 순위, 최근 흐름, 선수 체력과 이용자의 전술을 바탕으로 상대 감독의 경기 성향, 압박, 템포 선택지를 판단하게 한다.<br>경기일마다 모든 인공지능 구단의 경기 상황을 묶어 한 번에 분류 호출하고 각 전술 확률에 따라 표본을 추출해 경기 운영을 다양화한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-04 |
| [ArturSkowronski/kNES](https://github.com/ArturSkowronski/kNES) | 35 | 4 | Educational implementation of NES emulator in Kotlin, based on Java vNES emulator | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [IzumiSatoshi/vox-arcana](https://github.com/IzumiSatoshi/vox-arcana) | 10 | 2 | Voice-cast magic arena game. Speak or type incantations, powered by Jev, with local interpretation options. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [milanboers/jev-plays-pokemon](https://github.com/milanboers/jev-plays-pokemon) | 5 | 3 | RAM과 타일맵으로 추출한 게임 상태를 텍스트로 읽고 TypeSafe Jev의 판단을 거쳐 Game Boy 에뮬레이터(PyBoy)로 포켓몬스터 레드를 자동 플레이하는 자율 에이전트다.<br>대화와 맵 정보로 구성된 텍스트 스냅샷을 기반으로 현재 턴의 상위 목표(Choice)와 각 버튼 입력/이동이 최적인지 여부(Noul 예/아니오)를 판단시킨다.<br>비전 모델이나 대화 기록 없이 텍스트 스냅샷과 자체 단기 메모리 주입으로 동작하며, Jev의 결정을 A* 경로 탐색과 결정론적 안전 규칙으로 보정해 실행한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [jammaru/jev-lab](https://github.com/jammaru/jev-lab) | 8 | 1 | 100 AI NPCs live in a tiny town. Jev chooses the next action; the world writes the story. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-15 |
| [wondertwins/jev-benchmark](https://github.com/wondertwins/jev-benchmark) | 8 | 1 | Benchmarks and a playground for TypeSafe's Jev (System One) model: chess, and who-is-the-player-talking-to for speech-to-text game NPCs | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-16 |
| [gbesse/unity-jev-behavior](https://github.com/gbesse/unity-jev-behavior) | 1 | 0 | Unity Behavior 그래프에서 게이트웨이를 거쳐 Jev의 판단을 비동기로 받아 처리할 수 있게 해 주는 액션 노드 확장 패키지다.<br>예시 구현인 서포트 팩 기준으로 지원 티켓 데이터를 입력받아 사전에 정의된 유한한 선택지 가운데 어떤 결과에 해당하는지 판단하게 한다.<br>API 키를 Node.js 게이트웨이에 숨기고, 평가 도중 게임 상태가 바뀌면 Revision을 올려 뒤늦게 도착한 응답을 기각할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-05 |
| [enoyola/jev-grand-prix](https://github.com/enoyola/jev-grand-prix) | 7 | 0 | An F1 racing game where TypeSafe's Jev picks the racing line and the pedals, and learns each corner's limit between laps | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [joshlarsen/jev-t-rex-runner](https://github.com/joshlarsen/jev-t-rex-runner) | 7 | 4 | Chrome dino game played by Typesafe AI Jev model | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [dperezcabrera/ai-chess-lab](https://github.com/dperezcabrera/ai-chess-lab) | 4 | 1 | 브라우저에서 사용자와 LLM 및 Jev 모델이 체스 대국과 토너먼트를 진행하고 Stockfish로 기보를 분석하는 웹 애플리케이션이다.<br>체스 보드의 현재 상태에서 둘 수 있는 규칙상 유효한 수 목록을 선택지로 넘겨 다음에 둘 최선의 한 수를 고르게 한다.<br>선택지 제한 255개 안에 체스의 최대 합법 수 218개가 완전히 들어가므로 규칙 위반 없이 단일 API 호출로 다음 수를 결정한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [jevplay-games/jev-factorio-agent](https://github.com/jevplay-games/jev-factorio-agent) | 4 | 0 | 팩토리오 게임에서 목표 설정과 행동 선택을 Jev에게 맡기고 게임 규칙과 조작은 코드로 처리하는 에이전트 프로젝트다.<br>게임 스냅샷을 바탕으로 상위 목표와 다음 행동을 선택하거나 현재 상태가 막혔는지 판단하도록 질문한다.<br>결정론적 코드가 후보 행동을 걸러낸 뒤 신뢰도 관문을 거쳐 조작을 실행하며, 모의 루프와 RCON 연동을 모두 지원한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-26 |
| [kgaspard/jev-factorio](https://github.com/kgaspard/jev-factorio) | 4 | 0 | 스크린샷만 보고 마우스와 키보드를 조작해 팩토리오에서 빨간 과학 팩 10개를 제작하도록 만든 게임 에이전트 프로젝트다.<br>매 틱마다 화면 스크린샷을 분석해 다음에 수행할 조작이나 정책에 따른 행동을 선택한다.<br>윈도우 32 API로 직접 입력을 제어하며 매 실행마다 결정 내역과 스크린샷 및 영상을 기록하도록 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-15 |
| [ably-labs/jev-pong](https://github.com/ably-labs/jev-pong) | 1 | 3 | 모델의 판단 속도에 맞춰 공이 한 칸씩 움직이는 Pong 게임으로, Jev와 기존 LLM의 의사결정 지연 시간을 비교하는 데모다.<br>실시간 게임 상태를 입력받아 패들을 움직이기 위한 행동 선택지를 typed choice로 판단시킨다.<br>언어 생성 없이 typed choice만 반환하는 Jev의 빠른 응답 속도(약 220ms)를 시각화했으며, Ably 채널로 에이전트와 플레이어를 직접 연결했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-16 |
| [davidpobi/JevTown](https://github.com/davidpobi/JevTown) | 1 | 0 | JevTown은 타입세이프 Jev 모델이 게임 속 합법적인 전략 계획을 선택하고 타입스크립트 엔진이 규칙과 결과를 처리하도록 만든 인터랙티브 게임 모음이다.<br>게임 엔진이 현재 상태에 맞춰 생성한 유효한 이동 및 행동 계획 목록 중 어떤 전략을 취할지 선택하도록 묻는다.<br>모델이 직접 좌표나 승패를 조작하지 못하도록 유효한 선택지 집합 안에서만 고르게 제한하고 이동과 충돌 처리는 결정론적 엔진에 맡겼다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-02 |
| [FueRobertHer/cast-guidance](https://github.com/FueRobertHer/cast-guidance) | 1 | 0 | 모바일 환경을 중심으로 동작하며 캐릭터 시트와 세션 진행을 지원하는 오프라인 우선 D&amp;D 5e 웹 앱이다.<br>특성 본문이 추가 행동이나 회복 같은 특정 메커니즘을 뜻하는지, 2014년과 2024년 규칙 문구가 같은지 등을 예/아니오로 묻는다.<br>정규식 기반 텍스트 파서 결과를 Jev 응답과 대조해 오프라인 감사 예산으로 관리하고 본문 해시로 결과를 캐싱한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [xtolol/Porygon-Jev](https://github.com/xtolol/Porygon-Jev) | 1 | 0 | 포켓몬 쇼다운 턴제 배틀에서 TypeSafe Jev를 플레이어의 행동 결정 정책으로 시험해보는 파이썬 실험 프로젝트다.<br>배틀 상태 스냅샷을 기반으로 현재 턴에서 선택 가능한 공격 기술과 포켓몬 교체 후보 중 최선의 행동을 choice 형태로 고르게 한다.<br>실시간 배틀 정보를 불변 스냅샷으로 가공해 API에 넘기며, 호출 실패 시 휴리스틱 등으로 전환하는 폴백 체계와 결정 텔레메트리를 갖췄다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-11 |
| [zhubowen-bot/Tianji-Arbiter](https://github.com/zhubowen-bot/Tianji-Arbiter) | 1 | 0 | 사주명리와 동양 철학 개념을 바탕으로 사용자의 고민이나 선택지에 확정적인 결론을 내려주는 오락용 운세 웹 서비스다.<br>질문에 대한 가부 확률(noul), 여러 대안 중 최선의 선택지(choice), 길흉 수준과 기운 점수(score)를 판단하게 한다.<br>텍스트 생성을 배제하고 판단 값만 받아 로컬 템플릿과 결합하며, 24시간 해시 캐시와 로컬 규칙 폴백으로 안정성을 확보했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-12 |
| [atarikcaliskan/jevball](https://github.com/atarikcaliskan/jevball) | 6 | 1 | 22 Jev models, one ball: a 3D football match where every player is its own Jev (TypeSafe AI System One) decision. Watch, or take over the number 9. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [yzxoi/RSI-Jev-Slay-the-Spire-2](https://github.com/yzxoi/RSI-Jev-Slay-the-Spire-2) | 3 | 1 | 슬레이 더 스파이어 2 게임에서 비용이 저렴한 Jev 모델과 고비용 모델을 결합해 승률을 높이려는 에이전트 실험 리포다.<br>게임 내 카드 선택, 경로 결정, 보상 수령, 상점 이용, 포션 사용 등의 후보 행동 중 최적안을 고르는 choice 판단을 요청한다.<br>결정론적 규칙 계산과 저비용 Jev 결정을 기본으로 두고 고난도 상황만 상위 모델에 위임하는 다층 구조를 실험한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [faelion/BehaviorLLM](https://github.com/faelion/BehaviorLLM) | 5 | 0 | Open-source Unity package for local LLM-driven NPC and game-system decisions, with configurable actions and playable samples. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-20 |
| [vtrivedy/jev-plays-games](https://github.com/vtrivedy/jev-plays-games) | 5 | 1 | Chess, Connect Four, and a decision model. Play Jev or watch Jev play itself. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [AKKI0511/living-matter](https://github.com/AKKI0511/living-matter) | 2 | 0 | 플레이어의 이동에 맞춰 512개 물질이 발판과 다리를 형성하는 3D 브라우저 인터랙티브 아트 게임이다.<br>실시간 플레이어의 움직임을 바탕으로 지형 물질이 어떻게 길을 만들고 반응할지 판단하게 한다.<br>API 키가 없어도 규칙 기반 프리뷰로 실행할 수 있고, Jev 연동 시 세션 감사 기록과 재생 기능을 지원한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-06 |
| [AlungranPJ/spider-crawler-extension](https://github.com/AlungranPJ/spider-crawler-extension) | 2 | 1 | 웹페이지에서 역운동학으로 움직이는 거미나 문어 캐릭터가 사용자가 찾는 링크를 수집하고 나머지는 감싸 가려 주는 브라우저 확장 프로그램이다.<br>화면에 보이는 링크의 텍스트와 주소가 사용자가 찾는 대상과 일치하는지를 noul(예/아니오 확률)로 한 번에 묶어서 묻는다.<br>외부 라이브러리나 빌드 과정 없이 순수 Manifest V3 캔버스로 다리 애니메이션을 구현했고, 키가 없으면 키워드 검색으로 대체한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-09 |
| [AlvianEka/godot-jev](https://github.com/AlvianEka/godot-jev) | 2 | 0 | TypeSafe Jev System One HTTP API를 연동해 게임 상태를 평가할 수 있게 돕는 Godot 4.7+ 전용 애드온이다.<br>플레이어 체력이나 적 수 같은 게임 상태 데이터를 바탕으로 최적의 전술 행동이나 예/아니오 판정을 묻는다.<br>노드가 씬 트리를 벗어나면 진행 중인 HTTP 요청을 자동 취소하는 scene-safe 기능과 엔진 내장 타입을 지원한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-23 |
| [saranatour1/agent-arena](https://github.com/saranatour1/agent-arena) | 1 | 0 | agents fighting | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-15 |
| [elsodev/durable-objects-mmorpg](https://github.com/elsodev/durable-objects-mmorpg) | 1 | 0 | A cozy multiplayer farming game set in the valley of Mossbrook, with light monster hunting and mining. Runs on Serverless Cloudflare Workers and Durable Objects, the client is PixiJS v8 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-08 |
| [weiziyoung/sanguoce](https://github.com/weiziyoung/sanguoce) | 1 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-14 |
| [ellistev/typesafe-minecraft-demo](https://github.com/ellistev/typesafe-minecraft-demo) | 3 | 2 | A Minecraft Java player controlled by TypeSafe AI, with live decisions, Canadian flag building, and a side-by-side dashboard. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [lmvdz/rpg-jev](https://github.com/lmvdz/rpg-jev) | 3 | 0 | A living-world RPG whose NPCs are decided by TypeSafe's Jev judge model; code owns rules, numbers and state. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-23 |
| [nickthompson480/typesafe-ai-playground](https://github.com/nickthompson480/typesafe-ai-playground) | 3 | 2 | Community TypeSafe AI playground: 110 use cases, games, dilemmas and model challenges, with editable prompts, A/B comparisons and a mobile-friendly UI. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-16 |
| [rythmn1111/doom-war](https://github.com/rythmn1111/doom-war) | 3 | 1 | Two System One models fight a real Doom deathmatch. Laya (322M, open weights, local MLX) vs Jev (TypeSafe hosted). Same state, same typed questions, same shield — only the model differs. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [ZRDONG/AGNES-Arena](https://github.com/ZRDONG/AGNES-Arena) | 1 | 0 | Pokémon Showdown 환경에서 AGH 기반 에이전트들이 턴제 대전을 치를 수 있도록 돕는 배틀 아레나 플랫폼이다.<br>현재 경기 관측 상태와 1~255개의 유효 행동 후보 설명을 바탕으로 추천 행동 후보를 choice로 판단하게 한다.<br>후보군 평가와 에이전트의 최종 행동 선택을 분리하여 Jev가 추천한 행동을 검증한 뒤 제출하도록 설계했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-27 |
| [AdityaVardhanY12/supreme-succotash](https://github.com/AdityaVardhanY12/supreme-succotash) | 0 | 0 | 외부 라이브러리 없이 순수 자바스크립트와 Node.js로 만든 턴제 브라우저 던전 탈출 게임이다.<br>이동 가능한 각 방향마다 플레이어를 잡기 위한 최선의 수인지 묻고 noul 확률을 받아 가장 높은 방향을 고른다.<br>외부 의존성이나 빌드 과정 없이 구현했고 사용자가 직접 입력한 API 키를 로컬 프록시 메모리에서만 안전하게 다룬다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-09 |
| [Agaka/coach-lol](https://github.com/Agaka/coach-lol) | 0 | 0 | 리그 오브 레전드 공식 로컬 클라이언트 API 데이터를 실시간으로 읽어 플레이어에게 음성으로 전략 조언을 제공하는 코칭 도구다.<br>실시간 게임 수치 데이터를 바탕으로 압박, 안전 플레이, 파밍, 귀환, 오브젝트 합류, 아군 지원 중 무엇을 할지 choice로 판단한다.<br>Riot 로컬 API만 읽어 음성 합성을 수행하며, Jev 판단의 신뢰도가 0.70 이상이고 최근 규칙과 중복되지 않을 때만 음성으로 안내한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-09 |
| [agk4444/sports-odds](https://github.com/agk4444/sports-odds) | 0 | 0 | ESPN 등에서 가져온 스포츠 경기 일정에 TypeSafe Jev의 승부 예측을 붙여 정적 웹사이트용 데이터를 매일 생성하는 자동화 도구다.<br>축구의 승·무·패나 일반 스포츠 경기의 승리 팀 선택지를 고르고 그에 따른 확률과 확신도를 판단하게 한다.<br>API 조회 실패나 모델 호출 실패 시 가짜 예측을 지어내지 않고 해당 경기를 건너뛰거나 기존 데이터를 유지하도록 설계했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [Anil567849/jev-dino-automation](https://github.com/Anil567849/jev-dino-automation) | 0 | 0 | Playwright로 구동하는 크롬 공룡 게임 환경에서 장애물을 회피하도록 돕는 자동 플레이 에이전트다.<br>공룡과 장애물의 기하학적 수직 위치 정보를 바탕으로 점프, 숙이기, 대기 중 어떤 동작을 취할지 판단한다.<br>판단 지연이나 신뢰도 저하에 대비해 규칙 기반 폴백 컨트롤러를 함께 구성했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-29 |
| [coredweller/MonsterJevActionalizer](https://github.com/coredweller/MonsterJevActionalizer) | 0 | 0 | D&amp;D 전투에서 몬스터 능력치와 조우 상황을 바탕으로 몬스터가 실행할 다음 턴 행동을 추천하는 도구다.<br>앱이 구성한 유효 행동 선택지 목록 가운데 이번 턴에 몬스터가 취할 최적의 행동 하나를 고르게 한다.<br>규칙에 맞는 후보 행동만 앱이 추려 Jev에 넘기며, 추천된 결과를 사용자가 직접 수정하거나 그대로 반영할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [DansiDanutz/PreFlop](https://github.com/DansiDanutz/PreFlop) | 0 | 0 | 포커 클럽에서 실시간으로 나오는 세 장의 플롭 카드 결과에 베팅할 수 있게 지원하는 베팅 플랫폼 스택이다.<br>README에 판단 지점 설명이 없다.<br>22,100개 플롭 조합의 배당 계산 엔진과 Ed25519 서명 기반 딜러 태블릿 앱을 포함해 전체 시스템을 갖추고 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-11 |
| [darieldatoon/langchain-chess](https://github.com/darieldatoon/langchain-chess) | 0 | 0 | LangChain 에이전트와 빠른 판단 모델을 결합해 웹이나 터미널에서 함께 체스를 둘 수 있도록 만든 체스 플레이어다.<br>현재 체스 국면에서 둘 수 있는 합법적인 수들의 점수를 매겨 즉시 착수할 만한 수인지 판단한다.<br>빠른 판단 모델의 점수가 충분히 높으면 대형 언어 모델 호출을 건너뛰고 즉시 착수해 지연과 비용을 줄인다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-14 |
| [drc/deep-bench](https://github.com/drc/deep-bench) | 0 | 0 | 이용자가 더 희귀한 NFL 선수를 제시할수록 긴 전진 거리를 얻어 필드골을 노리는 트리비아 게임이다.<br>로스터 DB에 없는 과거 선수나 유사한 이름의 정답 여부와 희귀도 등급을 판정하게 한다.<br>2002년 이후 데이터베이스를 먼저 확인하고 데이터 범위를 벗어난 답변만 jev-router로 판정하여 캐시에 저장한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-11 |
| [fanweiya/gomoku-jev](https://github.com/fanweiya/gomoku-jev) | 0 | 0 | Three.js 기반 3D 환경에서 사용자가 Jev 계열 모델과 맞붙는 오목 웹 게임이다.<br>휴리스틱 알고리즘이 뽑은 최대 10개의 전술 후보 착수점 중 가장 유리한 한 수를 choice로 고르게 한다.<br>API 요청이 실패하거나 8초를 넘기면 로컬 휴리스틱 추천 수로 자동 폴백해 게임 흐름을 유지한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [FlippRipp/WorldboxAI](https://github.com/FlippRipp/WorldboxAI) | 0 | 0 | Python 모듈로 게임 규칙을 강제하고 검증하며 서사를 진행하는 모듈형 텍스트 롤플레잉 게임 엔진이다.<br>플레이어 행동 판정, 수련 스킬 선택, 기본 경험치 지급, NPC 등장 및 이동 동기 판단을 맡긴다.<br>판단이 불확실하면 기존 LLM으로 넘어가며 불필요한 스킬 추출이나 NPC 생성 작업을 건너뛰도록 분기한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-17 |
| [florent-brosse/openjev-snake](https://github.com/florent-brosse/openjev-snake) | 0 | 0 | Databricks Apps 환경에서 사용자가 TypeSafe Jev 기반 AI 뱀들과 실시간으로 대전하는 스네이크 게임 데모다.<br>뱀의 주변 상황에 맞춰 후보 행동 중 하나를 고르고(choice), 승패 전망(score)과 사망 위험 확률(noul)을 함께 판단하게 한다.<br>거리 계산과 BFS 이동은 코드가 처리하고, 모델이 매긴 위험도가 0.6을 넘으면 강제로 안전 모드로 전환하도록 결합했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-04 |
| [fodfodfod2/CS193_final](https://github.com/fodfodfod2/CS193_final) | 0 | 0 | TypeSafe Jev 모델을 써서 덱 빌딩 게임 Balatro를 자동으로 플레이하는 프로그램이다.<br>현재 게임 상태에서 취할 수 있는 후보 액션 목록 중 어느 행동을 선택할지 묻는다.<br>커스텀 모드로 게임 상태를 덤프하고 BalatroBot으로 입력을 주입하며 1회 실행당 하나의 행동을 처리한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-29 |
| [Garmoska/judgement-model-demo](https://github.com/Garmoska/judgement-model-demo) | 0 | 0 | 세 가지 미로 환경에서 Jev 기반 에이전트, DeepSeek 단독 에이전트, A* 알고리즘의 탐색 성능과 비용을 비교하는 벤치마크 도구다.<br>현재 미로 관측 정보와 이동 규칙을 바탕으로 이번 단계에서 실행할 유효한 이동 행동을 선택지로 제시해 고르게 한다.<br>Jev가 매 단계 선택한 행동의 유효성이나 신뢰도가 기준치에 미치지 못할 때만 DeepSeek으로 호출을 넘겨 API 비용을 절감한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-26 |
| [gbesse/foundry-jev-encounter-director](https://github.com/gbesse/foundry-jev-encounter-director) | 0 | 0 | Foundry VTT 환경에서 장면에 배치된 토큰 후보 중 다음 인카운터 비트를 골라주는 모듈이다.<br>선택한 여러 Actor와 Token UUID 목록 가운데 어떤 대상을 다음 인카운터 비트로 삼을지 choice로 판단한다.<br>새 문서를 생성하거나 주사위를 굴리지 않고 미리보기 우선 방식으로 동작하며, 키 없이 시험 가능한 오프라인 픽스처를 포함한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-12 |
| [gkvoelkl/python-streamlit-jev-ant](https://github.com/gkvoelkl/python-streamlit-jev-ant) | 0 | 0 | 개미 여왕의 명령과 주변 상황에 따라 일개미들이 의사결정 모델로 다음 행동을 정하는 과정을 보여주는 Streamlit 기반 시뮬레이션 게임이다.<br>각 개미가 여왕의 명령과 현재 보드 상황 속에서 가능한 행동 목록 중 다음에 수행할 최선의 행동 하나를 선택한다.<br>긴 글을 생성하지 않고 행동 선택지와 확신도만 반환하는 의사결정 모델의 동작을 Streamlit 게임과 8단계 튜토리얼로 시각화했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-01 |
| [Gomerinho/scio](https://github.com/Gomerinho/scio) | 0 | 0 | 리그 오브 레전드 플레이어에게 챔피언 선택 보조와 인게임 정보 오버레이를 제공하는 로컬 데스크톱 프로그램이다.<br>README에 판단 지점 설명이 없다.<br>메모리 변조나 DLL 주입 없이 로컬 클라이언트 API와 화면 캡처 방식만 써서 뱅가드 규정을 준수한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-29 |
| [infoxicator/jev-pong](https://github.com/infoxicator/jev-pong) | 0 | 0 | 독립된 두 브라우저 에이전트가 퐁과 3D 탁구 경기를 치르도록 설계한 브라우저 게임이자 MCP 애플리케이션이다.<br>상대방이 공을 칠 때마다 수신 에이전트가 안전한 반격, 깊은 구석 찌르기, 짧은 드롭샷 중 어떤 샷을 칠지 선택하도록 묻는다.<br>물리 연산과 동기화를 서버에서 처리하면서 모델 응답 지연 시 로컬 기본 샷으로 대체하는 구조를 갖췄다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-18 |
| [Kepard/42hackathon](https://github.com/Kepard/42hackathon) | 0 | 1 | Holo4의 계획 수립과 Jev의 상태 검증을 결합해 마인크래프트에서 지옥문 진입까지 자율 스피드런을 수행하는 에이전트 시스템이다.<br>새로 갱신된 게임 상태와 후보 스킬들을 바탕으로 Holo4가 제안한 행동을 그대로 승인할지 아니면 재계획(__replan__)을 요청할지 choice로 선택한다.<br>시각적 추론 모델이 낸 전략을 Jev가 실시간 게임 상태로 재검증하고 Fabric 모드와 Baritone 라이브러리로 조작을 실행한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-09 |
| [legomaster188/aiciv](https://github.com/legomaster188/aiciv) | 0 | 0 | 마인크래프트 26.3 서버에서 다양한 인공지능 모델을 연동해 스스로 채광과 생존을 수행하는 가상 플레이어를 추가하는 패브릭 모드다.<br>채광, 아이템 제작, 식사, 몹 공격, 이동 등 봇의 현재 상황에 맞춰 생성된 행동 메뉴 선택지 중 하나를 고르게 한다.<br>클라이언트 모드 설치 없이 서버 단에서 구동되며 채광 시간과 도구 사용, 공격 대기 시간 등 인간 플레이어의 규칙을 동일하게 준수한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-10 |
| [lootsyn/blue-white-flag](https://github.com/lootsyn/blue-white-flag) | 0 | 0 | MuJoCo 4 기반 휴머노이드 로봇에게 텍스트나 음성으로 명령을 내려 청기백기 게임을 진행하는 인터랙티브 시뮬레이터다.<br>사용자 명령에서 청기와 백기의 동작을 choice 질문 두 개로 분류하고 명령 유효성을 noul 질문으로 판단한다.<br>말하는 도중 바뀐 번복 명령을 실시간으로 로봇 동작에 반영하며 jev 키가 없어도 내장 규칙 파서로 대체 실행할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-19 |
| [lucaAnza/Quiz_solver_jev_ai](https://github.com/lucaAnza/Quiz_solver_jev_ai) | 0 | 0 | 화면에서 지정한 영역을 캡처해 4지선다 퀴즈의 정답을 찾아주는 Tkinter 기반 파이썬 데스크톱 앱이다.<br>캡처한 퀴즈 이미지의 질문과 4개 보기를 바탕으로 위에서부터 몇 번째 선택지가 정답인지 choice 형태로 묻는다.<br>요청 직전마다 body.json 설정을 새로 읽어 앱을 다시 켜지 않고도 지시문이나 보기를 바꿀 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-08 |
| [moobshake-git/mahjong-ai](https://github.com/moobshake-git/mahjong-ai) | 0 | 1 | 싱가포르 규칙 마작에서 초보 플레이어가 실시간으로 버릴 패나 취할 액션을 추천받을 때 쓰는 턴 코칭 도구다.<br>규칙 엔진이 추려낸 합법적인 선택지 중에서 플레이어가 이번 턴에 어떤 수나 행동을 택해야 하는지 묻는다.<br>규칙 엔진이 유효한 수만 후보로 전달해 오작동을 막고, API 연결이 없어도 자체 순위 알고리즘으로 대체한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-11 |
| [oliver1us/typesafe-mario](https://github.com/oliver1us/typesafe-mario) | 0 | 0 | TypeSafe Jev 모델이나 오프라인 휴리스틱을 활용해 고전 슈퍼 마리오 브라더스 게임을 자동으로 플레이하는 실험용 컨트롤러다.<br>에뮬레이터 RAM에서 추출한 게임 상태 JSON을 바탕으로 다음에 실행할 조작 매크로를 선택하도록 요청한다.<br>화면 캡처 대신 메모리에서 파싱한 구조화된 데이터를 모델에 넘기며 프레임 단위로 안전을 보정하는 컨트롤러 가드를 지원한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-08 |
| [parkersatterfield/pong-ai-demo](https://github.com/parkersatterfield/pong-ai-demo) | 0 | 0 | 실시간 퐁 게임에서 사용자가 조작하는 패들에 맞서 의사결정 모델이 반대편 패들의 이동 목적지를 선택하게 만든 웹 데모다.<br>주어진 공 궤적의 예상 도달 지점이나 복귀 상황에 맞춰 패들 중심이 향할 최적의 Y 좌표를 후보군 중에서 선택하도록 묻는다.<br>궤적 예측을 모델이 스스로 풀지 못해 게임 엔진이 벽 반사를 계산한 interceptY를 넘겨주면 모델이 가장 가까운 목적지를 고르는 구조다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-09 |
| [patriziotomato/browser-sniper](https://github.com/patriziotomato/browser-sniper) | 0 | 0 | Three.js와 TypeScript로 개발한 브라우저 기반 1인칭 스나이퍼 결투 게임이다.<br>README에 판단 지점 설명이 없다.<br>Vite 프록시로 API 키 노출을 막았고 온라인 배포나 서버 미연결 시 로컬 AI가 대신 판단하도록 설계했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-01 |
| [petarnenov/race-lab](https://github.com/petarnenov/race-lab) | 0 | 0 | 웹 브라우저나 HTTP API로 즐길 수 있는 스네이크 게임 서버이자 인공지능 플레이어 구현체다.<br>매 틱마다 뱀과 먹이의 위치 정보를 바탕으로 상하좌우 중 어느 방향으로 이동할지 choice로 판단한다.<br>외부 라이브러리 없이 Node.js 표준 기능만 사용하며 지연 시간과 타임아웃 같은 의사결정 결과를 이벤트로 기록한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-28 |
| [puremapping/dexterous-hand-dist](https://github.com/puremapping/dexterous-hand-dist) | 0 | 1 | 카메라로 사람 손동작을 인식하고 백엔드 판단에 따라 로봇 손 시뮬레이터나 실기로 가위바위보를 수행하는 시스템이다.<br>상대의 대국 이력 요약을 바탕으로 다음 턴에 무엇을 낼지 choice로 묻고 이를 이기는 패를 결정한다.<br>Jev의 confidence가 0.55 미만일 때는 통계 기반 알고리즘으로 자동 폴백하도록 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-25 |
| [rjavedv/snake-ai](https://github.com/rjavedv/snake-ai) | 0 | 0 | 로컬 Ollama나 OpenRouter의 결정 모델로 스네이크 게임을 플레이하고 성능을 벤치마킹하는 파이썬 도구다.<br>역방향을 뺀 세 가지 이동 방향 선택지 중 게임판 상황에서 가장 적절한 다음 이동 방향을 고르도록 묻는다.<br>채팅 생성 대신 \`/v1/systemone\` 엔드포인트를 호출해 각 방향 선택지의 확률을 받아 가장 높은 값으로 이동을 결정한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-23 |
| [royharden/retro-rpg-character-creator](https://github.com/royharden/retro-rpg-character-creator) | 0 | 0 | 자유 텍스트나 분위기 카드로 영웅을 묘사하면 직업, 성향, 능력치가 담긴 고전풍 RPG 캐릭터 시트를 만들어 주는 웹 애플리케이션이다.<br>입력된 설명이 캐릭터 묘사인지 noul로 확인하고 고정된 목록에서 직업과 성향 축을 choice로 고르며 6가지 능력치 수준을 score로 판정한다.<br>열 가지 판정을 하나의 요청으로 묶어 처리하며 점수 환산과 능력치 계산은 타입스크립트 코드가 맡고 생성 모델은 배경 이야기 작성만 담당한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-28 |
| [santosh898/system-one-games](https://github.com/santosh898/system-one-games) | 0 | 0 | TypeSafe AI의 System One 판단 모델을 활용해 플레이어와 대결하거나 자율 주행을 시연하는 16비트 레트로 아케이드 웹 게임 모음집이다.<br>배틀쉽 게임에서 다음 포격 좌표를 고르거나 스네이크 게임에서 뱀이 이동할 다음 방향을 선택하도록 요청한다.<br>오프라인 환경에서도 동작할 수 있게 안전 휴리스틱 폴백 로직을 갖췄고 공용 클라이언트로 모델 엔드포인트를 관리한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-14 |
| [saturday-dinner-club/newera](https://github.com/saturday-dinner-club/newera) | 0 | 0 | newera는 캐릭터가 주변 상황을 관찰하고 독자적인 기억과 관계를 유지하며 행동을 선택하는 씬 기반 텍스트 롤플레잉 게임이다.<br>게임 속 캐릭터가 현재 장면에서 어떤 다음 행동이나 반응을 취할지 정해진 유한한 선택지 중에서 고르도록 질문한다.<br>의사결정 판단과 대사 생성을 별도 모델로 분리하며 Svelte 5와 SQLite 기반으로 한국어 프롬프트와 인터페이스를 제공한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-09 |
| [shihabalratul/Jev-chess](https://github.com/shihabalratul/Jev-chess) | 0 | 0 | 체스 엔진 없이 의사결정 모델 Jev와 시각 모델 Luna를 결합해 체스를 두는 크롬 확장 프로그램이자 리체스 봇이다.<br>공격이나 방어 의도, 상대방의 예상 응수, 후보 수 목록 가운데 가장 적절한 체스 수를 객관식 선택지로 묻는다.<br>chess.js로 규칙과 합법 수만 검증하고 수 선택 자체는 Jev의 다단계 선택과 블런더 재고 결정으로 진행한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-18 |
| [softmax-universe/polyworld-pudge-wars](https://github.com/softmax-universe/polyworld-pudge-wars) | 0 | 0 | 결정론적 32Hz 시뮬레이션 기반으로 브라우저와 네이티브에서 3대3 전투를 돌리는 퍼지 워 게임 엔진이다.<br>실시간 코치 시스템에서 플레이어의 시야 정보만을 바탕으로 상대의 예상 위치 확률과 행동 및 전략 조언을 판단한다.<br>Nim 언어로 작성된 고정소수점 물리 시뮬레이터 위에 BASIC 스크립트 기반 봇 정책과 롤백 넷코드를 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [tommyyzhao/mintie-mascot](https://github.com/tommyyzhao/mintie-mascot) | 0 | 0 | Three.js 기반 3D 슬라임 캐릭터가 사용자의 터치와 실시간 음성에 반응하며 대화하는 인터랙티브 컴패니언 프로젝트다.<br>매 순간 캐릭터가 취할 감정 표현, 시선 방향, 점프 여부, 발화 여부 같은 구체적인 행동을 구조화된 질문으로 판단한다.<br>대사 생성은 LLM에 맡기고 즉각적인 행동 결정은 System One 모델로 분리해 Three.js 모션과 음성 타이밍을 결합한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-24 |
| [wym-FDU/Video-Game-with-Jev-RSL](https://github.com/wym-FDU/Video-Game-with-Jev-RSL) | 0 | 0 | 지연 시간에 민감한 실시간 테트리스와 백개먼을 플레이하기 위해 Jev 구조의 빠른 의사결정 모델과 재귀 자가학습을 결합한 게임 프로젝트다.<br>테트리스 블록 배치나 백개먼 말 이동 같은 촉박한 게임 국면에서 어떤 수를 둘지 선택지 중 최선의 행동을 고르게 한다.<br>밀리초 단위로 답하는 경량 모델을 쓰면서 불확실하거나 시간이 넉넉할 때만 무거운 언어모델과 탐색을 부르도록 UCB 라우터를 결합했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-06 |
| [xiedada05/chat-with-link](https://github.com/xiedada05/chat-with-link) | 0 | 0 | OpenAI 규격 대화 요청을 받아 젤다의 전설 주인공 링크의 기합 소리로 변환해 돌려주는 Go 언어 게이트웨이다.<br>직전 대화 내용을 바탕으로 정해진 기준 목록(hyah, hup, hmm 등) 가운데 링크가 낼 소리 키 하나를 choice로 고르게 한다.<br>모델이 자유 문장을 생성하는 대신 닫힌 선택지만 고르고 게이트웨이가 사전 매핑으로 텍스트를 출력해 환각을 방지한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-16 |
| [Xingmakesense/dsh-gomoku](https://github.com/Xingmakesense/dsh-gomoku) | 0 | 0 | DeepSeek Harness의 사이드바에서 대형 언어 모델과 오목을 둘 수 있게 해주는 확장 플러그인이다.<br>오목 판면 상황과 플레이어 프롬프트를 바탕으로 다음 착수 위치를 choice 형태로 판단하도록 요청한다.<br>탐색 알고리즘이나 휴리스틱 가지치기 없이 순수 LLM 추론으로 착수하며, 실패 시 생각 강도를 낮춰 재시도한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-20 |
| [xshubhamg/battle-arena](https://github.com/xshubhamg/battle-arena) | 0 | 0 | 애니메이션, 만화, 방송 캐릭터 둘을 골라 가상 대결 승패를 겨루는 웹 기반 1대1 아레나 애플리케이션이다.<br>어느 캐릭터가 승리하는지 선택하고 힘·속도 등 6가지 능력치별 우열 등급과 접전 여부를 확률로 판단하게 한다.<br>텍스트 설명문 없이 Jev의 정형 판단값과 자체 계산한 우위 점수로 게이지와 배지 같은 시각 지표를 화면에 그린다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-28 |
| [0x440-1me/laya-unity](https://github.com/0x440-1me/laya-unity) | 1 | 0 | 유니티 환경에서 로컬 서버나 TypeSafe 엔드포인트와 통신해 게임 AI의 정형화된 판단을 받아오는 클라이언트 SDK다.<br>체력과 거리 등 게임 상태를 전달하고 NPC의 행동 선택지, 상황 위험도 등급, 도주 여부를 choice, score, noul로 묻는다.<br>가중치나 ONNX 런타임을 내장하지 않고 통신 계층에 집중한 형태이며 임의의 텍스트 대신 미리 정의된 선택지만 반환받도록 설계했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-12 |
| [gbesse/jev-playtest-lab](https://github.com/gbesse/jev-playtest-lab) | 1 | 0 | 게임 엔진에서 전달받은 유효 행동 목록을 Jev로 평가하고 판단 과정을 다시 재생해 검증할 수 있게 돕는 도구다.<br>현재 게임 상태와 목표에 맞춰 규칙상 허용된 행동 후보들 중 어떤 선택지가 가장 적합한지 순위를 매기도록 요청한다.<br>Jev가 게임을 직접 조작하지 않고, 상태 변경 번호와 안전 임계값을 대조해 엔진이 최종 실행 여부를 결정하도록 격리했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [gbesse/jev-rankroom](https://github.com/gbesse/jev-rankroom) | 1 | 0 | 디스코드 액티비티 환경에서 플레이어들이 선택지의 순위를 예측하고 점수를 겨루는 소셜 판정 게임이다.<br>방에서 제공한 2~8개의 유한한 선택지 중에서 제시된 기준에 부합하는 결과를 판정하게 한다.<br>새로운 선택지 생성을 막고 정해진 후보 안에서만 모델이 평가하며 점수 계산과 동점 처리는 코드가 결정론적으로 처리한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [igrejaborabora/lus222-jev-challenge](https://github.com/igrejaborabora/lus222-jev-challenge) | 1 | 0 | Vercel AI Gateway로 JEV 모델을 호출해 항공기 비행 시뮬레이터에서 실시간 자율 조종 결정을 내리는 인터랙티브 데모다.<br>비행 경로와 주변 위험 요소를 보고 7가지 후보 중 택할 회피 기동, 엔진 출력, 우선 위협, 상황 긴급도와 안전 한계 이탈 여부를 병렬로 판단한다.<br>3D 화면 대신 정형화된 비행 데이터만 주기적으로 전달받으며, 모델의 판단 확신도가 낮으면 결정권이 규칙 기반 감독자나 사람 조종사에게 넘어간다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-10-21 |
| [Muurrphy/bipu](https://github.com/Muurrphy/bipu) | 1 | 0 | 텔레그램 메시지나 상호작용 신호에 맞춰 SO-101 로봇 팔이 감정 궤적과 소리로 반응하게 만드는 반려 로봇 프로젝트다.<br>수신된 메시지와 대기 시간 같은 규칙을 바탕으로 준비된 동작 중 어떤 반응을 취할지 Jev가 선택한다.<br>물리 로봇 없이도 로컬 미리보기와 궤적 검증이 가능하며 8가지 표현 동작 데이터를 포함하지만 오디오 파일은 직접 준비해야 한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-10 |
| [neovibrant/BOOLS](https://github.com/neovibrant/BOOLS) | 1 | 0 | 선택형 판단 모델의 빠른 응답 속도를 활용해 실시간으로 패들을 움직이고 배경음악을 작곡하는 벽돌 깨기 게임이다.<br>공이 패들 라인과 맞닿을 구역을 8개 선택지 중에서 고르게 하고, 실시간 음악 작곡에 쓸 각 음표를 판단하게 묻는다.<br>빌드 과정이나 백엔드 서버 없이 단일 HTML 파일로 동작하며, 공의 움직임 예측을 게임 로직이 아닌 모델 판단에 전적으로 맡긴다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-28 |
| [Pablositoo/dernier-abri](https://github.com/Pablositoo/dernier-abri) | 1 | 0 | 어두운 밤에 나타난 실루엣의 행동 묘사를 바탕으로 좀비인지 생존자인지 판별해 사격 여부를 결정하는 3D 방어 브라우저 게임이다.<br>실루엣의 외형과 경고에 반응한 행동 설명을 입력받아 대상이 좀비인지 또는 생존자인지 여부를 확률로 묻는다.<br>모델이 직접 사격을 결정하지 않고 베이지안 융합과 순차 검정을 거쳐 결정론적 규칙으로 발사 여부를 통제한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [PanikParty/System1Doom](https://github.com/PanikParty/System1Doom) | 1 | 0 | 텍스트 기반 System One 모델이 ViZDoom 환경에서 둠 게임을 플레이하도록 지원하는 테스트 하네스다.<br>게임 엔진 상태를 바탕으로 현재 가능한 행동 목록 중에서 취해야 할 전술과 공격 대상을 선택하도록 묻는다.<br>기하학적 계산은 코드가 처리하고 전술적 판단만 모델에 맡기며 결정론적 컨트롤러가 이를 키 입력으로 변환한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-14 |
| [pinebit/jev-tetris](https://github.com/pinebit/jev-tetris) | 1 | 0 | TypeSafe의 Jev 모델이 매 턴마다 스스로 최적의 블록 배치를 골라 진행하는 테트리스 웹 데모다.<br>현재 보드 상태에서 가능한 블록 배치 후보 중 lines_cleared, new_holes 등 지표를 비교해 어떤 착수가 가장 유리한지 choice 호출로 고르게 한다.<br>별도의 휴리스틱 채점식 없이 모델이 보드 지표 간 상충 관계를 직접 저울질하며, 호출마다 지연 시간과 비용을 실시간 집계해 화면에 보여준다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [pochang6/jev-buzzword-rush](https://github.com/pochang6/jev-buzzword-rush) | 1 | 0 | 사용자가 입력한 IT 용어를 실시간으로 분류하고 반응해 Jev 모델의 속도와 저렴한 비용을 체감하도록 만든 웹 게임이다.<br>입력 단어의 IT 분야, 현역 기술 정도, 학습 비용, 마니아 취향 여부, 특정 기술 상식과의 일치 여부를 choice, score, noul로 한 번에 질문한다.<br>텍스트를 생성하는 LLM 없이 단일 요청에 5가지 판단을 묶어 처리하고 점수 계산과 고정 대사 선택은 자바스크립트 코드로 해결한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-01 |
| [Sarthak8696/jev-valley](https://github.com/Sarthak8696/jev-valley) | 1 | 0 | 가상 계곡 시뮬레이션 안에서 토끼, 사슴, 늑대의 다음 행동을 모델 API로 실시간 결정하고 웹 브라우저에서 관찰하는 3D 시뮬레이터다.<br>매 시간 동물마다 다음 행동(Choice)을 고르고 먹잇감의 취약도나 추격 강도 같은 점수(Score)와 예/아니오(Noul) 질문을 던져 판단한다.<br>사전 작성된 스크립트 없이 모델 판단으로만 동물이 움직이며 오프라인 모드 없이 Jev API 호출 로그와 리플레이를 저장해 다시 볼 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-24 |
| [SolvAI/Jevrunner](https://github.com/SolvAI/Jevrunner) | 1 | 0 | 로컬 장비에서 돌아가는 경량 모델이 장애물을 피해 달리는 과정을 실시간으로 확인하는 무한 러너 게임이다.<br>매 장애물 열마다 모델이 이동할 차선과 점프나 슬라이드 같은 동작을 선택지로 제시해 판단하도록 묻는다.<br>텍스트를 생성하지 않고 단일 순전파로 선택지 확률을 뽑아 약 100ms 지연 시간으로 실시간 게임 루프를 제어한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-17 |
| [vijayprasath99/jev-pilot](https://github.com/vijayprasath99/jev-pilot) | 1 | 0 | 실시간 2D 주행 게임 환경에서 결정 모델의 조향 판단과 응답 지연 시간을 시험하는 벤치마크 도구다.<br>차선별 장애물 거리와 위험도를 바탕으로 좌측 이동, 유지, 우측 이동 중 가장 안전한 조향 행동을 고르게 한다.<br>빌드 도구 없이 순수 ES6와 Express로 구현했으며 게임 화면 옆에 지연 시간과 신뢰도 대시보드를 실시간으로 보여준다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-22 |
| [Wachu2005/jev-alchemy](https://github.com/Wachu2005/jev-alchemy) | 1 | 0 | 사용자가 입력한 임의의 단어로 물질과 생명체를 만들고 물리 법칙을 구성해 시뮬레이션하는 떨어지는 모래 샌드박스 게임이다.<br>물질의 이동 형태, 두 물질이 닿았을 때의 상호작용 결과, 생명체 간의 반응 행동, 폭발 크기 등을 객관식 질문과 확률로 판단한다.<br>하드코딩된 규칙 없이 닫힌 질문 수백 개로 구성된 Jev의 판단 확률을 물리 법칙과 상호작용 행렬로 직접 사용한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-29 |
| [wnoronha/systemone-racer](https://github.com/wnoronha/systemone-racer) | 1 | 0 | 동일한 장애물 환경에서 Jev, OpenAI, 로컬 온디바이스 모델의 실시간 차선 선택 결정을 브라우저상에서 비교하는 3레인 레이싱 데모다.<br>도로 상태와 장애물 정보를 바탕으로 3개 차선 중 주행에 적합한 경로를 선택하는 lane_choice 질문을 choice 형식으로 묻는다.<br>브라우저에서 Promise.allSettled로 세 공급자에게 같은 상태를 병렬 요청하며, Jev의 CORS 문제를 해결하기 위해 로컬 파이썬 프록시를 둔다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-13 |
| [YichenBC/jev-charactor](https://github.com/YichenBC/jev-charactor) | 1 | 0 | 게임 개발자가 자율형 NPC와 AI 마을을 만들 때 쓰는 타입스크립트 기반 캐릭터 SDK다.<br>캐릭터의 욕구와 기억을 바탕으로 실행 가능한 행동 목록과 대화 의도 중 무엇을 택할지 묻는다.<br>자유 텍스트 생성 없이 모델이 의도를 고르면 프로그램이 허용된 사실과 대사 템플릿을 조합해 대화를 구성한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [GabrielBigardi/TibiaJevBot](https://github.com/GabrielBigardi/TibiaJevBot) | 2 | 0 | An autonomous game-playing decision engine for Tibia (Open Tibia / OTServ) powered by TypeSafe AI's Jev System One model. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [jaibhasin/jev-flappy-bird](https://github.com/jaibhasin/jev-flappy-bird) | 2 | 0 | Jev and GPT-6 Luna race through the Flappy Bird Game | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [phureewat29/jev-got](https://github.com/phureewat29/jev-got) | 2 | 1 | Jev (TypeSafe AI) PoC through Game of Thrones | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [shantanugoel/jev-games](https://github.com/shantanugoel/jev-games) | 2 | 0 | Visual Jev lab for multiple games and emulator platforms | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [siroccomask/snake-jev](https://github.com/siroccomask/snake-jev) | 2 | 1 | Snake controlled by parallel Jev assessments, with one API call per game tick. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [Dunni3/lil_guy_machine](https://github.com/Dunni3/lil_guy_machine) | 1 | 0 | 언어 모델이 언제 먹고 잘지 같은 방 안 캐릭터의 행동을 직접 결정하는 시뮬레이션 프로젝트다.<br>캐릭터의 욕구와 기억을 바탕으로 식사나 수면, 예술품 제작 등 다음에 수행할 행동을 선택지로 묻는다.<br>Kotlin과 libGDX로 데스크톱과 안드로이드 TV 환경을 지원하며 장기 기억과 자아 모델을 SQLite에 기록한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-18 |
| [scd13150/jev-field-notes](https://github.com/scd13150/jev-field-notes) | 1 | 0 | Applications, measurements and boundary analysis built on TypeSafe Jev (System One): a Jev-driven fighting game, emotion-controlled TTS, and a capability-ceiling probe | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [arnabdeypolimi/jev_hack](https://github.com/arnabdeypolimi/jev_hack) | 0 | 0 | Push·Cube: race TypeSafe's Jev decision model to push a spinning block onto a goal in the fewest pushes. Watch it decide (System 1) and simulate futures when unsure (System 2). pymunk physics, Three.js, FastAPI. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-10 |
| [clement10601/ZeWorld](https://github.com/clement10601/ZeWorld) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-31 |
| [dmllpj46-ship-it/pingpong-game](https://github.com/dmllpj46-ship-it/pingpong-game) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-17 |
| [hugobsan/rpg](https://github.com/hugobsan/rpg) | 0 | 0 | Solo tabletop RPG run by AI agents, with long-term memory in pgvector so long campaigns stop forgetting. Next.js, OpenRouter. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-08 |
| [Maeyanie/RumourEngine](https://github.com/Maeyanie/RumourEngine) | 0 | 1 | Group-level rumour mills for SkyrimNet: rumours spread between groups of NPCs, seeded from their memories | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-27 |
| [mhmdrizki803-boop/calibration-cup](https://github.com/mhmdrizki803-boop/calibration-cup) | 0 | 0 | Decision models bet on a scenario with probabilities, you referee, Brier score keeps score | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-05 |
| [misty-step/double-take](https://github.com/misty-step/double-take) | 0 | 0 | One sentence, two readings. A double-meaning party game where the weaker reading wins. Built on Parlor. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-19 |
| [mprpic/letsplay2048](https://github.com/mprpic/letsplay2048) | 0 | 0 | Every game played on letsplay2048.lol | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [myakinkii/claywork](https://github.com/myakinkii/claywork) | 0 | 0 | Because clay is mud | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-03 |
| [nicolas-found42/nba-warehouse](https://github.com/nicolas-found42/nba-warehouse) | 0 | 0 | Locally built NBA/BAA/ABA DuckDB warehouse: games since 1946, boxes, play-by-play, shots, draft, awards, rosters, referees, betting links. Code and docs only. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") [🆕](../README.md#legend "최근 7일 안에 처음 발견했습니다") | 2026-11-28 |
| [Pawnnwap/jev](https://github.com/Pawnnwap/jev) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-09 |
| [pmatos/victorious](https://github.com/pmatos/victorious) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-26 |
| [Pukujan/ares](https://github.com/Pukujan/ares) | 0 | 0 | ARES: a girls-only action RPG demo game (Godot 4 + a web build), formerly games/ares in Pukujan/swarm-studio | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-16 |
| [rekty/decision-jury](https://github.com/rekty/decision-jury) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-13 |
| [ryohryp/crownless](https://github.com/ryohryp/crownless) | 0 | 0 | Location-based medieval fantasy action hack-and-slash RPG | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-29 |
| [Samuts-Nazar/harness](https://github.com/Samuts-Nazar/harness) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-11 |
| [starbudweiser/sKYCRASH](https://github.com/starbudweiser/sKYCRASH) | 0 | 0 | Crash log analyzer for Skyrim Special Edition on Mac (CrossOver / Whisky). | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-26 |
| [tomdacatto/pollinations-dilemma-arena](https://github.com/tomdacatto/pollinations-dilemma-arena) | 0 | 0 | Decision models and text models play the iterated prisoner's dilemma against each other. Paid with your own Pollen. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-11-12 |
| [darthblanc/tictacjev](https://github.com/darthblanc/tictacjev) | 1 | 0 | A tic-tac-toe app where one player is Jev, TypeSafe AI's System One Model with live confidence scores and probabilities. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-23 |
| [dazreil/jev-npc-interaction-prototype](https://github.com/dazreil/jev-npc-interaction-prototype) | 1 | 0 | Browser-based NPC interaction prototype using authored dialogue and TypeSafe Jev action selection | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [Eliot5566/jev-arena](https://github.com/Eliot5566/jev-arena) | 1 | 0 | Write a fighter in plain English. Jev pilots it in real time. PR-driven ladder, swappable brains. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [het2576/jev-wordle](https://github.com/het2576/jev-wordle) | 1 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-26 |
| [iammusham/jev-snake](https://github.com/iammusham/jev-snake) | 1 | 0 | An experimental Snake environment where the game engine owns deterministic rules and TypeSafe AI's Jev makes the movement decision from structured state on every tick. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [JackZH26/Jev-Live](https://github.com/JackZH26/Jev-Live) | 1 | 0 | Open-source Windows studio for Steam games: local AI host, editable avatars/chat, manual or JEV-assisted play, YouTube/Twitch OAuth and OBS streaming to YouTube/Twitch/X. Five-language UI; developer preview. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [JanDalhuysen/jev-clash-royale-test](https://github.com/JanDalhuysen/jev-clash-royale-test) | 1 | 1 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-19 |
| [KyleKreuter/jev2048](https://github.com/KyleKreuter/jev2048) | 1 | 0 | Let Jev (TypeSafeAI) solve 2048 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [MachineLearning-Nerd/jev-tetris](https://github.com/MachineLearning-Nerd/jev-tetris) | 1 | 0 | A visual TypeSafe demo where Jev chooses verified Tetris placements. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-17 |
| [ojusave/beat-jev](https://github.com/ojusave/beat-jev) | 1 | 1 | A penalty shootout powered by Render Workflows, TypeSafe Jev, and Render Postgres. Python and TypeScript examples. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-13 |
| [phyous/tsai-civ2](https://github.com/phyous/tsai-civ2) | 1 | 2 | TypeSafe Jev plays original Civilization II in a browser, with live action probabilities. Experimental full-game harness. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [silicon-sbt/pkmn-brain](https://github.com/silicon-sbt/pkmn-brain) | 1 | 0 | 宝可梦外置大脑：Showdown 实时决策面板（代码算事实、小模型做判断）+ 决策日志与自检 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-03 |
| [tbrought/honeytongue](https://github.com/tbrought/honeytongue) | 1 | 0 | Characters players can actually argue with: a persuasion mechanic for JavaScript games where players type or speak to NPCs. Powered by Jev. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-25 |
| [thanhauco/jev-3d-game-engine](https://github.com/thanhauco/jev-3d-game-engine) | 1 | 1 | Three.js 3D game engine where NPCs make decisions with Jev (TypeSafe AI's System One model) | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-01 |
| [0rgan1co/arena-buscaminas](https://github.com/0rgan1co/arena-buscaminas) | 0 | 0 | 지뢰찾기 게임에서 TypeSafe Jev와 OpenRouter의 여러 LLM이 펼치는 플레이 성능과 비용을 비교하는 브라우저 기반 벤치마크 도구다.<br>논리적 확정 타일이 없어 위험을 감수해야 할 때 후보 칸 중 가장 안전한 위치를 choice로 고르게 한다.<br>확정 규칙은 일반 코드가 연산하고 위험 찍기 상황에서만 Jev를 호출하며, 별도 빌드 없이 index.html 한 장으로 구동된다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [alexandreroman/jong](https://github.com/alexandreroman/jong) | 0 | 0 | 브라우저에서 TypeSafe AI의 Jev 모델을 상대로 즐길 수 있는 퐁(Pong) 게임이다.<br>공이 도달할 10개 세로 구역 중 하나(target)와 공을 되받아칠 방향(aim)을 choice로 묻는다.<br>빌드 도구나 외부 프레임워크 없이 순수 캔버스로 구동하며 CORS 제약을 풀기 위한 작은 로컬 프록시만 둔다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-22 |
| [Anxiety471/Adaptive-Hostiles](https://github.com/Anxiety471/Adaptive-Hostiles) | 0 | 0 | 림월드에서 적대적 습격대 구성과 엘리트 폰의 전술적 이동 결정을 Jev로 제어하려는 모드 프로젝트다.<br>정착지 상태에 맞는 습격 규모와 방식, 그리고 엘리트 폰이 이동할 유효 좌표와 공격 대상 및 전술 자세를 고른다.<br>게임 엔진이 계산한 이동 가능 셀 후보군 중에서만 좌표를 선택하며 네트워크 실패 시 기본 로직으로 대체한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-28 |
| [arndth/tetrisarena](https://github.com/arndth/tetrisarena) | 0 | 0 | 테트리스에서 Jev, LLM, 테이블 모델, 휴리스틱 알고리즘의 플레이 성능과 비용을 같은 블록 조건으로 실시간 비교하는 벤치마크 도구다.<br>보드 상태와 합법적인 착수 후보 목록을 바탕으로 이번 블록을 어디에 내려놓을지 가장 좋은 위치 하나를 선택하도록 묻는다.<br>모든 모델에 동일한 후보군을 제공하고 호출 오류 시 휴리스틱 수로 대체해 게임이 멈추지 않게 설계했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-26 |
| [blakeandrewwood/jev-goal-reflex](https://github.com/blakeandrewwood/jev-goal-reflex) | 0 | 0 | 자연어 명령으로 3D 공간의 박스를 제어할 때 LLM의 단계별 계획에 따라 Jev가 실시간 이동·회전·점프 동작을 결정하는 시스템입니다.<br>각 동작 단계에서 실제로 이동, 회전, 점프를 수행할지 여부와 이동 방향을 실시간으로 판단시킵니다.<br>느린 LLM 계획(System 2)과 빠른 Jev 반사 제어(System 1)를 분리하고, 속도 제한과 물리 계산은 TypeScript 코드로 통제합니다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [Dasge97/the-village](https://github.com/Dasge97/the-village) | 0 | 0 | 픽셀 아트 마을 주민들의 일상 행동과 의사 결정을 모델로 시뮬레이션해 브라우저로 지켜보는 웹 게임이다.<br>성인 주민이 다음 2시간 동안 수행할 행동 목록과 마을 의회의 정책 선택지 중 가장 적절한 안을 고르게 한다.<br>긴급한 생존 욕구는 규칙으로 처리하고 일일 예산 소진 시 규칙 기반으로 전환해 API 비용을 통제한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-27 |
| [DimisCodes/tavli](https://github.com/DimisCodes/tavli) | 0 | 0 | TypeSafe Jev를 대국 상대로 삼아 백개먼 규칙으로 승부하는 웹 게임이다.<br>현재 국면 분석, 착수할 수 있는 수 중 최적의 수(choice), 더블링 큐브 사용 여부(noul)를 판단하게 한다.<br>결정론적 계산은 코드가 맡고 판단만 모델에 넘기며, 모델의 확신도가 0.5 미만이면 코드가 대신 결정하도록 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-03 |
| [ericosg/doj](https://github.com/ericosg/doj) | 0 | 0 | Jev 모델을 적 인공지능으로 삼아 승률 높은 행동을 선택하도록 구현한 턴제 던전 크롤러 웹 게임이다.<br>적 캐릭터가 어떤 직업을 보낼지, 보스가 어떤 변신 형태로 시작할지, 턴마다 어떤 스킬이나 변신을 쓸지 choice 질문으로 묻는다.<br>수치 계산은 서버 코드가 미리 처리해 결과만 넘겨주고, 선택지 순서 편향을 막기 위해 무작위로 섞는 방식으로 구현했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-15 |
| [Fantasality/MAGI-EVA](https://github.com/Fantasality/MAGI-EVA) | 0 | 0 | 사용자가 제시한 명제를 에반게리온 속 마기 시스템처럼 세 가지 인격으로 심의해 결과를 도출하는 안드로이드 앱이다.<br>입력된 명제가 예/아니오 판정 대상인지 noul로 거르고 세 인격 프롬프트로 choice 재결과 score 확신도를 판정한다.<br>Gradle 없이 안드로이드 SDK 도구만으로 직접 빌드하며 캔버스 기반 전용 UI로 세 인격의 투표와 확률을 병렬 처리해 시각화한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-12 |
| [felix0123456/jev-game-agent](https://github.com/felix0123456/jev-game-agent) | 0 | 0 | 안드로이드 화면을 캡처해 TypeSafe Jev의 시각 판단을 바탕으로 터치와 스와이프 동작을 대신 수행하는 게임 자동 플레이 에이전트다.<br>현재 게임 상태와 취할 행동 및 스와이프 방향을 choice로 선택하고 목표 달성 여부를 noul 확률로 판단하게 한다.<br>루트 권한 없이 안드로이드 접근성 서비스로 터치를 주입하며, 단계별 목표 프리셋을 등록해 연속 작업을 자동 제어한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-24 |
| [FoxMoss/20questions](https://github.com/FoxMoss/20questions) | 0 | 0 | 혼자서 스무고개 게임을 즐길 수 있도록 Jev API와 Uvicorn으로 구성한 웹 애플리케이션이다.<br>README에 판단 지점 설명이 없다.<br>제공된 웹사이트의 Jev 크레딧이 소진되면 사용자가 직접 환경변수를 넣고 Uvicorn으로 실행하도록 안내한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-08 |
| [freeCodeCampLondon/jev-tic-tac-toe](https://github.com/freeCodeCampLondon/jev-tic-tac-toe) | 0 | 0 | 학생들이 틱택토 게임을 플레이하며 Jev 의사결정 모델의 작동 방식을 배우는 웹 애플리케이션이다.<br>현재 틱택토 보드 상태를 바탕으로 다음 수를 둘 각 칸에 대한 선택 확률과 전체 신뢰도를 묻는다.<br>게임 서버는 방 상태 검증만 맡고 모델 호출은 브라우저에서 직접 로컬 엔드포인트나 프록시로 전달한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-27 |
| [gbesse/jev-crowdpilot](https://github.com/gbesse/jev-crowdpilot) | 0 | 0 | 트위치 방송에서 시청자 투표 결과와 Jev의 결정을 오버레이 화면으로 비교해 보여주는 트위치 익스텐션이다.<br>스트림이 제공한 유효한 선택지 중에서 Jev가 직접 어떤 행동을 선택할지 결정한다.<br>오버레이는 실제 게임 행동을 실행하지 않으며 오프라인 데모 환경에서는 가상 투표 데이터를 사용해 동작을 검증할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [gbesse/reflex-godot](https://github.com/gbesse/reflex-godot) | 0 | 0 | Godot 4.7 환경에서 NPC가 유효한 행동만 선택하고 상태를 안전하게 갱신하도록 돕는 에디터 애드온이자 시뮬레이션 환경이다.<br>현재 월드 상태와 2개에서 32개 사이의 유효 행동 목록을 바탕으로 NPC가 다음에 수행할 최적의 행동 하나를 선택하도록 요청한다.<br>선택된 행동을 적용하기 전에 리비전과 유효성을 다시 검증하고 저널에 기록하여 상태 변조나 오류를 재생 검사로 감지한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-10 |
| [ghosthat-studio/keeping-an-npc-on-quest](https://github.com/ghosthat-studio/keeping-an-npc-on-quest) | 0 | 0 | 텍스트 게임 개발자가 LLM 기반 NPC의 스포일러 누설과 탈선을 방지하기 위해 사용하는 교육용 보조 코드다.<br>플레이어 입력의 의도 분류와 NPC 대사의 잠긴 정보 누설 여부, 허위 사실 생성 여부, 캐릭터 이탈 여부, 퀘스트 유도 여부를 판별한다.<br>플레이어 발언 의도를 분류한 뒤 생성된 대사를 네 가지 검사 기준으로 판별해 실패 시 재작성하거나 사전에 준비된 기본 대사로 대체한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-12 |
| [gkvoelkl/rust-bevy-jev-ants](https://github.com/gkvoelkl/rust-bevy-jev-ants) | 0 | 0 | Rust Bevy 기반으로 제작되어 플레이어의 자연어 명령에 따라 각 개미가 개별 행동 의도를 결정하는 시뮬레이션 게임이다.<br>여왕 개미(플레이어)의 텍스트 명령과 개미의 상황을 바탕으로 다음에 수행할 행동 의도(intent)를 선택지로 제시해 판단하도록 요청한다.<br>물리 및 페로몬 이동 시뮬레이션은 60Hz로 고전적으로 처리하고, Jev 모델 의사결정 계층은 비동기로 분리했으며 룰 기반 폴백 없이 동작한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [iamhuangyinan-sys/AISoupGameWeb](https://github.com/iamhuangyinan-sys/AISoupGameWeb) | 0 | 0 | 사용자가 질문하면 AI가 답을 판정해 바다거북 수프(상황 추리)를 진행할 수 있게 돕는 웹 게임이다.<br>플레이어 질문이 진실에 부합하는지 여부와 객관식 후보 중 가장 유력한 답변의 확률 분포를 판정한다.<br>Jev 확률 모델로 예·아니오·무관 삼태 답변을 만들고 애매할 땐 DeepSeek으로 교차 검증하며 서버에 API 키를 저장하지 않는다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [Imjungjuna/jev-face](https://github.com/Imjungjuna/jev-face) | 0 | 0 | 사용자가 키보드로 문장을 입력할 때 상대방이 느낄 감정과 강도를 판별해 3D 얼굴 표정을 실시간으로 움직이는 인터랙티브 웹 앱이다.<br>입력 문장이 주는 감정을 8가지 선택지 중 choice로 고르고, 감정의 강도를 0부터 4까지의 rubric score로 판별한다.<br>단일 감정만 쓰지 않고 8개 감정의 확률 분포 전체를 가중치로 삼아 프레임마다 표정을 부드럽게 보간한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-11 |
| [jevplay-games/jev-2048-arcade](https://github.com/jevplay-games/jev-2048-arcade) | 0 | 0 | 사용자가 브라우저에서 인공지능 Jev와 동일한 조건으로 대결할 수 있도록 만든 2048 듀얼 게임이다.<br>가능한 이동 방향별 판 상태를 두고 병합 구조와 빈 공간 확보, 안정성을 Score 형식으로 평가하게 묻는다.<br>모든 조작과 판단 기록을 시드 및 해시 체인으로 저장해 경기 결과를 오프라인에서 검증하고 재현할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [jevplay-games/jev-arcade-hub](https://github.com/jevplay-games/jev-arcade-hub) | 0 | 0 | 아홉 가지 JEV 아케이드 게임을 각 서브도메인으로 연결해 주는 런처 웹 서버다.<br>README에 판단 지점 설명이 없다.<br>외부 런타임 의존성 없이 Node.js 내장 http 모듈만으로 정적 파일 서빙과 게임 서버 상태 조회를 처리한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-19 |
| [jevplay-games/jev-checkers-analytics](https://github.com/jevplay-games/jev-checkers-analytics) | 0 | 0 | 사용자가 모델과 대국하며 결정 과정을 검증하고 분석할 수 있는 아메리칸 체커 웹 게임이다.<br>체커 대국 중 둘 수 있는 합법적인 수 후보들의 유불리를 구조화된 형세 질문으로 평가하게 한다.<br>서버가 게임 상태와 모델 판단을 해시로 묶어 기록하며 한 수 단위로 대국을 검증하고 분석할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [jevplay-games/jev-connect-four](https://github.com/jevplay-games/jev-connect-four) | 0 | 0 | 규칙 엔진과 Jev 모델을 연결해 7열 사목(Connect Four) 대국을 진행하고 디스코드 연동 랭킹을 기록하는 브라우저 게임이다.<br>착수 규칙 엔진이 추려낸 후보 열 중에서 이번 턴에 어떤 열에 말을 떨어뜨릴지 choice로 선택한다.<br>외부 런타임 의존성 없이 Node 22와 프레임워크 없는 자바스크립트로 구현했고, 모델 키는 브라우저에 노출하지 않고 서버에서만 다룬다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [jevplay-games/jev-dots-and-boxes](https://github.com/jevplay-games/jev-dots-and-boxes) | 0 | 0 | 웹 브라우저에서 서버 측 Jev 인공지능을 상대로 4×4 점잇기 상자 채우기 게임을 플레이할 수 있는 웹 애플리케이션이다.<br>합법적인 여러 선분 후보 가운데 이번 턴에 어디를 그어야 가장 유리한지 choice 방식으로 선택하게 묻는다.<br>선택 후보와 확률 분포를 해시로 연결된 이벤트 저널에 기록해 오프라인에서도 결정 과정을 검증하고 재생할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [jevplay-games/jev-guess-who](https://github.com/jevplay-games/jev-guess-who) | 0 | 0 | 숨겨진 캐릭터를 상대보다 먼저 맞히는 보드 게임 Guess Who를 브라우저에서 즐길 수 있도록 서버 기반 규칙과 추론 대결 기능을 제공하는 오픈소스다.<br>자신의 차례에 제시된 유효한 행동 후보 목록 중 상대의 비밀 캐릭터를 좁혀내기 위해 어떤 질문이나 최종 지목을 선택할지 결정한다.<br>정답 판정과 후보 소거를 모델 대신 서버가 직접 계산하고 모든 턴의 결정 근거와 분석 통계를 검증 가능한 리플레이로 남긴다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [jevplay-games/jev-mastermind](https://github.com/jevplay-games/jev-mastermind) | 0 | 0 | 이 리포는 사용자가 Jev 모델과 번갈아 암호를 해독하며 대결하는 2인 마스터마인드 브라우저 게임이다.<br>이전 추측 기록과 피드백, 미리 점수화된 후보군을 바탕으로 다음 추측할 암호 기호를 무엇으로 정할지 묻는다.<br>외부 런타임 의존성이 없으며 암호를 해시로 검증하고 경기 후 1,296가지 모든 경우의 수를 분석해 리플레이를 검증한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-19 |
| [jevplay-games/jev-minesweeper](https://github.com/jevplay-games/jev-minesweeper) | 0 | 0 | 지뢰찾기 판에서 플레이어가 AI 모델 Jev와 실시간으로 속도를 겨루는 브라우저 기반 2인 지뢰찾기 레이스 게임이다.<br>보드 상태를 보고 다음에 열 칸이 안전한지 또는 어느 칸을 열어야 하는지 Jev에게 판단을 묻는다.<br>외부 런타임 의존성과 프론트엔드 빌드 과정이 없으며 결정론적 리플레이 검증과 지연 판정 방식을 채택했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [jevplay-games/jev-sudoku-analytics](https://github.com/jevplay-games/jev-sudoku-analytics) | 0 | 0 | 동일한 스도쿠 퍼즐을 두고 인공지능과 각자 보드에서 실시간 속도 경쟁을 펼치는 브라우저 기반 게임이다.<br>스도쿠 판의 다음 수를 둘 때 어떤 숫자를 어디에 배치할지 Choice 요청으로 선택하게 한다.<br>빌드 단계 없이 Cloudflare Worker와 D1으로 실행되며 모든 동작을 해시 체인 기반 이벤트 로그에 기록한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [jevplay-games/jev-tic-tac-toe](https://github.com/jevplay-games/jev-tic-tac-toe) | 0 | 0 | 웹 브라우저나 디스코드에서 Jev 모델을 상대로 틱택토 게임을 둘 수 있게 만든 웹 애플리케이션이다.<br>현재 보드 판세와 둘 수 있는 위치 정보를 바탕으로 다음에 둘 수를 choice 질문으로 묻고 판단한다.<br>API 키가 없으면 완전 탐색 알고리즘으로 대체 동작하며 모든 경기 기록은 리플레이 검증을 거쳐 순위표에 저장된다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-18 |
| [joaoh82/coffee-under-fire](https://github.com/joaoh82/coffee-under-fire) | 0 | 0 | React와 Three.js를 사용해 브라우저에서 실행되는 아레나 슈팅 게임을 구현한 프로젝트다.<br>README에 판단 지점 설명이 없다.<br>초기에는 Jev 모델로 적 NPC의 전술을 결정했으나 현재는 로컬 유틸리티 점수 계산 방식으로 교체되었다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [klappy/ma8ic8all-jev](https://github.com/klappy/ma8ic8all-jev) | 0 | 0 | Jev 모델과 Cloudflare Workers AI를 기반으로 질문에 확률적 답변을 반환하는 매직 8볼 콘셉트의 MCP 서비스다.<br>shake 도구로 예·흐림·아니오를 판정하거나 ask 도구를 통해 지정된 계약 규격에 맞춰 질문에 대한 확률적 판단을 묻는다.<br>Cloudflare Access JWT를 Worker에서 직접 검증해 접근을 제어하며, MCP JSON-RPC와 REST 형태의 JSON API 엔드포인트를 함께 제공한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |
| [komzweb/jev-vs-decisions-rpg](https://github.com/komzweb/jev-vs-decisions-rpg) | 0 | 0 | 턴제 RPG 전투에서 TypeSafe Jev와 OpenAI Decisions API의 행동 선택 성능과 비용을 비교하는 벤치마크 실험 프로젝트다.<br>텍스트로 기술된 현재 게임 상태를 바탕으로 공격, 방어, 모으기 공격, 물약 사용, 도망 중 이번 턴에 취할 행동을 choice로 묻는다.<br>몬테카를로 롤아웃으로 기준 정답을 생성해 정확도와 신뢰도 보정 오차(ECE)를 평가하고 리플레이 뷰어로 내면 확률을 시각화한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-09 |
| [ktchung/jev-backroom-generator](https://github.com/ktchung/jev-backroom-generator) | 0 | 0 | 플레이어가 이동할 때마다 인접한 방을 실시간으로 절차적 생성하는 백룸 워킹 시뮬레이터 게임이다.<br>새로 이어질 방의 구조, 벽지와 바닥재, 조명, 기괴함 수치, 배치할 소품과 이전 방에서 바꿀 요소를 판단한다.<br>코드 레벨의 긴장감 곡선으로 분위기 변화 폭을 안정시키고 API 호출 실패 시 무작위 생성으로 대체하도록 만들었다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-22 |
| [kualta/ball](https://github.com/kualta/ball) | 0 | 0 | Three.js 기반의 3D 매직 8볼 인터페이스에서 사용자의 질문에 답을 보여주는 인터랙티브 웹 앱이다.<br>사용자가 입력한 질문에 맞춰 20가지 매직 8볼 답변 중 어떤 것을 보여줄지 확률 분포를 바탕으로 고르게 한다.<br>Jev가 생성한 답변 확률 분포를 서버에서 샘플링하며 Three.js로 감쇠 애니메이션과 광학 액체 효과를 표현한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-25 |
| [lmgame-org/Gaming-JevSwarm](https://github.com/lmgame-org/Gaming-JevSwarm) | 0 | 0 | 군집 지능 환경에서 여러 에이전트의 개별 행동 결정을 비교하고 시뮬레이션하는 게임 프레임워크다.<br>각 에이전트가 국소 정보를 바탕으로 다음에 취할 최적의 행동 선택지를 choice로 판단하게 한다.<br>외부 의존성을 최소화하고 웹 뷰어에서 실시간으로 개별 에이전트의 관측값과 행동 확률을 직접 검사할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [ludvious/ludica-jev](https://github.com/ludvious/ludica-jev) | 0 | 0 | ludica-jev는 2048 게임에서 Jev 호환 텍스트 의사결정 모델과 탐색 알고리즘의 플레이 성능을 비교 분석하는 C++ 프로젝트다.<br>2048 게임의 현재 판 상태와 이동 결과 정보를 바탕으로 다음에 둘 유효한 이동 방향 중 하나를 고르도록 요청한다.<br>jevos 의사결정 모델 점수는 약 950점으로 무작위 수준에 머물러 수치 계획 게임에서는 탐색 알고리즘인 expectimax보다 크게 뒤처진다는 한계를 보여준다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-19 |
| [mannmalviya/Lev](https://github.com/mannmalviya/Lev) | 0 | 0 | Flappy Bird와 Chrome Dino 게임에서 소형 로컬 모델과 Jev, 텍스트 LLM의 플레이 성능을 겨루는 테스트 환경이다.<br>게임 상태 정보를 보고 다음에 취할 안전한 조작 행동을 선택하도록 묻는다.<br>전문가 봇 기반으로 훈련 데이터를 생성하고 게이트웨이 서버와 Next.js 웹 화면을 연결해 모델 간 경주를 시각화한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-13 |
| [marcin-sieradzki/black-jev](https://github.com/marcin-sieradzki/black-jev) | 0 | 0 | 웹 브라우저를 열어둔 사용자에게 TypeSafe Jev 모델이 블랙잭을 플레이하는 과정을 실시간으로 보여주는 웹 앱이다.<br>플레이어 손패와 딜러 업카드 및 남은 자금 상태를 전달하고 가능한 규칙 내 선택지 중 하나를 고르도록 묻는다.<br>사용자가 화면을 보고 있을 때만 라운드를 진행해 비용을 아끼며 API 실패 시 기본 전략 엔진이 대신 수를 둔다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-29 |
| [marcinl/snake_jev](https://github.com/marcinl/snake_jev) | 0 | 0 | 로컬 Ollama로 구동되는 Jev 판단 모델에 매 틱마다 뱀 게임 상태를 보내 이동을 제어하는 파이썬 프로젝트다.<br>현재 보드 상태에서 뱀의 머리가 다음에 이동해야 할 방향을 네 가지 선택지 중에서 고르도록 질문한다.<br>소형 모델을 위해 상대적 위치 힌트를 주며 모델 선택이 충돌을 유발할 때 가장 안전한 차선책을 두는 가드 기능을 갖췄다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-25 |
| [MaryNfs/pacman-ai-race](https://github.com/MaryNfs/pacman-ai-race) | 0 | 0 | 팩맨 미로 게임에서 TypeSafe Jev와 로컬 Laya 모델의 이동 경로 결정을 나란히 비교하는 웹 기반 실험 환경이다.<br>전체 맵과 유령 위치 및 경로 후보 요약을 바탕으로 팩맨이 이동할 최적의 typed route를 choice로 고르게 한다.<br>이동 중 다음 결정을 미리 요청하는 프리페치 방식으로 네트워크 지연을 줄이고 결정 상세를 화면에 실시간으로 표시한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [romzes5000/retro-corridor](https://github.com/romzes5000/retro-corridor) | 0 | 0 | MakeCode Arcade 콘솔용으로 고정소수점 연산을 써서 제작한 둠 스타일의 3D 레이캐스터 게임이다.<br>게임 상황에 맞춰 전진, 공격, 좌우 회피, 후퇴, 회복, 탄약 획득, 문 열기, 대기 중 어떤 전술을 실행할지 묻는다.<br>게임이 멈추지 않고 돌아가는 동안 USB 시리얼로 상태를 받아 판단하고 32바이트 콘솔 메모리에 명령을 직접 기록한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-25 |
| [sailtovictory/zork_by_jev](https://github.com/sailtovictory/zork_by_jev) | 0 | 0 | 언어 모델이 제안한 행동 후보 중 하나를 판단 모델로 골라 텍스트 어드벤처 게임 Zork I을 플레이하는 자율 에이전트다.<br>언어 모델이 제안하고 하네스가 유효성을 검증한 명령어 선택지 중 어떤 행동을 실행할지 확률로 선택하게 한다.<br>실패한 명령어나 기방문 방을 추적해 루프를 막고 게임 간 학습한 지도와 교훈을 JSON 파일로 보존한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [sevenboom77/jev_Pokemon](https://github.com/sevenboom77/jev_Pokemon) | 0 | 0 | Agnes Harness와 Jev를 결합해 LLM 에이전트 둘이 포켓몬 쇼다운 환경에서 스스로 대전을 완주하도록 구축한 배틀 시뮬레이션 시스템이다.<br>현재 배틀 상황과 합법적인 행동 후보 목록을 바탕으로 어떤 기술을 쓰거나 포켓몬을 교체해야 할지 확률 분포 형태로 추천을 구한다.<br>Jev의 추천을 강제하지 않고 에이전트가 참고값으로만 쓰며 결정 식별자로 합법적인 수만 제출하도록 검증 구조를 갖췄다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-21 |
| [ShouvikGhosh2048/sobosuba-system-one-decision-models](https://github.com/ShouvikGhosh2048/sobosuba-system-one-decision-models) | 0 | 0 | 게임 sobosuba 화면을 캡처해 TypeSafe Jev 모델의 시각 기반 판단으로 자동 조작하는 봇이다.<br>화면을 보고 메뉴 클릭과 드래그 조작 중 무엇을 수행할지 choice로 판단하고 대상 위치를 박스로 선택한다.<br>이전 행동 이력 없이 매 순간 단일 스크린샷과 게임 설명만 전달해 클릭 위치나 드래그 시작점 및 도착점을 좌표로 얻는다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-21 |
| [shuenrui/tetris-vs-jev](https://github.com/shuenrui/tetris-vs-jev) | 0 | 0 | 사용자가 브라우저에서 직접 인공지능 상대와 1대1 대전을 치를 수 있는 로컬 실행형 테트리스 게임이다.<br>규칙 기반 플래너가 계산해 추린 최대 네 개의 유효한 착수 후보 중 최선의 배치 옵션을 choice로 고르게 한다.<br>플래너 점수보다 지나치게 떨어지는 모델의 선택은 결정론적 안전장치로 자동 교체하고 오프라인 플레이도 지원한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-26 |
| [Sunwood-ai-labs/jevdash](https://github.com/Sunwood-ai-labs/jevdash) | 0 | 0 | TypeSafe Jev 모델의 실시간 제어 성능을 측정하기 위해 자체 구현한 60 FPS 2D 플랫폼 게임 벤치마크다.<br>캐릭터가 수행할 이동 조작(Choice)과 긴급 점프 필요 여부(Boolean), 즉각적인 물리적 위험도(Score)를 판단하게 한다.<br>8프레임마다 비동기로 결정을 처리하여 네트워크 지연이 발생해도 60 FPS 물리 루프가 끊기지 않도록 설계했다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [thisAbdU/celebrity-twin](https://github.com/thisAbdU/celebrity-twin) | 0 | 0 | 약 7개의 상황 질문에 답해 닮은 유명인을 찾아주는 레트로 휴대용 게임기 스타일의 웹 성격 테스트 게임이다.<br>후보 질문 목록 중에서 다음에 사용자에게 제시할 질문 ID 하나를 choice 형태로 선택하도록 판단시킨다.<br>성격 특성 점수 계산과 유명인 매칭은 서버에서 결정론적으로 처리하며 Jev API 키가 없으면 무작위 질문 선택으로 대체된다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-26 |
| [vishwaarx/pickleball-line-judge](https://github.com/vishwaarx/pickleball-line-judge) | 0 | 1 | 스마트폰 카메라 영상을 Mac으로 스트리밍해 피클볼 인아웃 판정을 내리는 오프라인 라인 판독 시스템이다.<br>기하 판정 결과에 대한 교차 검증이나 2차 의견이 필요할 때 판독 확인을 요청한다.<br>기본 판정은 머신러닝 없이 기하학 연산으로 수행하며 인터넷 연결 시 TypeSafe Jev API로 2차 검증을 거친다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-25 |
| [vlaier/chessWithJev](https://github.com/vlaier/chessWithJev) | 0 | 0 | TypeSafe Jev를 상대로 웹 브라우저에서 체스를 둘 수 있는 리액트 기반 게임이다.<br>현재 보드 국면에서 집중할 전략, 이동할 기물, 이동할 목적지 칸을 choice 질문으로 순서대로 판단하게 한다.<br>합법적인 수 목록만 선택지로 제공하여 규칙 위반 수를 원천 차단하고, 질문 워크플로를 브라우저에서 직접 수정할 수 있다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [westernbear/GuessingGame](https://github.com/westernbear/GuessingGame) | 0 | 0 | 카카오톡 1:1 채팅이나 그룹방에서 사용자가 매일 바뀌는 단어를 예와 아니오 질문으로 맞히는 다섯고개 챗봇 서버다.<br>사용자가 던진 질문이 정답 단어에 부합하는지와 정답을 맞혔는지를 noul 질문으로 물어 예나 아니오로 판정하게 한다.<br>런타임 의존성 없이 Node 자체 기능만으로 동작하며 게임 상태를 메모리에 두고 카카오 i 오픈빌더 스킬 규격과 연동한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-23 |
| [wiktorjl/snaky](https://github.com/wiktorjl/snaky) | 0 | 0 | Jev 모델이 스스로 방향을 판단해 플레이할 수 있도록 만든 웹 기반 뱀 게임이다.<br>매 이동마다 현재 게임판 정보를 바탕으로 상하좌우 중 어느 방향으로 움직일지 choice 방식으로 묻는다.<br>안전한 이동 경로가 하나뿐일 때는 API를 호출하지 않고 게임 자체 로직으로 즉시 이동한다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-30 |
| [wwlib/system1-lander](https://github.com/wwlib/system1-lander) | 0 | 0 | 소형 로컬 의사결정 모델을 사용해 달 착륙선을 실시간으로 조종하는 실험 환경과 플레이그라운드다.<br>물리 상태를 서술한 문장이나 규칙을 바탕으로 비행 방향, 속도, 추력 크기 또는 정책 준수 여부를 묻는다.<br>모델이 직접 조종간을 잡기보다 상황을 판단해 선택지를 고르고, 실제 제어는 고정 코드가 매핑할 때 착륙 성공률이 높다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-23 |
| [yf-git6080/jev-holdem](https://github.com/yf-git6080/jev-holdem) | 0 | 0 | 브라우저에서 사용자가 AI 상대인 Jev와 1대1로 대결하는 노리밋 텍사스 홀덤 게임이다.<br>핸드와 보드의 강도를 점수로 매기고 가격에 따른 폴드나 블러핑 여부 및 구체적인 베팅 라인과 크기를 판별한다.<br>API 호출 한 번으로 상황 판단을 받아오며 응답 실패 시에는 로컬 휴리스틱 로직으로 게임을 이어간다. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [192tt/Lalaland](https://github.com/192tt/Lalaland) | 0 | 0 | Lalaland player-ready releases for Windows and macOS with configurable model API. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [4esv/jev-joust](https://github.com/4esv/jev-joust) | 0 | 0 | Two TypeSafe Jevs duel in NES Joust. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-09 |
| [8217png/openjev-gomoku](https://github.com/8217png/openjev-gomoku) | 0 | 0 | Gomoku arena: OpenJev decision model vs humans / LLMs / algorithm bots | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [afieldi/minecraft-bot](https://github.com/afieldi/minecraft-bot) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-23 |
| [ARCJ137442/jev-life](https://github.com/ARCJ137442/jev-life) | 0 | 0 | The Chess of Life × Jev — an experimental game: write a new ruleset, then watch a decision model play it. \| 生命棋 × Jev：实验性游戏设计——写一套新规则，然后看 Jev 怎么玩 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [BHD110/jev-minecraft](https://github.com/BHD110/jev-minecraft) | 0 | 0 | 让 Jev 在开源 Minecraft 兼容世界中采集、建造营地；支持浏览器自己玩和逐步查看真实决策。 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-08 |
| [bugkiwi/turing-jail](https://github.com/bugkiwi/turing-jail) | 0 | 0 | Turing Jail - Let's get out\! | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [check5004/decision-ai-explorer](https://github.com/check5004/decision-ai-explorer) | 0 | 0 | Japanese one-page Microsoft Decision-1 feature gallery. Static BYOK OpenRouter demo with Docker and GitHub Pages. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [codaaiteam/jev-wikiracer](https://github.com/codaaiteam/jev-wikiracer) | 0 | 0 | You vs Jev: race across Wikipedia by clicking links; Jev picks the closest of dozens each hop, one real typed decision, no hallucination. Single-file, no build. Play free: jevtypesafeai.com/games/jev-wikiracer | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [collt8080/word-game](https://github.com/collt8080/word-game) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-14 |
| [dante01yoon/decision-model-arena](https://github.com/dante01yoon/decision-model-arena) | 0 | 0 | OpenAI Decisions API vs Microsoft Decision-1 vs Jev vs Laya — versus Tetris, 4-player bomb battle, image decisions, with all measurements | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-12 |
| [Didixdan/jev-games-poc](https://github.com/Didixdan/jev-games-poc) | 0 | 0 | Many games resolved using Typesafe AI SystemOne model | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [Dimda/language-wall](https://github.com/Dimda/language-wall) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-11 |
| [drilonademaj-ci/jev-snake](https://github.com/drilonademaj-ci/jev-snake) | 0 | 0 | A Snake game that TypeSafe's Jev model plays, with live latency and cost on screen. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [Ewen2015/i-shoot-rock](https://github.com/Ewen2015/i-shoot-rock) | 0 | 0 | jev-based rock paper scissors, to test jev pre-trained model. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [FLX-20/crossy-road-jev](https://github.com/FLX-20/crossy-road-jev) | 0 | 0 | A Crossy Road clone in the browser: play it yourself or watch Jev (TypeSafe) play it in real time. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-12 |
| [gbesse/jev-bluffcall](https://github.com/gbesse/jev-bluffcall) | 0 | 0 | Host a local two-truths-and-a-lie party game where Jev is a finite-choice guest. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-02 |
| [gmaldo/jevplaystruco](https://github.com/gmaldo/jevplaystruco) | 0 | 0 | Jev inference model plays Truco | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [hectorlcastro09/jev-torneo-animales](https://github.com/hectorlcastro09/jev-torneo-animales) | 0 | 0 | Winner-stays-on animal tournament refereed by Jev (TypeSafe System One): a local game to feel how fast typed decisions are. UI in Spanish. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [ismailbanouigu/trolley-mirror](https://github.com/ismailbanouigu/trolley-mirror) | 0 | 0 | A blind framing experiment comparing human trolley decisions with Pollinations Jev. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-16 |
| [JaviMaligno/sport-from-motion](https://github.com/JaviMaligno/sport-from-motion) | 0 | 0 | Can a model recognise a team sport only from how its players move? Point-light trajectories, leak controls, pre-registered VLM evaluation. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [jensabrahamsson/tokyo-arcade-1982](https://github.com/jensabrahamsson/tokyo-arcade-1982) | 0 | 0 | Arcade games | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-24 |
| [jjjjahaahaa/c-se](https://github.com/jjjjahaahaa/c-se) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [lsz05/arena_jev](https://github.com/lsz05/arena_jev) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-01 |
| [lypsoty112/decision-model-racers](https://github.com/lypsoty112/decision-model-racers) | 0 | 0 | Cel-shaded three.js kart racer built as a testbed for comparing decision models | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-23 |
| [Lypt1x/rbxts-jev](https://github.com/Lypt1x/rbxts-jev) | 0 | 0 | Typed, functional TypeSafe Jev client for roblox-ts. Ask many questions about one state, get typed decisions back. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-21 |
| [manicman1999/matchue-2048](https://github.com/manicman1999/matchue-2048) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-15 |
| [michaelmld/snake-jev](https://github.com/michaelmld/snake-jev) | 0 | 0 | Snake played by TypeSafe's Jev model, with a live panel showing every call | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-08 |
| [muratcanberber/JEV-TheFishGame](https://github.com/muratcanberber/JEV-TheFishGame) | 0 | 0 | 🐠 A multiplayer fish game where every AI decision is a TypeSafe Jev (System One) call — flee, hunt, roam, with live confidence bars. Node + WebSocket + Three.js. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-22 |
| [NethercraftMC5608/rsource](https://github.com/NethercraftMC5608/rsource) | 0 | 0 | Source, GLua Compatible Rust Game Engine | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-06 |
| [nguyendnam/Jev-Caro](https://github.com/nguyendnam/Jev-Caro) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-06 |
| [pedroarruda07/jev-plays-tetris](https://github.com/pedroarruda07/jev-plays-tetris) | 0 | 0 | Automating Tetris with Jev (TypeSafe AI) | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-25 |
| [pmotley1/2TD-Venom](https://github.com/pmotley1/2TD-Venom) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-30 |
| [poojaverma-me/wildwood](https://github.com/poojaverma-me/wildwood) | 0 | 0 | Voice-controlled first-person survival game: say it and Jev turns it into game actions in ~0.1 s. Three.js + React Three Fiber + Next.js. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-06 |
| [projectpuppeteerai-cpu/gossipnet-ai-npc](https://github.com/projectpuppeteerai-cpu/gossipnet-ai-npc) | 0 | 0 | LLM-powered asynchronous NPC dialogue cache &amp; state management middleware for Unity | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-01 |
| [rchovatiya88/cyber-breach-jev](https://github.com/rchovatiya88/cyber-breach-jev) | 0 | 0 | Cyber-Breach: The Jev Protocol - A tactical cyberpunk arena combat game powered by TypeSafe AI Jev System One decision model | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-18 |
| [Rodert/JevPlayer](https://github.com/Rodert/JevPlayer) | 0 | 0 | Jev Player Demo | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-21 |
| [samchan/couchside](https://github.com/samchan/couchside) | 0 | 0 | A phone + TV party game for homes and small groups: guess the host, funny rounds, live voting on the TV.  | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-19 |
| [Sayangenri/jev-adventure-game](https://github.com/Sayangenri/jev-adventure-game) | 0 | 0 | A visual AI powered text adventure where every outcome is decided by Jev TypeSafe's structured decision model. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-28 |
| [seiner69/tetris-realtime-ai](https://github.com/seiner69/tetris-realtime-ai) | 0 | 0 | 实时俄罗斯方块 AI：本地可达落点搜索、可选 Jev 决策与超时回退。 | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-01 |
| [sergeville/HangmanGame](https://github.com/sergeville/HangmanGame) | 0 | 0 | Rust desktop Hangman with 200 words, progressive levels, an offline Odds solver, and optional JeV or local Kev duels. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-29 |
| [sinakm/ai-playground](https://github.com/sinakm/ai-playground) | 0 | 0 | One small, reproducible AI model demo per week. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [SrPio/jev-role-game](https://github.com/SrPio/jev-role-game) | 0 | 0 | RPG pixel art 8-bit donde los NPC toman decisiones con Jev (TypeSafe) vía Vercel AI Gateway | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-01 |
| [SvirepyiBambr/pollinations-jev-jury](https://github.com/SvirepyiBambr/pollinations-jev-jury) | 0 | 0 | Kill / Fix / Ship — a Jev decision jury for startup ideas, powered by Pollinations (quest #15722) | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-29 |
| [Tebogo11/jevchessbattles](https://github.com/Tebogo11/jevchessbattles) | 0 | 0 | JEV Arena is a browser-based chess simulator between two distinct AI opponents rather than a single autopilot | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-04 |
| [wesley1681/dungeon-llm](https://github.com/wesley1681/dungeon-llm) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-15 |
| [yanjieZJU/ROOMMATE.EXE](https://github.com/yanjieZJU/ROOMMATE.EXE) | 0 | 0 | A game demo controlled by Jev. | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-07 |
| [yukihataaa/jev-turtle-soup](https://github.com/yukihataaa/jev-turtle-soup) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-10-05 |
| [MarcosSete/jev-doom](https://github.com/MarcosSete/jev-doom) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-26 |
| [scavin/Jev-2048](https://github.com/scavin/Jev-2048) | 0 | 0 | — | [⏳](../README.md#legend "확인 대기: 아직 코드를 확인하지 않았습니다") | 2026-09-27 |

### fhshaik/typesafe-mario

<details><summary>README 발췌</summary>

An experimental controller that lets TypeSafe's Jev model directly choose NES controller inputs for the original Super Mario Bros.

</details>

### standardagents/jevpilot

<details><summary>README 발췌</summary>

https://github.com/user-attachments/assets/4baef58e-54ef-4d17-9982-353a0b6e6f45

</details>

### TianyuCodings/NanoJev

<details><summary>README 발췌</summary>

A 0.6B parallel decision model: states and questions in, complete probability distributions out. Zero output-token decoding.

</details>

### wingedsheep/argentum-engine

<details><summary>README 발췌</summary>

Before the oil. Before the corruption. There was only perfection.

</details>

### christianmat/jev-pokemon

<details><summary>README 발췌</summary>

Jev), TypeSafe AI's decision model, plays Pokémon Red. There are no scripts or cheats: the harness reads the game's memory, lists the legal options with some facts about each, and Jev picks one.

</details>

### virajbhartiya/laya-vs-jev

<details><summary>README 발췌</summary>

Two AI decision models play Chrome's T-Rex game side by side: Laya runs locally on Apple Silicon through MLX, while Jev uses TypeSafe's hosted API. Watch their choices, response times, survival streaks, and crash replays on a shared obstacle course.

</details>

### Prophetlab/JevPokerBench

<details><summary>README 발췌</summary>

ProphetLab's Texas Hold'em benchmark and playground for decision models. Watch separate cash-game and sit-and-go (SNG) leaderboards, replay hands, ask for advice, or play against models. Chips are virtual.

</details>

### emrickgarrett/OneVOneJev

<details><summary>README 발췌</summary>

Server-authoritative browser FPS: queue up, fight Jev (TypeSafe System One) in a Rust-like industrial yard, first to 5 kills. Spectators watch and chat from the sidelines. Final kill gets a killcam before the next challenger.

</details>

### NevaMind-AI/JevTown

<details><summary>README 발췌</summary>

The first Jev-based AI simulation system.

</details>

### phyous/tsai-sc

<details><summary>README 발췌</summary>

A TypeSafe System One harness for Strongarm, the first combat mission in the original StarCraft shareware campaign, with a game recording and Jev's actual action probabilities. Inspired by TypeSafe's Doom demo.

</details>

### Somnius/shadowrealms-ai

<details><summary>README 발췌</summary>

English (2:30) · Ελληνικά (2:30) · release page

</details>

### joch/jevman

<details><summary>README 발췌</summary>

Pac-Man where the characters are driven by System One decision models: TypeSafe's jev (typesafe/jev-1.13.0, the default) and the others Opper serves, called through Opper or (jev only) straight from TypeSafe. The main thing is to watch an AI play: press Play, pick a model with one click (jev by defa

</details>

### BunsDev/river-oaks

<details><summary>README 발췌</summary>

For coding agents: start with AGENTS.md, the repository map, and the setup and verification workflow. Run pnpm run agent:doctor for prerequisites and pnpm run verify for the core gate.

</details>

### ZeroTang05/Situation-Puzzle

<details><summary>README 발췌</summary>

「我是 Jev，这碗汤的主持人。大胆提问，我只回答『是、否、无关』。」

</details>

### wonseokjung/connect-tycoon

<details><summary>README 발췌</summary>

시뮬레이터로 회사의 의사결정 모델을 강화학습시킵니다. RL AI COMPANY DECISION MAKING MODEL · 상황 · 질문 · 보기를 읽고 선택 · 확률 · 확신으로 답하는 모델

</details>

### lawsirlawsir-png/jev-holdem

<details><summary>README 발췌</summary>

Heads-up no-limit Texas hold'em against TypeSafe Jev. A local engine deals the cards, ranks hands, computes pot odds, and enforces legal actions. Jev only answers a fixed set of typed questions (Choice / Score / Noul); application code turns those answers into a bet.

</details>

### 0mis/astra-jev-new-vegas

<details><summary>README 발췌</summary>

A supervised agent-controller experiment in typed API decisions, stateful automation, recording checks, and recovery from failure.

</details>

### abelardodiaz/doom-in-claude-code

<details><summary>README 발췌</summary>

Doom running inside a Claude Code pane, and nobody holding the controls. Three pieces, each doing the job it is good at:

</details>

### baseba/token-clash

<details><summary>README 발췌</summary>

Batallas por turnos entre jugadores con los Pokémon que cada uno crió en PokeTokenBar a punta de tokens.

</details>

### desplega-ai/system-one

<details><summary>README 발췌</summary>

Bun workspace with two packages:

</details>

### ignitewala/football-agent

<details><summary>README 발췌</summary>

A web-based Premier League management sim. Draft a squad one club at a time, set your coaching strategy, then play a 38-match season against 19 AI-managed clubs. One of them is a special guest, Inter Miami, with Lionel Messi rated 100.

</details>

### ArturSkowronski/kNES

<details><summary>README 발췌</summary>

kNES is a Nintendo Entertainment System (NES) emulator written in Kotlin, forked from the vNES Java emulator. This project was created primarily for fun and educational purposes, allowing developers to learn about emulation techniques and NES hardware while enjoying classic games.

</details>

### IzumiSatoshi/vox-arcana

<details><summary>README 발췌</summary>

A browser FPS magic game where you fight AI opponents or another player by speaking incantations or typing spells. Your words go through the Web Speech API, then Jev (TypeSafe's System One decision model) turns them into a procedurally generated spell: an element, a form, and a dozen continuous para

</details>

### milanboers/jev-plays-pokemon

<details><summary>README 발췌</summary>

A small autonomous Pokémon Red agent. It uses TypeSafe's System One model, Jev: Jev reads the game state as text, answers typed questions each turn, and deterministic code turns those answers into button presses on a PyBoy Game Boy emulator.

</details>

### jammaru/jev-lab

<details><summary>README 발췌</summary>

Use cases for Jev, TypeSafe’s System One model. Jev only answers the next choice. Engines keep the rules.

</details>

### wondertwins/jev-benchmark

<details><summary>README 발췌</summary>

Two hands-on benchmarks of Jev, the "System One" model from TypeSafe. Jev doesn't generate text or reason step by step. You hand it state (a JSON blob) and typed questions (yes/no, pick-one, or rate-on-a-scale) and it returns calibrated probabilities in about 200 ms. The pitch is "programmable commo

</details>

### gbesse/unity-jev-behavior

<details><summary>README 발췌</summary>

FR : cd gateway &amp;&amp; npm run demo:fixture vérifie maintenant qu’un deuxième envoi identique retourne le même résultat sans deuxième appel au fournisseur. Conserver requestId, packId, revision et le même état pour une reprise réseau ; les clés d’objet peuvent être dans un ordre différent. La réponse aj

</details>

### enoyola/jev-grand-prix

<details><summary>README 발췌</summary>

A racing game where TypeSafe's Jev drives an F1 car live, and you can race it.

</details>

### joshlarsen/jev-t-rex-runner

<details><summary>README 발췌</summary>

This copy can be played manually or controlled by TypeSafe's Jev model. Jev chooses one semantic maneuver (jump, duck, or keeprunning) for each new obstacle and selects a short or full jump profile when jumping. The browser keeps ownership of speed-aware frame timing, collision geometry, adaptive du

</details>

### dperezcabrera/ai-chess-lab

<details><summary>README 발췌</summary>

ai-chess-lab: LLMs, System One models and you play chess in the browser, one game at a time or in Swiss tournaments and full leagues, with every move, token, second and dollar on the record and Stockfish analysing the games in your browser. The first battle, 16 players and 72 games, is in the reposi

</details>

### jevplay-games/jev-factorio-agent

<details><summary>README 발췌</summary>

A Factorio agent in which Jev chooses goals and actions as typed questions while deterministic code owns game rules and actuation.

</details>

### kgaspard/jev-factorio

<details><summary>README 발췌</summary>

Jev (a vision model behind the Typesafe SDK) plays Factorio from screenshots alone: each tick it looks at the screen, decides, and presses keys or moves the mouse. The current goal: from a fresh freeplay game, craft 10 automation science packs (red science).

</details>

### ably-labs/jev-pong

<details><summary>README 발췌</summary>

Pong where the ball moves one step per model decision. Slow model, slow ball.

</details>

### davidpobi/JevTown

<details><summary>README 발췌</summary>

&gt; Playable worlds for observable AI decisions.

</details>

### FueRobertHer/cast-guidance

<details><summary>README 발췌</summary>

Mobile-first character creator and play sheet, compatible with fifth edition. Local-first PWA: pick race, class, background, feats, and equipment, and the sheet derives everything (proficiencies, AC, HP, initiative, attacks, spell slots) with manual overrides on top. Tracks a live session (HP, condi

</details>

### xtolol/Porygon-Jev

<details><summary>README 발췌</summary>

An experimental Python project investigating whether TypeSafe AI's Jev can act as a decision policy for turn-based Pokémon Showdown battles.

</details>

### zhubowen-bot/Tianji-Arbiter

<details><summary>README 발췌</summary>

一个由decision model（决策判断模型）驱动的，只给确定答案的娱乐性 AI 命理判官。 决策模型负责「判」，本地玄机引擎负责把判词说具体，前端负责把它做得像一场可以玩很久的仪式。

</details>

### atarikcaliskan/jevball

<details><summary>README 발췌</summary>

22 Jev models, one match. JevBall is a football match in a 3D stadium where each of the 22 players is an independent decision-maker powered by Jev by TypeSafe AI (Jev is TypeSafe AI's System One model). Watch the match, open any player's head to see the options it weighed, or press J and take over a

</details>

### yzxoi/RSI-Jev-Slay-the-Spire-2

<details><summary>README 발췌</summary>

这是一个公开的、以证据驱动的《杀戮尖塔 2》智能体实验仓库。目标是用确定性计算处理规则与风险，让廉价的 Jev 做大量选择，只在关键且不确定的局面调用 Astra，最终提高多角色、高进阶的整局胜率。

</details>

### faelion/BehaviorLLM

<details><summary>README 발췌</summary>

BehaviorLLM is an open-source Unity package that lets a game object decide for itself, using a local model. You describe what it can do (a discrete action set) and what it can perceive (observation modules that turn game state into text); the package asks the model, guarantees the answer is one of y

</details>

### vtrivedy/jev-plays-games

<details><summary>README 발췌</summary>

Test your game playing skills against the speed demon...Jev!

</details>

### AKKI0511/living-matter

<details><summary>README 발췌</summary>

Explore a flooded observatory with matter that builds paths from your movement, gaze and actions. Powered by real-time Jev intelligence.

</details>

### AlungranPJ/spider-crawler-extension

<details><summary>README 발췌</summary>

A Chrome / Edge / Brave extension that drops one big creature onto any web page. Pick a spider, an octopus or a slime.

</details>

### AlvianEka/godot-jev

<details><summary>README 발췌</summary>

A Godot 4.7+ addon that wraps TypeSafe AI's Jev System One HTTP API.

</details>

### saranatour1/agent-arena

<details><summary>README 발췌</summary>

A real-time, retro arcade fighting game where you take on AI agents — Haiku, Sonnet, Jev and Opus — and, once you're knocked out, watch them fight each other for the crown. Powered by Convex.

</details>

### elsodev/durable-objects-mmorpg

<details><summary>README 발췌</summary>

A cozy multiplayer farming game set in the valley of Mossbrook, with light monster hunting and mining, playable in the browser. The server runs entirely on Cloudflare Workers and Durable Objects, the client is PixiJS v8 (WebGPU with a WebGL fallback), and the art is from the Liberated Pixel Cup (LPC

</details>

### weiziyoung/sanguoce

<details><summary>README 발췌</summary>

三国策是一款使用 TypeScript 开发的策略卡牌游戏，提供浏览器与终端客户端。规则引擎、内容包和 AI 策略可独立扩展，两种客户端共用对局逻辑。

</details>

### ellistev/typesafe-minecraft-demo

<details><summary>README 발췌</summary>

An experimental Minecraft Java bot controlled through TypeSafe choices, with a live world view and the actual API input and output beside it.

</details>

### lmvdz/rpg-jev

<details><summary>README 발췌</summary>

A persistent multiplayer RPG whose world keeps its own agenda. TypeSafe Jev makes every in-world decision, Claude authors the world on a background thread, and code owns rules, numbers and state. The main client is a browser WebGL2 renderer that draws glyphs on real 3D terrain.

</details>

### nickthompson480/typesafe-ai-playground

<details><summary>README 발췌</summary>

A community playground for exploring TypeSafe AI with practical use cases, party games, dilemmas, and reasoning challenges. Pick an example, inspect its input and questions, and run it through the API.

</details>

### rythmn1111/doom-war

<details><summary>README 발췌</summary>

Two System One models fight a real Doom deathmatch. Same state. Same questions. Same shield. Only the model differs.

</details>

### ZRDONG/AGNES-Arena

<details><summary>README 발췌</summary>

An agent battle arena combining Pokémon Showdown, Agnes Harness (AGH) and Jev. Agents observe a match, compare legal candidates, commit actions and receive the authoritative outcome from the battle engine.

</details>

### AdityaVardhanY12/supreme-succotash

<details><summary>README 발췌</summary>

A small turn-based browser game: collect three energy cores and reach the exit while a guardian hunts you. Play a free, offline demo or bring your own TypeSafe API key for a live JEV opponent. Plain JavaScript + Node.js; no dependencies, build step, database, or external assets.

</details>

### Agaka/coach-lol

<details><summary>README 발췌</summary>

Lê a Live Client Data API oficial (https://127.0.0.1:2999) e o Data Dragon, e fala conselhos curtos em português. Não lê memória, não captura tela, não mexe em mouse/teclado.

</details>

### agk4444/sports-odds

<details><summary>README 발췌</summary>

Daily Jev sports picks for https://odds.socialnews.xyz/ (GitHub Pages). The live page is index.html + app.js; it only fetches data.json.

</details>

### Anil567849/jev-dino-automation

<details><summary>README 발췌</summary>

Plays Chrome's chrome://dino with Playwright. Jev (TypeSafe AI's System One model, via the official @typesafe-ai/sdk) picks JUMP, DUCK or WAIT for every obstacle; a rule-based fallback covers for Jev when it's late, unsure or down.

</details>

### coredweller/MonsterJevActionalizer

<details><summary>README 발췌</summary>

Dungeons and Dragons (D&amp;amp;D) Monster decision maker given certain parameters and fed to Jev.

</details>

### DansiDanutz/PreFlop

<details><summary>README 발췌</summary>

Bet on the three-card flop dealt live at poker clubs: - against the house at fixed odds; - against each other in pools; - in rooms that organizers run with chips or diamonds.

</details>

### darieldatoon/langchain-chess

<details><summary>README 발췌</summary>

Play chess against LLM agents built on LangChain's createagent, in the browser, the terminal, or any chess GUI, then grade every move with Stockfish and replay the game in LangSmith.

</details>

### drc/deep-bench

<details><summary>README 발췌</summary>

Krillion-style NFL rarity trivia: every question has many correct answers, and the rarer your answer, the more yards you gain. Five questions per drive — a mixed bag of team+position and team+number — then you line up for a field goal. Great answers put you inside the 20, lazy ones leave you staring

</details>

### fanweiya/gomoku-jev

<details><summary>README 발췌</summary>

五子棋人机对战 — Three.js 3D 棋盘 × Jev 语言模型应手

</details>

### FlippRipp/WorldboxAI

<details><summary>README 발췌</summary>

A modular, AI-driven text roleplaying engine — a multi-agent storyteller with real game mechanics, enforced by pluggable Python modules.

</details>

### florent-brosse/openjev-snake

<details><summary>README 발췌</summary>

A real-time snake arena running as a Databricks App. You play against AI snakes, and each one decides what to do with OpenJev, a decision model. OpenJev doesn't generate text. You give it a situation and some typed questions, and it returns a probability for every possible answer.

</details>

### fodfodfod2/CS193_final

<details><summary>README 발췌</summary>

Final for CS193, a program to use systemone ML models to play balatro

</details>

### Garmoska/judgement-model-demo

<details><summary>README 발췌</summary>

A small application that compares three independent agents navigating the same maze under three environmental conditions:

</details>

### gbesse/foundry-jev-encounter-director

<details><summary>README 발췌</summary>

A preview-first Foundry VTT module that selects one encounter beat from exact Actor/Token UUIDs already present in the scene. It does not write narration, create actors, roll dice or modify documents.

</details>

### gkvoelkl/python-streamlit-jev-ant

<details><summary>README 발췌</summary>

You are the queen of an ant colony, and your only way to intervene is to type an order.

</details>

### Gomerinho/scio

<details><summary>README 발췌</summary>

Scio est un compagnon desktop strictement local, personnel et ultra-léger pour League of Legends (Windows 10/11), pensé pour fournir uniquement des informations décisionnelles utiles sans surcharger l'écran ni impacter les FPS.

</details>

### infoxicator/jev-pong

<details><summary>README 발췌</summary>

A recording-ready AI rivalry for Ruben Casas (@Infoxicador). VECTOR plays the angles. CHAOS brings the attitude. Two independent browser agents, one authoritative arena, no human paddle controls.

</details>

### Kepard/42hackathon

<details><summary>README 발췌</summary>

Holo4 plans. Jev checks. Minecraft moves.

</details>

### legomaster188/aiciv

<details><summary>README 발췌</summary>

AiCiv is a server-side Fabric mod that adds AI players to Minecraft 26.3. Each one is driven by a language model (Gemini, Groq, OpenRouter, GitHub Models, Mistral, Cerebras, OpenCode Zen or a local Ollama model), a decision model such as TypeSafe AI's Jev, or a built-in planner that needs no model a

</details>

### lootsyn/blue-white-flag

<details><summary>README 발췌</summary>

MuJoCo 4 기반 휴머노이드 로봇이 양손에 청기(오른손, 파랑)와 백기(왼손, 흰색)를 들고 텍스트 또는 음성으로 진행되는 청기백기 게임을 수행합니다.

</details>

### lucaAnza/Quiz_solver_jev_ai

<details><summary>README 발췌</summary>

A minimal Python desktop app that captures a selected screen region and asks Jev to choose the correct answer in a four-option quiz. It works with any quiz topic or language; behavior is configured in body.json.

</details>

### moobshake-git/mahjong-ai

<details><summary>README 발췌</summary>

Mahjong turn coach: in-the-moment help deciding what to discard or call, for new players using Singapore rules. Built on Jev (TypeSafe AI's decision model).

</details>

### oliver1us/typesafe-mario

<details><summary>README 발췌</summary>

An experimental controller for the original Super Mario Bros., using TypeSafe's Jev decision model or an offline heuristic. This fork adds direct/OpenRouter/local System One transports, an optional conservative controller guard, dashboard action trajectories, a resizable plain game viewer, and Docke

</details>

### parkersatterfield/pong-ai-demo

<details><summary>README 발췌</summary>

To learn more about how decision making models thing, this I wanted to use Codex build a technical demo exploring how a system one model such as Jev or OpenAi's decisions API can control a paddle in a real-time game. Built with Next.js, React, TypeScript, and Bun. You control the left paddle; the mo

</details>

### patriziotomato/browser-sniper

<details><summary>README 발췌</summary>

Scharfschuetzen-Duell im Browser (Three.js + TypeScript + Vite). Konzept: siehe Claude-Doc "Ridgeline – Spielkonzept".

</details>

### petarnenov/race-lab

<details><summary>README 발췌</summary>

A web version of the classic snake game. The server streams the positions of the snake and the mouse as events, and the game can be played with the keyboard or through an HTTP API.

</details>

### puremapping/dexterous-hand-dist

<details><summary>README 발췌</summary>

人机石头剪刀布对局：摄像头识别手势 → 可插拔决策后端出拳 → MuJoCo / 真机机械手执行。

</details>

### rjavedv/snake-ai

<details><summary>README 발췌</summary>

Pygame Snake with human play and local Ollama decision models. Requires Python 3.12+ and uv.

</details>

### royharden/retro-rpg-character-creator

<details><summary>README 발췌</summary>

A full-stack demo app with a fun 8-bit look where you describe a hero in free text (or pick a vibe card) and get a complete retro character sheet: class, alignment, six stats, HP, a procedurally drawn pixel sprite, lore, name ideas, and a portrait description.

</details>

### santosh898/system-one-games

<details><summary>README 발췌</summary>

A unified 16-bit retro arcade game suite powered by the TypeSafe AI System One non-autoregressive decision model (strands-decider-2B-qwen3.5-v1-2610).

</details>

### saturday-dinner-club/newera

<details><summary>README 발췌</summary>

newera is a scene-based text roleplaying game where characters observe events, form their own impressions, and choose what to do next. Worlds define scenes, character and object templates, and instances with independent state and memory. Companions travel with the player while retaining their identi

</details>

### shihabalratul/Jev-chess

<details><summary>README 발췌</summary>

Jev (typesafe/jev-1.13) chooses every move. Luna (openai/gpt-6-luna) reads the board. No Stockfish, no opening book: just a decision model answering one question after another, with the chess rules engine making sure it never plays an illegal move.

</details>

### softmax-universe/polyworld-pudge-wars

<details><summary>README 발췌</summary>

Pudge Wars is a river arena where two banks of butchers fight to a kill goal with a skillshot meat hook, grapple, blink and Rot. It uses the shared Polyworld engine for native and browser play, with a deterministic 32 Hz simulation, BASIC bots and shared-relay multiplayer.

</details>

### tommyyzhao/mintie-mascot

<details><summary>README 발췌</summary>

Mintie is an open-source talking slime-blob companion. They live in a Three.js (WebGL2) scene, react to touch, hear you through a realtime speech model, and answer in their own voice. The interesting part is how they decide what to do. A small typed-decision model ("System One") answers structured q

</details>

### wym-FDU/Video-Game-with-Jev-RSL

<details><summary>README 발췌</summary>

复旦 AI 课程大作业 PROJECT-8（Play Video Game with JEV + RSL）。王一鸣，26213040033。

</details>

### xiedada05/chat-with-link

<details><summary>README 발췌</summary>

A minimal Go gateway that exposes an OpenAI-compatible Chat Completions API and turns the conversation into a TypeSafe System One choice question — a decision-driven generation (DDG) pipeline in a single binary. The model makes exactly one discrete decision over a closed set of criteria; the gateway

</details>

### Xingmakesense/dsh-gomoku

<details><summary>README 발췌</summary>

总是让 AI 帮你写代码、做表格？这次换它陪你下棋。@xingmakesense/dsh-gomoku 是 DeepSeek Harness 的五子棋插件：通过 Better Sidebar（dsh-better-sidebar）的标签注册服务，把「五子棋」作为一个独立页面放进右侧边栏，摆上一盘 15×15 的棋盘，让 DeepSeek 或任何你配置好的模型执子对弈。

</details>

### xshubhamg/battle-arena

<details><summary>README 발췌</summary>

Characters from anime, comics, and shows go in. Jev decides who wins and by how much.

</details>

### 0x440-1me/laya-unity

<details><summary>README 발췌</summary>

Laya Unity is a community Unity SDK for System One decision models.

</details>

### gbesse/jev-playtest-lab

<details><summary>README 발췌</summary>

Replayable, revision-safe game decisions. Code simulates. Jev evaluates. The engine supplies the current world state, a finite list of legal actions, and—when available—code-simulated outcomes. Jev ranks only those actions; the host retains execution authority.

</details>

### gbesse/jev-rankroom

<details><summary>README 발췌</summary>

A social verdict game designed for a Discord Activity. Players predict which declared option will win; Jev evaluates visible criteria; code computes the weighted ranking and player calibration score.

</details>

### igrejaborabora/lus222-jev-challenge

<details><summary>README 발췌</summary>

Demonstração independente de decisões estruturadas do typesafe-ai/jev, via Vercel AI Gateway, numa missão ilustrativa do LUS-222. O JEV recebe estado numérico e textual; não vê a cena 3D, imagens ou o Google Maps. A aeronave e a física não representam desempenho certificado, instrução aeronáutica ou

</details>

### Muurrphy/bipu

<details><summary>README 발췌</summary>

An SO-101 robot pet powered by Jev. Send messages through Telegram or the local interface; Bipu responds with recorded movement and electronic calls. It also has a choreography mode for arranging motions and sounds.

</details>

### neovibrant/BOOLS

<details><summary>README 발췌</summary>

A Breakout game played live by a System One decision model: a model that answers a typed question with calibrated probabilities instead of generating text. That makes it fast enough to steer a paddle.

</details>

### Pablositoo/dernier-abri

<details><summary>README 발췌</summary>

Propulsé par JEV, le modèle de décision de TypeSafe AI.

</details>

### PanikParty/System1Doom

<details><summary>README 발췌</summary>

A harness that lets text-only System One decision models play classic DOOM through ViZDoom. The supported models are TypeSafe Jev (API) and the open-weight Laya. Code turns the engine state into a compact JSON state and a few atomic typed questions whose options are only the actions legal right now.

</details>

### pinebit/jev-tetris

<details><summary>README 발췌</summary>

A small web app where TypeSafe's Jev model plays Tetris by itself. The only control is Reset.

</details>

### pochang6/jev-buzzword-rush

<details><summary>README 발췌</summary>

Jev がどれくらい速くて安いのかを、25 秒で体感するための小さなゲーム。

</details>

### Sarthak8696/jev-valley

<details><summary>README 발췌</summary>

A small simulated valley where every rabbit, deer and wolf decides its next action by asking a typed decision model a Choice question and a few Score and yes/no (Noul) questions, once per valley hour. Nothing in the valley is scripted: the model decides what each animal does, and ordinary code decid

</details>

### SolvAI/Jevrunner

<details><summary>README 발췌</summary>

An endless runner driven live by a decision model running on your own machine. H2O Lightning 4B, an open-weight Jev-style model, reads the track and picks a lane and a move for every row of obstacles. The panel on the right shows each decision as it happens: the odds per lane and per move, the keys 

</details>

### vijayprasath99/jev-pilot

<details><summary>README 발췌</summary>

JevPilot is a high-speed 2D infinite highway runner and real-time developer telemetry laboratory. Instead of relying on slow token-by-token generative LLMs, JevPilot showcases System One Decision Models (Jev by TypeSafe AI or Clef / Clef-flash by Cloudflare) executing fast, single-forward-pass bound

</details>

### Wachu2005/jev-alchemy

<details><summary>README 발췌</summary>

A living falling-sand world with zero hand-written rules.

</details>

### wnoronha/systemone-racer

<details><summary>README 발췌</summary>

Three cars, each with its own 3 lanes, racing the same road. One canonical obstacle set is mirrored to every track, one shared state is built, and the same lane-choice question is fanned out in parallel (Promise.allSettled) to three decision providers. Pure client-side; API keys stay in localStorage

</details>

### YichenBC/jev-charactor

<details><summary>README 발췌</summary>

Build NPCs that pursue their needs, remember encounters and respond to players — with a model that chooses instead of writing prose. Jev-Character is the independent core. Fog Harbor brings multiple characters together in a playable AI town.

</details>

### GabrielBigardi/TibiaJevBot

<details><summary>README 발췌</summary>

An autonomous game-playing decision engine for Tibia (Open Tibia / OTServ) powered by TypeSafe AI's Jev System One model.

</details>

### jaibhasin/jev-flappy-bird

<details><summary>README 발췌</summary>

&gt; Jev and GPT-6 Luna race through the same Flappy Bird course. &gt; Every flap is a live model decision.

</details>

### phureewat29/jev-got

<details><summary>README 발췌</summary>

A Game of Thrones roleplay where you play Jon Snow. Each turn a story model writes the next scene, and then TypeSafe's Jev reads that scene back and answers five questions about it: where Jon now stands, what kind of scene it was, how much danger he is in, what should play under it, and whether the 

</details>

### shantanugoel/jev-games

<details><summary>README 발췌</summary>

A visual lab where Jev plays multiple games. This is the next step after mario-jev: the same Jev controller style, a Zero-shot Lab UI, and a plugin split so new games and emulator platforms can be added without rewriting the loop.

</details>

### siroccomask/snake-jev

<details><summary>README 발췌</summary>

A desktop Snake experiment powered by Jev / System One. Jev assesses the board; Python combines its answers into a move. The original p5 Snake game handles movement, food, growth, and collisions.

</details>

### Dunni3/lil_guy_machine

<details><summary>README 발췌</summary>

A little guy lives in a little room. Every choice he makes, when to eat, when to sleep, what to make and sell, is made by a model: an LLM behind any OpenAI-compatible endpoint, or a scripted policy. He runs on a desktop window or ambiently on a TV (a Google TV Streamer, for now).

</details>

### scd13150/jev-field-notes

<details><summary>README 발췌</summary>

Applications, measurements and failure-mode analysis built on TypeSafe Jev — the typed-decision model that returns Choice / Score / Noul judgments instead of generated text.

</details>

### arnabdeypolimi/jev_hack

<details><summary>README 발췌</summary>

Can you out-push a decision model? You and TypeSafe's decision model Jev race to push a block onto a green outline, matching its position and angle. Whoever needs the fewest pushes wins, and the panel on the right shows what Jev is thinking while it plays.

</details>

### clement10601/ZeWorld

<details><summary>README 발췌</summary>

以 LLM 當「導演」的遊戲引擎。導演在後台產出結構化的內容包（事件、場景、對話），驗證後放進預生成池；遊戲中的判斷器在條件成立時挑出內容包、即時個人化後載入。戰鬥與移動仍由傳統引擎確定性執行。

</details>

### dmllpj46-ship-it/pingpong-game

<details><summary>README 발췌</summary>

一个跑在浏览器里的 3D 乒乓球游戏：你就站在球台这端，用鼠标挥拍，和一个会预判落点的 CPU 打 11 分制。纯前端，无后端、无账号、无安装、可离线运行。

</details>

### hugobsan/rpg

<details><summary>README 발췌</summary>

RPG de mesa individual conduzido por IA, com vários agentes pequenos, estado no banco (Postgres + pgvector) e mecânica configurável. Vem pronto para o universo de Naruto, mas não depende de cenário.

</details>

### Maeyanie/RumourEngine

<details><summary>README 발췌</summary>

A SkyrimNet plugin that gives Skyrim's people rumours to pass around.

</details>

### mhmdrizki803-boop/calibration-cup

<details><summary>README 발췌</summary>

Decision models do not write prose. They answer with a choice, a confidence, and a probability for every option. This game is built around that: read a scenario, watch the models commit, then say what actually happened — and every model is scored on how well its probabilities held up.

</details>

### misty-step/double-take

<details><summary>README 발췌</summary>

Everyone gets the same two worlds. Write the line that fits both best.

</details>

### mprpic/letsplay2048

<details><summary>README 발췌</summary>

Every game played on letsplay2048.lol, where models on OpenRouter's Decisions API play 2048 live, one move every three seconds. This repo holds the code that plays them and a copy of each finished game, refreshed daily.

</details>

### myakinkii/claywork

<details><summary>README 발췌</summary>

Because clay is mud. 100% vibe-coded

</details>

### nicolas-found42/nba-warehouse

<details><summary>README 발췌</summary>

A personal, locally built NBA / BAA / ABA database: every game since November 1946 with final scores, quarter scores, team and player box scores, play-by-play and shot charts (1996-97 onward), plus draft, awards, coaches, rosters, referees, lineups, transactions, salaries and betting lines.

</details>

### Pawnnwap/jev

<details><summary>README 발췌</summary>

A local, open implementation of the Jev typed-decision API (the /v1/systemone wire format made popular by TypeSafe's closed "Jev" model), served by jpt-4b — an open calibrated-decision fine-tune of Qwen3.5-4B (base kirp/jpt-4b, GGUF by prithivMLmods).

</details>

### pmatos/victorious

<details><summary>README 발췌</summary>

Turns long Fortnite gameplay Recordings into a timestamped record of what happened in each Match: Wins, final placement, eliminations and speech.

</details>

### Pukujan/ares

<details><summary>README 발췌</summary>

Play it in a browser: (the web build, served by GitHub Pages).

</details>

### rekty/decision-jury

<details><summary>README 발췌</summary>

A game where decision models form a jury. Read a case with real stakes, bet chips on the verdict you think the models will reach, then see how each model split its probability across the options.

</details>

### ryohryp/crownless

<details><summary>README 발췌</summary>

15分遊んだあと、次の素材を集めて新しい装備を作りたくなるか。

</details>

### Samuts-Nazar/harness

<details><summary>README 발췌</summary>

World-agnostic engine for single-player AI role-playing games. See docs/decisions.md (design, source of truth) and docs/assumptions.md (choices made where the design was silent). Python, SQLite, no UI.

</details>

### starbudweiser/sKYCRASH

<details><summary>README 발췌</summary>

Crash log analyzer for Skyrim Special Edition on Mac (CrossOver).

</details>

### tomdacatto/pollinations-dilemma-arena

<details><summary>README 발췌</summary>

Live: https://tomdacatto.github.io/pollinations-dilemma-arena/

</details>

### darthblanc/tictacjev

<details><summary>README 발췌</summary>

Tic-tac-toe, but every move for one side comes from Jev, a System One Model built for fast, structured decisions — unstructured state in, typed probabilistic decisions out.

</details>

### dazreil/jev-npc-interaction-prototype

<details><summary>README 발췌</summary>

A small browser-based text game that explores whether a decision model can make hand-authored NPC dialogue feel reactive and autonomous.

</details>

### Eliot5566/jev-arena

<details><summary>README 발췌</summary>

Write a fighter in plain English. A System One model pilots it several times a second.

</details>

### het2576/jev-wordle

<details><summary>README 발췌</summary>

Wordle, played live by Jev, TypeSafe's System One model. Every turn, the game builds a short list of strong candidate words, asks Jev once to choose between them, shows the probability Jev gave every option, and then plays Jev's pick. The tiles flip exactly as in the real game.

</details>

### iammusham/jev-snake

<details><summary>README 발췌</summary>

An experimental Snake environment where the game engine owns deterministic rules and TypeSafe AI's Jev makes the movement decision from structured state on every tick.

</details>

### JackZH26/Jev-Live

<details><summary>README 발췌</summary>

自动玩正在升级为 Jev 战术决策 + 共用 Bot 执行器：保留玩家镜头和手动接管，目标续期不重启路径，并反馈受阻原因。见调整方案与分档对战验收门槛、房间玩法知识与 M 地图规划。新执行器需要对应 Steam 游戏构建；尚未证明超过 Pro Bot。

</details>

### JanDalhuysen/jev-clash-royale-test

<details><summary>README 발췌</summary>

A minimal, real-time Clash Royale-style game engine built in Node.js featuring:

</details>

### KyleKreuter/jev2048

<details><summary>README 발췌</summary>

TypeSafe's Jev plays 2048 — many games in parallel, live in your browser.

</details>

### MachineLearning-Nerd/jev-tetris

<details><summary>README 발췌</summary>

&gt; A small arcade game where Jev chooses a complete, collision-checked Tetris placement — and Python owns the physics.

</details>

### ojusave/beat-jev

<details><summary>README 발췌</summary>

A penalty shootout against TypeSafe Jev. Take turns shooting and keeping goal. One Render Workflows task owns the match, with scores saved in Render Postgres.

</details>

### phyous/tsai-civ2

<details><summary>README 발췌</summary>

An original Civilization II browser harness for TypeSafe Jev, with live decision probabilities and a Roman-themed spectator display. Under development; no complete-game victory has been verified yet.

</details>

### silicon-sbt/pkmn-brain

<details><summary>README 발췌</summary>

打 Pokémon Showdown 天梯时的实时决策面板 —— 对战页左下角直接告诉你「这回合点啥 / 换谁 / 用不用太晶」。

</details>

### tbrought/honeytongue

<details><summary>README 발췌</summary>

Characters your players can actually argue with. Give a character a name, a persona, and a goal, pass in whatever the player typed, and Honeytongue tells you whether they were convinced, judged by that character's values. The same line can win over a greedy merchant and offend an honest guard. It's 

</details>

### thanhauco/jev-3d-game-engine

<details><summary>README 발췌</summary>

A small 3D game engine (Three.js) whose NPCs think with Jev, the "System One" decision model TypeSafe AI released in September 2026. Jev takes a state and a set of typed questions and returns typed answers with calibrated probabilities:

</details>

### 0rgan1co/arena-buscaminas

<details><summary>README 발췌</summary>

El mismo tablero. Distintas inteligencias. Jev (TypeSafe) frente a los mejores modelos de IA: compará sus decisiones, su velocidad y su costo jugando al Buscaminas.

</details>

### alexandreroman/jong

<details><summary>README 발췌</summary>

Pong in the browser, played against an AI opponent driven by TypeSafe AI's Jev model. A match is best of 3 rounds: the first player to win 2 rounds wins. Everything runs in the browser on a single HTML canvas. The only server is a tiny local proxy.

</details>

### Anxiety471/Adaptive-Hostiles

<details><summary>README 발췌</summary>

Raids that think. With a decision-model key, every hostile raid is commanded as one squad by an AI decision model (Jev by default), so raiders gather, find the weakest way in, push breaches with melee in front and ranged covering, kite with long-range weapons, and go after colonists caught in the op

</details>

### arndth/tetrisarena

<details><summary>README 발췌</summary>

SAP-RPT-1 vs. Jev vs. any LLM vs. a 15-line heuristic: same pieces, same candidate moves, live cost tracking.

</details>

### blakeandrewwood/jev-goal-reflex

<details><summary>README 발췌</summary>

Steer a box around a 3D world with plain-language movement instructions: where to go, how to move and turn, and when to jump. An LLM turns each instruction into a plan, and Jev makes every movement decision in real time.

</details>

### Dasge97/the-village

<details><summary>README 발췌</summary>

A test bench for Jev, the OpenRouter decision model. Every villager decides their life with Jev. You watch it live in the browser.

</details>

### DimisCodes/tavli

<details><summary>README 발췌</summary>

Tavli (τάβλι) is the Greek name for backgammon. In Greece it is played as a set of three games, and this is the first of them, Portes, which follows standard backgammon rules with the doubling cube in play.

</details>

### ericosg/doj

<details><summary>README 발췌</summary>

An example and exploration of what Jev can do. Jev is TypeSafe's "System One" model: it doesn't generate text. It returns typed, calibrated judgments, such as picking one option from a set or giving the probability of a yes. This project puts Jev in charge of every enemy in a small turn-based dungeo

</details>

### Fantasality/MAGI-EVA

<details><summary>README 발췌</summary>

由 Jev 决策模型驱动的 EVA 风格 MAGI 三贤人决策系统（Android）

</details>

### felix0123456/jev-game-agent

<details><summary>README 발췌</summary>

An autonomous, vision-based Android game autopilot powered by OpenJEV / TypeSafe AI Jev ("System One" decision engine).

</details>

### FoxMoss/20questions

<details><summary>README 발췌</summary>

you may be sad and have no friends but you can still play 20 questions.

</details>

### freeCodeCampLondon/jev-tic-tac-toe

<details><summary>README 발췌</summary>

A classroom app that teaches Jev — TypeSafe AI's "System One" decision model — by playing tic-tac-toe.

</details>

### gbesse/jev-crowdpilot

<details><summary>README 발췌</summary>

A Twitch overlay that compares viewer votes with a finite Jev decision. The stream supplies legal actions and optional code-simulated outcomes; chat votes; Jev chooses; the overlay reveals agreement or a split decision.

</details>

### gbesse/reflex-godot

<details><summary>README 발췌</summary>

A Godot editor addon and playable NPC decision playground: finite actions, guarded effects, replay checks and an optional Jev adapter.

</details>

### ghosthat-studio/keeping-an-npc-on-quest

<details><summary>README 발췌</summary>

Companion code for Old Nain, episode 002: Granny stops her game's NPC from spoiling the plot. More episodes are on the Old Nain YouTube channel.

</details>

### gkvoelkl/rust-bevy-jev-ants

<details><summary>README 발췌</summary>

An ant colony where every ant asks TypeSafe Jev what to do next. You are the queen, and your only control is a text field: you type a sentence, and twenty ants each decide for themselves what it means for them.

</details>

### iamhuangyinan-sys/AISoupGameWeb

<details><summary>README 발췌</summary>

一个能陪你玩「海龟汤」（情境推理）的网页：你随便问只能用「是 / 不是 / 不重要」回答的问题，AI 主持人回答；你觉得猜到了，就自己把真相讲一遍，AI 判你过没过。

</details>

### Imjungjuna/jev-face

<details><summary>README 발췌</summary>

A 3D face that reacts in real time to what you type. While you type, TypeSafe AI's Jev judges which emotion the recipient would feel and how strongly, and the answer drives 52 ARKit blendshapes on a face mesh.

</details>

### jevplay-games/jev-2048-arcade

<details><summary>README 발췌</summary>

Your board, Jev's board, the same spawns: a two-board duel on 2048 rules with every decision on the record.

</details>

### jevplay-games/jev-arcade-hub

<details><summary>README 발췌</summary>

The front door at jevplay.games. It is a launcher: each card links to that game's own subdomain (noul-who.jevplay.games, typedoku.jevplay.games, …). Every game stays a separate app with its own Discord application, secrets and origin checks, so nothing in the games changes. The games: Tic-Tac-Typed,

</details>

### jevplay-games/jev-checkers-analytics

<details><summary>README 발췌</summary>

American checkers against Jev, where every Jev move is a typed choice you can inspect, replay and verify.

</details>

### jevplay-games/jev-connect-four

<details><summary>README 발췌</summary>

Four in a row against Jev: every Jev turn is a structured Choice over seven columns, and every move is on the record.

</details>

### jevplay-games/jev-dots-and-boxes

<details><summary>README 발췌</summary>

Claim boxes against a server-side Jev opponent, then read the box score: every move, candidate and decision on the record.

</details>

### jevplay-games/jev-guess-who

<details><summary>README 발췌</summary>

Find the hidden character in fewer yes/no questions than Jev, then read the evidence behind every one of its decisions.

</details>

### jevplay-games/jev-mastermind

<details><summary>README 발췌</summary>

Crack Jev's typed code, then defend yours.

</details>

### jevplay-games/jev-minesweeper

<details><summary>README 발췌</summary>

Race Jev across two minesweeper boards from the same opening square, where every reveal is a bet that the square is safe.

</details>

### jevplay-games/jev-sudoku-analytics

<details><summary>README 발췌</summary>

Race Jev on the same Sudoku with separate boards, a server-owned clock and every decision on the record.

</details>

### jevplay-games/jev-tic-tac-toe

<details><summary>README 발췌</summary>

Three in a row against Jev, where every Jev move is a typed answer to a typed question, and every move is on the record.

</details>

### joaoh82/coffee-under-fire

<details><summary>README 발췌</summary>

Play Coffee Under Fire

</details>

### klappy/ma8ic8all-jev

<details><summary>README 발췌</summary>

Ask the ball, get a real answer. A Jev MCP service (Cloudflare Worker ma8ic-8all, Workers AI binding to typesafe/jev). The costume is a joke; the probabilities are not.

</details>

### komzweb/jev-vs-decisions-rpg

<details><summary>README 발췌</summary>

Jev (TypeSafe, jev-1.13.0) vs OpenAI's Decisions API (gpt-6-luna, public beta) as NPCs in a small turn-based RPG, compared on decision quality, calibration, speed and cost.

</details>

### ktchung/jev-backroom-generator

<details><summary>README 발췌</summary>

A backrooms walking simulator where rooms are generated as you approach them. The goal is to compare a random generator against TypeSafe's Jev deciding each room from its neighbors.

</details>

### kualta/ball

<details><summary>README 발췌</summary>

A minimal, tactile 3D magic 8 ball. Twenty classic answers, a Blender-built shell, a floating icosahedral die, and blue optical fluid animated in Three.js. Jev supplies a probability distribution over the answers; the server samples that distribution.

</details>

### lmgame-org/Gaming-JevSwarm

<details><summary>README 발췌</summary>

Collective-behaviour games where every agent picks its next action with Jev from its own local information, and the swarm is compared with a single gpt-6-astra reasoner, a leader directing a swarm, and plain rules. Four games share one launcher and one settings interface: holmes (a Sherlock Holmes c

</details>

### ludvious/ludica-jev

<details><summary>README 발췌</summary>

Game whose AI plays itself, built to study how far a text-based.

</details>

### mannmalviya/Lev

<details><summary>README 발췌</summary>

Small local System 1 models vs Jev vs a text LLM, racing in Flappy Bird and Chrome Dino.

</details>

### marcin-sieradzki/black-jev

<details><summary>README 발췌</summary>

Jev, TypeSafe AI's decision model, playing Blackjack against a simulated dealer, one move every 3 seconds, but only while someone has the page open. Its bankroll and every round's history live in Upstash, so every device sees the same Jev and it picks up where it stopped. Hosting is free: Vercel Hob

</details>

### marcinl/snake_jev

<details><summary>README 발췌</summary>

Snake played by a Jev-style System One decision model (TypeSafe) served locally by Ollama (0.35+).

</details>

### MaryNfs/pacman-ai-race

<details><summary>README 발췌</summary>

A browser-based maze chase experiment that runs TypeSafe AI's hosted Jev and self-hosted Laya side by side. Both pilots start from the same maze and receive the same full-board state and typed route choices. Each column exposes its own score, selected route, candidate probabilities, confidence, late

</details>

### romzes5000/retro-corridor

<details><summary>README 발췌</summary>

A Doom-style raycaster for MakeCode Arcade consoles on the STM32F401 (tested on the ELECFREAKS Retro Arcade: 160×120 screen, 84 MHz Cortex-M4, 96 KB RAM). Written in MakeCode Static TypeScript with fixed-point math, no floats in the hot loop.

</details>

### sailtovictory/zork_by_jev

<details><summary>README 발췌</summary>

An autonomous agent that plays Zork I. A language model (a local Gemma by default) reads the game text and proposes commands; Jev, a decision model that returns calibrated probabilities instead of text, picks one. A Python harness runs the game, tracks state, and remembers what it learned between ga

</details>

### sevenboom77/jev_Pokemon

<details><summary>README 발췌</summary>

宝可梦对战 · 从一次指令到整局自主行动

</details>

### ShouvikGhosh2048/sobosuba-system-one-decision-models

<details><summary>README 발췌</summary>

A decision model playing sobosuba from raw screenshots, through OpenRouter's /api/v1/systemone endpoint. The default is TypeSafe's Jev (jev-latest).

</details>

### shuenrui/tetris-vs-jev

<details><summary>README 발췌</summary>

Play Tetris against a Jev-assisted opponent on two boards with the same seeded 7-bag sequence. Clear 2/3/4 lines to send 1/2/4 garbage rows; first to top out loses.

</details>

### Sunwood-ai-labs/jevdash

<details><summary>README 발췌</summary>

&gt; JevDash: System One is a 100% clean-room, copyright-free 2D side-scrolling platformer designed specifically for testing, benchmarking, and demonstrating TypeSafe AI's Jev model in real-time control scenarios at 60 FPS. It completely eliminates all copyright and ROM risks associated with commercial

</details>

### thisAbdU/celebrity-twin

<details><summary>README 발췌</summary>

Retro handheld personality game. Answer ~7 situations, unlock a playful Celebrity Twin.

</details>

### vishwaarx/pickleball-line-judge

<details><summary>README 발췌</summary>

Phones film the court lines and stream to a Mac over local Wi‑Fi. The Mac calls each bounce IN / OUT / TOO CLOSE → IN / NO CALL, says it out loud, and saves a 5-frame evidence strip. It runs fully offline. Geometry makes the call, not an ML model.

</details>

### vlaier/chessWithJev

<details><summary>README 발췌</summary>

A browser chess game where your opponent is Jev — TypeSafe AI's System One model. Jev is not an LLM: it doesn't generate text or code at all. It reads a state and answers typed questions, returning a constrained value plus calibrated probabilities in a single parallel pass. The name nods to Kahneman

</details>

### westernbear/GuessingGame

<details><summary>README 발췌</summary>

봇이 매일 단어 하나를 정하고(꼬맨틀 방식, KST 기준 #n), 사용자는 예/아니오 질문으로 맞힙니다. 질문 답변과 정답 판정은 OpenCode Zen의 무료 Jev 1.13(jev-1.13-free, System One noul 질문)이 합니다. 1:1 채팅과 그룹방(팀채팅) 다인 플레이를 지원합니다.

</details>

### wiktorjl/snaky

<details><summary>README 발췌</summary>

Demo of Jev playing a snake game:

</details>

### wwlib/system1-lander

<details><summary>README 발췌</summary>

A lunar lander flown in real time by a small System 1 decision model through Ollama's POST /v1/systemone. The request is a state plus questions (noul yes/no, choice, score). The reply is the answers with their probabilities, from a single forward pass, with no text generation. Node ≥ 20, no dependen

</details>

### yf-git6080/jev-holdem

<details><summary>README 발췌</summary>

Heads-up no-limit Texas hold'em against TypeSafe Jev. A local engine deals the cards, ranks hands, computes pot odds, and enforces legal actions. Jev only answers a fixed set of typed questions (Choice / Score / Noul); application code turns those answers into a bet.

</details>

### 192tt/Lalaland

<details><summary>README 발췌</summary>

下载发布页的 Lalaland-Windows-UE5-20261016.zip，完整解压到可写目录（建议 D 盘），按以下顺序启动：

</details>

### 4esv/jev-joust

<details><summary>README 발췌</summary>

Two TypeSafe Jev players, one per controller, duelling in NES Joust for score. Requires rom/joust.nes.

</details>

### 8217png/openjev-gomoku

<details><summary>README 발췌</summary>

基于 apus-ailab/APUS-OpenJev-v1 的五子棋对战系统： JEV（OpenJev 决策模型） 可以与 人类 / 大模型（LLM）/ 五子棋算法机器人 任意组合对战。

</details>

### afieldi/minecraft-bot

<details><summary>README 발췌</summary>

A Mineflayer bot for multiplayer survival servers that learns how to survive instead of following hand-written rules. Survival strategy lives in data the bot writes and scores itself: reflex rules, lessons and skills.

</details>

### ARCJ137442/jev-life

<details><summary>README 발췌</summary>

|简体中文 | English| |:-:|:-:|

</details>

### BHD110/jev-minecraft

<details><summary>README 발췌</summary>

让 Jev 在开源 Minecraft 兼容世界里决定下一步：采集、建造，搭起一个可以走进去的营地。你也能直接进入同一个世界玩。

</details>

### bugkiwi/turing-jail

<details><summary>README 발췌</summary>

Turing Jail is a three-level AI interrogation game powered by TypeSafe Jev System One. Write a statement, face the warden's verdict, and try to earn your release.

</details>

### check5004/decision-ai-explorer

<details><summary>README 발췌</summary>

Jev・Microsoftなど5つの判断モデルを、同じ入力で並列比較する日本語の1ページアプリです。6つの架空の業務・ゲーム例を編集し、日本語の結果・確率・通信込み所要時間・API返却料金をモデル別に確認できます。

</details>

### codaaiteam/jev-wikiracer

<details><summary>README 발췌</summary>

You vs Jev — race across Wikipedia. From the same start article, you and Jev both try to reach a target article using only in-article links. You click; Jev — TypeSafe AI's System One decision model — makes one real call per hop, picking the link closest to the target out of dozens. First to the targ

</details>

### collt8080/word-game

<details><summary>README 발췌</summary>

Turso DB 및 국립국어원 표준국어대사전 Open API, TypeSafe Jev AI를 연동한 한국어 끝말잇기 게임입니다. Home Assistant(Pyscript) 음성 게임과 로컬 터미널 테스트를 모두 지원합니다.

</details>

### dante01yoon/decision-model-arena

<details><summary>README 발췌</summary>

▶️ Full video: https://youtu.be/gJgY5NvBcBk · Short: https://youtube.com/shorts/taS6Smj8YxA

</details>

### Didixdan/jev-games-poc

<details><summary>README 발췌</summary>

A proof of concept using JEV (TypeSafe AI's System One model) as the decision engine for classic games. The AI doesn't generate text — it returns typed, probability-weighted choices that the game loop consumes directly.

</details>

### Dimda/language-wall

<details><summary>README 발췌</summary>

Made by @p-kyrylo and @dimda, pair vibe coded with Claude Code at one keyboard. Every commit was a joint effort, even though git only shows one author. @p-kyrylo と @dimda の2人で制作。 1台のキーボードで Claude Code とペアでバイブコーディングしました。git のコミット作者は1人ですが、 すべて2人の共同作業です。

</details>

### drilonademaj-ci/jev-snake

<details><summary>README 발췌</summary>

A Snake game where TypeSafe's Jev model picks every move, with live latency and cost on screen.

</details>

### Ewen2015/i-shoot-rock

<details><summary>README 발췌</summary>

&gt; 截图是一局结算。右边那栏默认收着，这里展开来看：Jev 读出「这人爱出布」（55%）， &gt; 于是出剪刀赢了这一局。

</details>

### FLX-20/crossy-road-jev

<details><summary>README 발췌</summary>

A Crossy Road clone that runs in your browser. Play it yourself with the keyboard or touch, or watch Jev (TypeSafe jev-latest) play it in real time. The world keeps moving while Jev thinks, so both its decisions and its speed count.

</details>

### gbesse/jev-bluffcall

<details><summary>README 발췌</summary>

A local two-truths-and-a-lie party game where people bluff and Jev makes one finite choice.

</details>

### gmaldo/jevplaystruco

<details><summary>README 발췌</summary>

Truco Argentino contra una IA — juego 1 vs 1 (Humano vs Jev) en el navegador, con un motor de decisiones que expone cada razonamiento del rival en vivo.

</details>

### hectorlcastro09/jev-torneo-animales

<details><summary>README 발췌</summary>

A small local game built to feel how fast Jev — TypeSafe's System One model — makes typed decisions. Up to 2,569 animals (land, flying and marine) fight one on one; the winner stays on and faces the next challenger until one champion is left. Every fight is decided by Jev.

</details>

### ismailbanouigu/trolley-mirror

<details><summary>README 발췌</summary>

Trolley Mirror is a blind framing experiment that compares a player's trolley-problem decisions with Jev, Pollinations' typed decision-intelligence model. Six decisions contain three hidden pairs: the facts stay the same while their order and emphasis change. The final mirror reveals whether the pla

</details>

### JaviMaligno/sport-from-motion

<details><summary>README 발췌</summary>

¿Puede un modelo reconocer un deporte de equipo solo por cómo se mueven los jugadores, sin campo, líneas, superficie, balón ni equipamiento? Es el experimento hermano de Where's the ball?.

</details>

### jensabrahamsson/tokyo-arcade-1982

<details><summary>README 발췌</summary>

Seven classic arcade cabinets from the golden age, rebuilt in TypeScript with authentic 1982 flavor: CRT scanlines, synthesized chiptune sound, coin drops and a Japanese arcade hall atmosphere. Play solo or challenge your friends on the same LAN.

</details>

### jjjjahaahaa/c-se

<details><summary>README 발췌</summary>

Ein lokal laufender Assistent, der per Bildschirmaufnahme Blackjack-Karten erkennt, nach dem Hi-Lo-System zählt und Spielzüge sowie Einsätze empfiehlt. Er funktioniert mit einem eigenen Mock-Casino (Entwicklungs- und Testumgebung) und mit dem Demo-Modus (Spielgeld) von Online-Casinos.

</details>

### lsz05/arena_jev

<details><summary>README 발췌</summary>

Jev-like decision models (TypeSafe Jev, and open models that serve POST /v1/systemone) play games against each other, so their abilities can be compared by results. The current game is 4-player UNO.

</details>

### lypsoty112/decision-model-racers

<details><summary>README 발췌</summary>

A cel-shaded 3D kart racer built with Bun, React, Vite, and three.js. It doubles as a testbed for comparing decision models: every racer, human or bot, drives through the same observation and controls contract.

</details>

### Lypt1x/rbxts-jev

<details><summary>README 발췌</summary>

Typed decisions for Roblox games, powered by TypeSafe's Jev model.

</details>

### manicman1999/matchue-2048

<details><summary>README 발췌</summary>

Two models play 2048 through OpenRouter, and every move is logged with its latency and cost.

</details>

### michaelmld/snake-jev

<details><summary>README 발췌</summary>

Snake played by TypeSafe's Jev model, with a live panel that shows every call to Jev: the state sent, the question asked, and Jev's answer with its probabilities.

</details>

### muratcanberber/JEV-TheFishGame

<details><summary>README 발췌</summary>

A real-time multiplayer fish game where the AI literally decides through a language model. Every fish on the map asks Jev — a System One decision model — what to do next: flee, hunt, seek food, or roam. You steer your own fish with the mouse and try to outsmart them.

</details>

### NethercraftMC5608/rsource

<details><summary>README 발췌</summary>

A Serious game engine built in Rust to express my vision.

</details>

### nguyendnam/Jev-Caro

<details><summary>README 발췌</summary>

Game Caro 15 × 15: Bạn cầm X, Jev cầm O. Bạn đi trước, nối ít nhất năm quân theo hàng ngang, dọc hoặc chéo để thắng. Không áp dụng luật cấm hay luật chặn hai đầu cho hàng năm.

</details>

### pedroarruda07/jev-plays-tetris

<details><summary>README 발췌</summary>

A responsive TypeScript Tetris game with an independent, typed game engine.

</details>

### pmotley1/2TD-Venom

<details><summary>README 발췌</summary>

Ranks NFL players by their chance to score 2+ touchdowns in a week.

</details>

### poojaverma-me/wildwood

<details><summary>README 발췌</summary>

A voice-controlled survival sandbox

</details>

### projectpuppeteerai-cpu/gossipnet-ai-npc

<details><summary>README 발췌</summary>

プレイヤーが話しかける前に、セリフはもう出来ている。

</details>

### rchovatiya88/cyber-breach-jev

<details><summary>README 발췌</summary>

An infinite 3D arcade cyberpunk arena shooter built with Three.js and powered by Jev—the sub-100ms "System One" decision model developed by TypeSafe AI (released September 2026).

</details>

### Rodert/JevPlayer

<details><summary>README 발췌</summary>

基于 TypeSafe Jev API 的静态游戏站点。

</details>

### samchan/couchside

<details><summary>README 발췌</summary>

A phone + TV party game for homes and small groups: birthdays, youth nights, family dinners. Guests scan a QR code, answer questions on their phones, then everyone votes together at the TV. No app, no accounts, and it runs on Cloudflare's free plan.

</details>

### Sayangenri/jev-adventure-game

<details><summary>README 발췌</summary>

A visual AI-powered text adventure where every outcome is decided by Jev — TypeSafe's structured decision model. No random dice, no pre-written paths. Jev reads the full game state and picks what happens.

</details>

### seiner69/tetris-realtime-ai

<details><summary>README 발췌</summary>

在本机浏览器中观察 AI 自动玩俄罗斯方块。默认使用本地搜索，无需模型账号；也可接入 TypeSafe Jev，让模型在本地验证过的落点中选择，再由同一个控制器逐步执行。

</details>

### sergeville/HangmanGame

<details><summary>README 발췌</summary>

A Rust desktop Hangman game with 200 words arranged into ten approximate difficulty levels. Guess the hidden word before you run out of lives. For the probability model and decision-model boundaries, see Hangman: Probability, Information Gain, and JeV.

</details>

### sinakm/ai-playground

<details><summary>README 발췌</summary>

One small, reproducible project per week with a new AI model that is fun to watch. Episodes are grouped by series; each series folder holds numbered episode folders. Each episode runs on its own: clone the repo, open the folder, follow its README.

</details>

### SrPio/jev-role-game

<details><summary>README 발췌</summary>

RPG pixel art 8-bit donde los NPC toman decisiones con Jev (TypeSafe) vía Vercel AI Gateway, o con Laya, su alternativa open source autoalojada. Jev no genera diálogo: recibe un estado tipado y devuelve choice + probabilities + confidence, y el juego ejecuta esa decisión. 5 capítulos, 4 misiones sec

</details>

### SvirepyiBambr/pollinations-jev-jury

<details><summary>README 발췌</summary>

A one-call startup-idea jury built on the Pollinations Jev decision endpoint (POST /alpha/decisions, model typesafe/jev-1.13), submitted for quest #15722.

</details>

### Tebogo11/jevchessbattles

<details><summary>README 발췌</summary>

JEV Arena is a browser-based chess simulator where two independent players, each with their own name and objective, compete against each other in real time. Instead of one engine controlling both sides, the app gives each side its own context, legal-move constraints, and decision source, so the matc

</details>

### wesley1681/dungeon-llm

<details><summary>README 발췌</summary>

以本機或 API LLM 驅動的 D&amp;D 5e 文字 TRPG，包含探索、NPC 對話、任務與格狀戰鬥。

</details>

### yanjieZJU/ROOMMATE.EXE

<details><summary>README 발췌</summary>

一个由 Jev 判断驱动的七日像素生活模拟。你和 Jev 室友住在同一套房屋剖面中：你直接移动、使用物品并安排生活，Jev 则在每个真实可执行的生活动作间使用 Choice 自主判断。第七晚，双方秘密决定续租还是搬走。

</details>

### yukihataaa/jev-turtle-soup

<details><summary>README 발췌</summary>

Jevの型付き判断を使って遊ぶ、シンプルな水平思考クイズです。自由文で質問や真相の推測を送ると、Jevが「はい」「いいえ」「関係ありません」を判定します。重要な質問にはヒント表示を付け、真相をほぼ言い当てるとクリアになります。

</details>

### MarcosSete/jev-doom

<details><summary>README 발췌</summary>

Confidence-aware NPC decision system built with ViZDoom and TypeSafe Jev.

</details>

### scavin/Jev-2048

<details><summary>README 발췌</summary>

Watch Jev play 2048 automatically, in the new dashboard or the original game window.

</details>
