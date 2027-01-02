# 합성

RTL을 표준 셀로 이루어진 게이트 넷리스트로 바꾸는 단계입니다. 8비트 카운터를 예제로 한 Genus 입력 파일과 스크립트가 있습니다.

| 폴더 | 내용 |
| --- | --- |
| [0_DOCS](0_DOCS) | 실습 안내서 링크 |
| [1_LIB](1_LIB) | 표준 셀 라이브러리(`.lib`)와 셀 모델(`.v`), slow·fast 조건 |
| [2_CONSTRAINTS](2_CONSTRAINTS) | 타이밍 제약(SDC), 클럭 주기 10 ns |
| [3_SAMPLE_SCRIPT](3_SAMPLE_SCRIPT) | 합성 스크립트 예제 |
| [4_SAMPLE_RTL](4_SAMPLE_RTL) | 8비트 카운터 RTL |
| [5_SYN](5_SYN) | 카운터 합성 스크립트와 합성 작업 폴더 |

Cortex-M0 SoC 합성은 학교 서버에서 실습했고, 설계 파일은 수업 자료라 올리지 않았습니다.

강의 자료: [I1 합성](https://github.com/siliconground/SoC_102/blob/main/0_DOCS/1_EDU_REF/2_IMPLEMENTATION/SoC102_I1.pptx)
