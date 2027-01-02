# 배치배선

게이트 넷리스트의 셀을 배치하고 배선해 레이아웃으로 만드는 단계입니다. 카운터를 예제로 한 Innovus 입력 파일이 있습니다.

| 폴더 | 내용 |
| --- | --- |
| [0_DOCS](0_DOCS) | 실습 안내서 링크 |
| [1_LIB](1_LIB) | 표준 셀 라이브러리(`.lib`)와 셀 모델(`.v`) |
| [2_CONSTRAINTS](2_CONSTRAINTS) | 합성에서 나온 타이밍 제약(SDC) |
| [3_LEF](3_LEF) | 셀 크기, 핀 위치, 배선층 정보 링크 |
| [4_CAP_TABLE](4_CAP_TABLE) | 배선 저항·정전용량 계산표 링크 |
| [5_QRC_TECH](5_QRC_TECH) | 기생 성분(RC) 추출용 기술 파일 링크 |
| [6_GLN](6_GLN) | 게이트 넷리스트(Gate-Level Netlist) |
| [7_APR](7_APR) | 카운터 타이밍 분석 조건(`sample.view`), 스톱워치 핀 배치 예제(`pins.io`) |

Cortex-M0 SoC 배치배선은 학교 서버에서 실습했고, 설계 파일은 수업 자료라 올리지 않았습니다.

강의 자료: [I3 자동 배치배선](https://github.com/siliconground/SoC_102/blob/main/0_DOCS/1_EDU_REF/2_IMPLEMENTATION/SoC102_I3.pptx)
