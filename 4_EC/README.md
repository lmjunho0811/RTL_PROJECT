# 논리 등가성 검사

합성이나 배치배선을 거친 회로가 원래 RTL과 같은 논리인지 확인하는 단계입니다(LEC, Logic Equivalence Checking). 도구는 Cadence Conformal입니다.

카운터 예제에서 비교에 쓰는 파일은 다음과 같습니다.

| 구분 | 파일 |
| --- | --- |
| 기준 회로(Golden) | [counter.v](../3_SYN/4_SAMPLE_RTL/counter.v) |
| 비교할 회로(Revised) | [counter_netlist.v](../5_APR/6_GLN/0_SAMPLE/counter_netlist.v) |
| 표준 셀 라이브러리 | [slow_vdd1v0_basicCells.lib](../3_SYN/1_LIB/slow_vdd1v0_basicCells.lib) |

강의 자료: [I2 논리 등가성 검사](https://github.com/siliconground/SoC_102/blob/main/0_DOCS/1_EDU_REF/2_IMPLEMENTATION/SoC102_I2.pptx), [실습 안내서](https://github.com/siliconground/SoC_102/blob/main/3_SYN/0_DOCS/LAB_Instruction.pdf)
