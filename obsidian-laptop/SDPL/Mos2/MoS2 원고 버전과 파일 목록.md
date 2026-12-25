# MoS2 원고 버전과 파일 목록

상위 노트: [[MoS2 PRC 논문 정리]]. 파일은 대화에서 받은 것들이라, 컴퓨터에 저장한 위치는 직접 적어두기.

- 저장 위치:

## 원고 버전

파일명 앞부분은 모두 `MoS2_PRC_SmallStructures_`.

| 버전 | 바뀐 내용 |
|---|---|
| revised_2 | 삼중지수 피팅 추가 |
| revised_3 | AFM, 라만 추가 |
| revised_4 | XPS 대신 문헌 근거로 서술 |
| revised_5 | 인용 서지와 문법 수정 |
| revised_6 | Table 1 (감쇠 모델 비교) |
| revised_7 | Table 2 (PRC 성능 비교) |
| revised_8 | 표 형식 통일 |
| revision_0722_1 | 새 그림에 맞춘 캡션, PRC 통계 문단 |
| revision_0722_2 | w_i 계산 방법 설명 |
| revision_0722_3 | 전체 검토 후 수정 |
| revision_0722_4 | Fig. 6d가 소자 3개 결과임을 반영 |
| revision_0722_5 | NMSE 등 수식을 식 형식으로, 번호 정리 |
| revision_0722_6 | 실험 방법에 PRC 절차, 인용 보완 |
| revision_0724_with_SI, SIcited | SI 작성과 본문 인용 |
| **revision_0724_final** | Eq. (4) 인용 보완, 빨간 글씨 제거 |

SI 파일: `MoS2_PRC_SmallStructures_SupportingInformation.docx` (Fig. S1 소자 3개 히트맵, Table S1)

## Origin용 데이터

| 파일 | 내용 |
|---|---|
| `Raman_denoised_forOrigin.xlsx` | 노이즈를 줄인 라만 |
| `AFM_008_best_forOrigin.xlsx` | AFM 008 높이 프로파일 |
| `rank04_devicetrend_forOrigin.xlsx` | 논문에 쓴 설정의 노드 수별 NMSE |
| `device_count_forOrigin.xlsx` | 히트맵 3개를 평균한 채널 수별 NMSE |
| `MoS2_revision_Origin_data.xlsx` | 리비전 그림 데이터 모음 |

위 두 NMSE 파일의 1dev / 2dev / 3dev는 실제 소자 수가 아니라 **파장 채널 수**다. 실제 소자 1~3 비교는 Fig. 6d와 Table S1.

## 히트맵 이름

- `rank04`: 정규화와 α 조합이 논문 설정과 같은 모델. 최고 −30.40 dB.
- `rank01`, `best2`: 숫자는 −30.44 dB로 조금 낮지만 논문에는 쓰지 않음.
