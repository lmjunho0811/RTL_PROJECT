# RTL 설계

조합회로, 순차회로, 유한 상태 머신(FSM)의 Verilog 예제와 Xcelium 시뮬레이션 결과입니다.

| 폴더 | 내용 |
| --- | --- |
| [0_SAMPLE_SCRIPT](0_SAMPLE_SCRIPT) | 시뮬레이션 스크립트 틀(`Makefile`, `run.tcl`, `clean.tcl`) |
| [3_COMB_LOGIC](3_COMB_LOGIC) | MUX, 인코더, 디코더, 비교기, 3-상태 버스 |
| [4_SEQ_LOGIC](4_SEQ_LOGIC) | D 래치, 레지스터, 주파수 분주기, 시프트 레지스터, 레지스터 맵 |
| [5_FSM](5_FSM) | 무어 머신 3종, 밀리 머신 |

회로 폴더마다 설계 파일, 테스트벤치(`tb_*.v`), 실행 스크립트, 시뮬레이션 로그가 있습니다.

강의 자료: [D5 조합회로](https://github.com/siliconground/SoC_102/blob/main/0_DOCS/1_EDU_REF/1_DESIGN/SoC102_D5.pptx), [D6 순차회로](https://github.com/siliconground/SoC_102/blob/main/0_DOCS/1_EDU_REF/1_DESIGN/SoC102_D6.pptx), [D7 FSM](https://github.com/siliconground/SoC_102/blob/main/0_DOCS/1_EDU_REF/1_DESIGN/SoC102_D7.pptx)
