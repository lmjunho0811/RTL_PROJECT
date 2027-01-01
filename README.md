# RTL_PROJECT

RTL-to-GDSII Design and Implementation Project

Verilog RTL 시뮬레이션, Genus 합성, Innovus 배치배선을 실습하고 정리했습니다.

## 안녕하세요

반도체 설계를 공부하며 실습한 내용을 모은 저장소입니다. 조합회로, 순차회로, FSM 예제를 Xcelium으로 시뮬레이션했고, Genus로 합성을, Innovus로 Floorplan부터 CTS까지의 배치배선을 실습했습니다.

## 구성

| 단계 | 폴더 | 내용 |
| --- | --- | --- |
| 참고 문서 | [0_DOCS](0_DOCS) | 강의 자료와 기술 문서 정리 완료 |
| RTL 설계 | [1_RTL](1_RTL) | 조합회로 7개, 순차회로 5개, FSM 4개 시뮬레이션 완료 |
| 시뮬레이션 | [2_SIM](2_SIM) | 파이프라인 예제 시뮬레이션 완료 |
| 합성 | [3_SYN](3_SYN) | Genus 합성 실습 완료 |
| 논리 등가성 검사 | [4_EC](4_EC) | Conformal로 합성 전후 회로의 논리를 비교하는 단계 |
| 배치배선 | [5_APR](5_APR) | Innovus로 Floorplan, Power Plan, Placement, CTS 실습 완료 |

### RTL 예제

- **조합회로:** [MUX](1_RTL/3_COMB_LOGIC/1_MUX), [Encoder](1_RTL/3_COMB_LOGIC/2_ENCODER), [Decoder](1_RTL/3_COMB_LOGIC/3_DECODER), [Comparator](1_RTL/3_COMB_LOGIC/4_COMPARATOR), [3-State Bus 3종](1_RTL/3_COMB_LOGIC/5_THREE_STATE_BUS)
- **순차회로:** [D Latch](1_RTL/4_SEQ_LOGIC/1_LATCH), [Register](1_RTL/4_SEQ_LOGIC/2_REGISTER), [Frequency Divider](1_RTL/4_SEQ_LOGIC/3_FREQ_DIVIDER), [Shift Register](1_RTL/4_SEQ_LOGIC/4_SHIFT_REGISTER), [Register Map](1_RTL/4_SEQ_LOGIC/5_REGISTER_MAP)
- **FSM:** [Moore Machine 3종](1_RTL/5_FSM/1_MOORE_MACHINE), [Mealy Machine](1_RTL/5_FSM/2_MEALY_MACHINE)

## 개발 환경

Linux 서버에서 실습했습니다. 아래는 각 설계 단계에 쓰이는 도구입니다.

| 단계 | 도구 |
| --- | --- |
| RTL 시뮬레이션 | [Cadence Xcelium](https://www.cadence.com/en_US/home/tools/system-design-and-verification/simulation-and-testbench-verification/xcelium-simulator.html) |
| 파형 확인 | Cadence SimVision |
| 합성 | [Cadence Genus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/synthesis/genus-synthesis-solution.html) |
| 논리 등가성 검사 | [Cadence Conformal](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/conformal-technologies.html) |
| 배치배선 | [Cadence Innovus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/soc-implementation-and-floorplanning/innovus-plus-synthesis-implementation-system.html) |
| 버전 관리 | [Git](https://git-scm.com/), [GitHub](https://github.com/) |

## 출처와 라이선스

- 예제 코드와 실습 파일 출처: [SoC_102](https://github.com/siliconground/SoC_102) 수업 저장소
- 라이선스: [GPL v3](LICENSE)
