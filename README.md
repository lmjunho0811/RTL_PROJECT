# RTL_PROJECT

RTL-to-GDSII Design and Implementation Project

Verilog RTL 설계와 시뮬레이션에서 시작해 합성, 논리 등가성 검사, 배치배선으로 이어지는 RTL-to-GDSII 설계 흐름을 단계별로 실습하는 프로젝트입니다.

## 안녕하세요

반도체 설계를 공부하며 직접 실습한 내용을 정리한 저장소입니다. SoC의 기본이 되는 조합회로, 순차회로, FSM을 Verilog로 다루며 Xcelium으로 시뮬레이션했고, Genus 합성과 Innovus 배치배선을 실습했습니다. 폴더는 RTL 설계, 시뮬레이션, 합성, 논리 등가성 검사, 배치배선의 RTL-to-GDSII 흐름 순서로 구성했습니다.

## 구성

| 단계 | 폴더 | 내용 |
| --- | --- | --- |
| 참고 문서 | [0_DOCS](0_DOCS) | 강의 자료, 실습 교재, 기술 문서 정리 완료 |
| RTL 설계 | [1_RTL](1_RTL) | Verilog 조합회로, 순차회로, FSM 시뮬레이션과 파형 확인 완료 |
| 시뮬레이션 | [2_SIM](2_SIM) | Xcelium으로 파이프라인 회로 시뮬레이션 완료 |
| 합성 | [3_SYN](3_SYN) | 제약 조건(SDC)과 Tcl 예제 정리, 제공된 Cortex-M0 시스템 넷리스트를 포함한 SoC 최상위 설계를 Genus로 합성하고 타이밍·면적·전력 보고서 생성 완료 |
| 논리 등가성 검사 | [4_EC](4_EC) | Conformal로 합성과 배치배선 전후 회로의 논리 비교 완료 |
| 배치배선 | [5_APR](5_APR) | GPDK045 공정의 Cortex-M0 SoC 실습, Innovus로 P&R 완료 |

### RTL 예제

- **조합회로:** [MUX](1_RTL/3_COMB_LOGIC/1_MUX), [Encoder](1_RTL/3_COMB_LOGIC/2_ENCODER), [Decoder](1_RTL/3_COMB_LOGIC/3_DECODER), [Comparator](1_RTL/3_COMB_LOGIC/4_COMPARATOR), [3-State Bus 3종](1_RTL/3_COMB_LOGIC/5_THREE_STATE_BUS)
- **순차회로:** [D Latch](1_RTL/4_SEQ_LOGIC/1_LATCH), [Register](1_RTL/4_SEQ_LOGIC/2_REGISTER), [Frequency Divider](1_RTL/4_SEQ_LOGIC/3_FREQ_DIVIDER), [Shift Register](1_RTL/4_SEQ_LOGIC/4_SHIFT_REGISTER), [Register Map](1_RTL/4_SEQ_LOGIC/5_REGISTER_MAP)
- **FSM:** [Moore Machine 3종](1_RTL/5_FSM/1_MOORE_MACHINE), [Mealy Machine](1_RTL/5_FSM/2_MEALY_MACHINE)

## 개발 환경

Linux 서버에서 실습했습니다. 아래 표는 Cadence의 설계 구현(DDI)과 사인오프(SSV) 흐름을 기준으로 각 설계 단계에 쓰이는 도구를 정리한 것입니다.

### 설계 도구

| 단계 | 도구 | 용도 |
| --- | --- | --- |
| RTL 시뮬레이션 | [Cadence Xcelium](https://www.cadence.com/en_US/home/tools/system-design-and-verification/simulation-and-testbench-verification/xcelium-simulator.html) | Verilog 컴파일과 논리 시뮬레이션 |
| 파형 확인 | [Cadence SimVision](https://www.cadence.com/en_US/home/tools/system-design-and-verification/ai-driven-verification/verisium-debug.html) | 시뮬레이션 파형 분석 |
| 합성 | [Cadence Genus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/synthesis/genus-synthesis-solution.html) | 제약 조건에 맞춰 RTL을 게이트 넷리스트로 변환 |
| 논리 등가성 검사 | [Cadence Conformal](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/conformal-technologies.html) | 합성과 배치배선 전후 회로의 논리 비교 |
| 배치배선 | [Cadence Innovus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/soc-implementation-and-floorplanning/innovus-plus-synthesis-implementation-system.html) | Floorplan, Power Plan, Placement, CTS, Routing |
| 타이밍 분석 | [Cadence Tempus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/silicon-signoff/tempus-timing-signoff-solution.html) | 배선 후 정적 타이밍 분석(STA) |
| 전력 분석 | [Cadence Voltus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/silicon-signoff/voltus-ic-power-integrity-solution.html) | 전력 소모와 IR Drop 분석 |
| 레이아웃 | [Cadence Virtuoso](https://www.cadence.com/en_US/home/tools/custom-ic-analog-rf-design/virtuoso-ai-studio.html) | GDS 병합과 레이아웃 확인 |
| FPGA 구현 | [AMD Vivado](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vivado.html) | FPGA용 합성과 구현 |

### 개발·참조 환경

| 구분 | 도구 | 용도 |
| --- | --- | --- |
| 서버 접속 | [MobaXterm](https://mobaxterm.mobatek.net/) | Linux 설계 서버 원격 접속 |
| Linux 환경 | [WSL](https://learn.microsoft.com/ko-kr/windows/wsl/install) | Windows에서 Linux 실행 |
| 웹 시뮬레이션 | [EDA Playground](https://www.edaplayground.com/) | 웹 브라우저에서 Verilog 시뮬레이션 |
| 편집기 | [Visual Studio Code](https://code.visualstudio.com/) | 코드와 문서 편집 |
| 버전 관리 | [Git](https://git-scm.com/), [GitHub](https://github.com/) | 변경 이력 관리와 저장소 공개 |
| 문서 작성 | [Markdown Guide](https://www.markdownguide.org/) | Markdown 문법 참고 |

## 출처와 라이선스

- 예제 코드와 실습 파일 출처: [SoC_102](https://github.com/siliconground/SoC_102) 수업 저장소
- 라이선스: [GPL v3](LICENSE)
