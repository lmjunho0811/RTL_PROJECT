# RTL_PROJECT

RTL-to-GDSII Design and Implementation Project

Verilog RTL 시뮬레이션부터 시작해 합성, 배치배선을 거쳐 칩 레이아웃(GDSII)을 만드는 과정을 단계별로 실습하고 기록합니다.

## 안녕하세요

반도체 설계를 공부하면서 실습 과정과 결과를 모아 가는 저장소입니다. 조합회로와 순차회로 같은 기본 블록을 먼저 익히고, 같은 흐름으로 합성과 배치배선까지 이어 갈 계획입니다.

## 구성

| 단계 | 폴더 | 내용 | 상태 |
| --- | --- | --- | --- |
| 참고 문서 | [0_DOCS](0_DOCS) | 강의 자료와 기술 문서 목록 | 정리 |
| RTL 설계 | [1_RTL](1_RTL) | 조합회로 7개, 순차회로 5개, FSM 4개 | 시뮬레이션 실행 |
| 시뮬레이션 | [2_SIM](2_SIM) | 파이프라인 예제 | 시뮬레이션 실행 |
| 합성 | [3_SYN](3_SYN) | 합성 스크립트, 제약 조건, 카운터 예제 | 실습 파일 준비 |
| 논리 등가성 검사 | [4_EC](4_EC) | 합성 전후 회로 비교 | 예정 |
| 배치배선 | [5_APR](5_APR) | 자동 배치배선 | 예정 |

### RTL 예제

- **조합회로:** [MUX](1_RTL/3_COMB_LOGIC/1_MUX), [Encoder](1_RTL/3_COMB_LOGIC/2_ENCODER), [Decoder](1_RTL/3_COMB_LOGIC/3_DECODER), [Comparator](1_RTL/3_COMB_LOGIC/4_COMPARATOR), [3-State Bus 3종](1_RTL/3_COMB_LOGIC/5_THREE_STATE_BUS)
- **순차회로:** [D Latch](1_RTL/4_SEQ_LOGIC/1_LATCH), [Register](1_RTL/4_SEQ_LOGIC/2_REGISTER), [Frequency Divider](1_RTL/4_SEQ_LOGIC/3_FREQ_DIVIDER), [Shift Register](1_RTL/4_SEQ_LOGIC/4_SHIFT_REGISTER), [Register Map](1_RTL/4_SEQ_LOGIC/5_REGISTER_MAP)
- **FSM:** [Moore Machine 3종](1_RTL/5_FSM/1_MOORE_MACHINE), [Mealy Machine](1_RTL/5_FSM/2_MEALY_MACHINE)

## 작업 내역

| 날짜 | 내용 |
| --- | --- |
| 2026-09-30 | 프로젝트 폴더 구성 |
| 2026-09-30 ~ 10-01 | 조합회로 예제 시뮬레이션 |
| 2026-10-02 ~ 10-03 | 순차회로 예제 시뮬레이션 |
| 2026-10-21 | FSM 예제, 파이프라인 예제 시뮬레이션 |
| 2026-10-28 | 합성 실습 파일 추가 |

## 개발 환경

실습은 Linux 서버에서 Cadence 도구로 진행합니다. 사용 여부는 이 저장소의 실습 기준입니다.

| 단계 | 도구 | 사용 |
| --- | --- | --- |
| RTL 시뮬레이션 | Cadence Xcelium 22.03 | 사용 중 |
| 파형 확인 | Cadence SimVision | 사용 중 |
| 합성 | Cadence Genus | 예정 |
| 논리 등가성 검사 | Cadence Conformal | 예정 |
| 배치배선 | Cadence Innovus | 예정 |
| 버전 관리 | Git, GitHub | 사용 중 |

### 실행 방법

예제 폴더로 이동해 `make all`을 실행하면 컴파일, 설계 계층 구성(elaboration), 시뮬레이션이 차례로 진행됩니다. 이전 로그와 파형은 지워지므로 필요한 기록은 먼저 복사해 둡니다.

```sh
cd 1_RTL/3_COMB_LOGIC/1_MUX
make all
```

## 출처와 라이선스

RTL 예제 코드와 실습 스크립트는 수업 저장소 [SoC_102](https://github.com/siliconground/SoC_102)의 자료입니다. 여기에 테스트벤치의 파형 저장·신호 출력 코드와 일부 예제의 Makefile을 추가해 시뮬레이션했습니다. 예제 코드는 원본과 같은 [GPL v3](LICENSE)를 따릅니다.
