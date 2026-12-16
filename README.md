<img src="docs/readme/banner.png" width="100%" alt="L-POT — 간·폐 CT 이미지의 AI 기반 진단 보조 및 3D 시각화 시스템. 학생설계융합수업 경진대회 대상, 설계교과목 성과전시회 우수상, 화면 기능 시험 12개 모두 통과">

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?logo=qt&logoColor=white) ![pydicom](https://img.shields.io/badge/pydicom-555555) ![trimesh](https://img.shields.io/badge/trimesh-555555)

**한국어** | [English](README.en.md)

</div>

> [!IMPORTANT]
> 학술 목적의 설계 수업 프로젝트입니다. 의료기기가 아니며 임상 판독을 대신하지 않습니다.

## 한눈에 보기

<table>
<tr><th width="110" align="left">기획 의도</th><td>AI가 CT에서 결절 여부 · 위치를 찾아, 환자가 CT와 3D로 참고할 수 있게 하자</td></tr>
<tr><th align="left">기간 · 인원</th><td>2025.03 ~ 11 (28주) · 1학기 6인 · 2학기 5인 · 융합설계</td></tr>
<tr><th align="left">기술 스택</th><td>Python · PyTorch · pydicom · trimesh · PyQt6 · MS Project</td></tr>
<tr><th align="left">내 역할</th><td><b>1학기 PM + CT 데이터 수집 · 전처리 참여 → 2학기 QA (품질 · 위험 · 시험)</b></td></tr>
<tr><th align="left">주요 결과</th><td>1학기 폐 CT → 2학기 <b>간 CT까지</b> 확장<br>2학기 QA로 화면 기능 12개를 시험 → <b>모두 통과</b><br>학생설계융합수업 경진대회 <b>대상</b> (2025-2) · 설계교과목 성과전시회 <b>우수상</b> (2025-1, PM을 맡은 학기)</td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-하나">무엇을 하나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-결과와-한계">결과와 한계</a> ·
<a href="#5-리뷰">리뷰</a> ·
<a href="#실행-방법">실행 방법</a>
</p>

## 1. 왜 만들었나

폐암 · 간암은 조기 진단이 중요하지만, 환자는 판독을 기다리는 동안 자기 상태를 알기 어렵습니다.

그래서 **환자가 자기 CT를 올려 3D로 보고, 결절 의심 부위를 참고할 수 있는 프로그램**을 만들었습니다.

| 문제 | 해결 방향 |
|---|---|
| 의학 용어 위주의 판독지와 흑백 CT만으로는 환자가 이해하기 어려움 | 흑백 CT를 **3D 모델**로 바꿔 보여 줌 |
| 기존 AI 판독 솔루션은 대부분 의료진용 | 환자가 **자기 CT 파일**(DICOM, 의료 영상 표준 형식)을 올려 확인 |
| 결과를 기다리는 동안 이상 부위를 알 수 없음 | AI가 **결절 의심 부위**를 찾아 표시 — 진단을 대신하지 않는 참고용 |

## 2. 무엇을 하나

| 기능 | 하는 일 | 기술 |
|---|---|---|
| CT 올리기 | 폐 · 간 모드를 고르고 CT 파일(DICOM ZIP)을 올림 | pydicom |
| 3D 재구성 | CT 단면을 쌓아 3D 모델로 만듦 | trimesh |
| 결절 의심 부위 표시 | AI가 3D 데이터에서 결절 의심 부위를 찾아 빨간 점으로 표시 | PyTorch |
| 결과 화면 | 3D를 돌려 보고, 2D 단면을 슬라이더로 넘겨 봄 | PyQt6 |

<p align="center"><img src="docs/readme/demo.gif" width="760" alt="폐 CT 파일을 올리면 3D와 결절 의심 부위가 나오고, 간 CT도 같은 방식으로 분석한 뒤 3D를 돌려 보고 2D 단면을 넘겨 보는 시연"></p>

<p align="center"><b>CT 파일을 올리면 3D와 결절 의심 부위가 나옵니다 (약 2배속)</b><br>폐 CT 분석 → 간 CT 분석 → 3D 회전 · 확대 → 2D 단면 넘겨 보기</p>

## 3. 어떻게 만들었나

두 학기에 걸쳐 만들었고, 학기마다 다른 역할을 맡았습니다.

<img src="docs/readme/two_semesters.png" width="100%" alt="1학기는 6인 팀에서 PM과 CT 데이터 수집 · 전처리 참여로 폐 CT 결절 탐지와 3D 시각화를 만들어 성과전시회 우수상, 2학기는 5인 팀에서 QA로 간 CT까지 넓힌 데스크톱 프로그램을 만들어 경진대회 대상">

만드는 흐름에서 내가 맡은 부분은 아래와 같습니다.

```mermaid
flowchart LR
    subgraph QA["2학기 QA · 간 CT까지 넓힌 흐름 전체를 시험"]
        direction LR
        A[CT 데이터셋 수집<br/>공개 폐 CT · TCIA] --> B[DICOM 전처리<br/>pydicom]
        B --> C[AI 결절 탐지 모델<br/>PyTorch]
        C --> D[결과 화면<br/>trimesh · PyQt6]
    end
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    class A mine
    class B shared
    style QA fill:none,stroke:#C8322B,stroke-width:2px,color:#C8322B
```

<sub>빨간 굵은 테두리 = 1학기에 내가 맡은 부분, 빨간 점선 = 팀원과 함께, 바깥 테두리 = 2학기 QA로 시험한 범위</sub>

### 내가 한 일

<table>
<tr><th width="110" align="left">1학기<br>PM</th><td>
<b>MS Project</b>(일정 관리 도구)로 담당 · 기한을 나눠 관리했습니다.<br>
기간이 짧아 <b>AI 정확도 · 처리 로직을 먼저</b>, 디자인은 뒤로 두었습니다.<br>
진행 보고서로 방향을 먼저 맞춰, 팀원이 맡은 일에 집중하게 했습니다.<br>
공개 저장소(TCIA)의 익명 폐 CT를 모으고 전처리에 참여했습니다.
</td></tr>
<tr><th align="left">2학기<br>QA</th><td>
<b>품질 · 위험 관리 계획서</b>를 썼습니다 (1학기 위험 평가표 재평가).<br>
기대 결과를 먼저 적고 <b>화면 기능 12개를 시험</b>했습니다.<br>
팀이 낸 모델 성능 수치를 결과서와 대조했습니다.<br>
학생설계융합수업 심사에서 발표했습니다.
</td></tr>
</table>

### 가장 신경 쓴 일: 넓힌 기능이 처음 정한 대로 동작하는가

<img src="docs/readme/unit_test.png" width="100%" alt="화면 기능 시험 — 버튼 작동, CT 올리기, 3D 시각화, 전처리, AI 분석, 결과 출력 여섯 묶음에 두 항목씩, 12개를 시험해 모두 통과">

<table>
<tr><th width="110" align="left">상황</th><td>폐 CT용이던 프로그램을 간 CT까지 넓히면서 화면과 처리 흐름이 바뀌었습니다</td></tr>
<tr><th align="left">한 일</th><td>요구사항 분석서 · 상세 설계서를 기준으로 <b>시험 항목 12개와 기대 결과를 먼저 적고</b>(단위 시험 계획서), 프로그램을 실행해 하나씩 확인했습니다(단위 시험 결과서)<br>버튼 위치와 조작감도 '내가 사용자라면' 하고 살폈습니다</td></tr>
<tr><th align="left">결과</th><td><b>12개 모두 통과</b> (중요도 상 10개 · 중 2개, 시험 기간 2025.11.09 ~ 11.13)</td></tr>
</table>

## 4. 결과와 한계

<img src="docs/readme/screens.png" width="100%" alt="왼쪽은 3D 뷰어와 결과 요약 화면으로 빨간 점이 결절 의심 부위, 오른쪽은 슬라이더로 CT 단면을 넘겨 보는 2D 뷰어">

| 항목 | 결과 |
|---|---|
| 범위 | 1학기 폐 CT → 2학기 **간 CT까지** 확장, 실행 파일(exe)로 묶은 데스크톱 프로그램 |
| 화면 기능 시험 | **12개 모두 통과** (2학기 QA) |
| 수상 | 학생설계융합수업 경진대회 **대상** (2025-2) · 설계교과목 성과전시회 **우수상** (2025-1) |

> [!WARNING]
> **한계** — 진단이 아닌 참고용이어서, 화면에 "본 시스템은 임상 판독을 대체하지 않습니다"를 늘 표시합니다. 모델 정확도는 팀이 발표한 값이 있지만, 학기마다 재는 기준이 달라 두 학기를 나란히 비교할 수 없습니다. QA로서 이 수치는 결과서와 대조했고, 다시 재지는 않았습니다. → [자세한 기록](docs/상세_설명.md)

## 5. 리뷰

1학기 PM으로는 기간이 짧아 AI 정확도와 처리 로직을 먼저, 디자인은 그다음으로 두며 **중요도를 따져 일정을 짜는 법**을 배웠습니다. 2학기 QA로는 **쓰는 사람의 눈으로 시험하는 법**을 익혔습니다.

**다시 한다면** QA로서 성능을 잴 기준부터 팀과 정해, 학기마다 같은 기준으로 비교하겠습니다.

## 실행 방법

```bash
git clone https://github.com/MoriochoRadio/AILungandLiver.git
cd AILungandLiver
git lfs pull                        # 모델 가중치 2개 (각 54MB)
pip install -r requirements.txt
python dashboard_main.py            # 데스크톱 창이 열립니다 (Python 3.12에서 확인)
```

<sub>2025년 12월 발표 때의 코드를 그대로 보존한 레포입니다. CT 파일(DICOM ZIP)은 들어 있지 않습니다.</sub>

## 더 보기

| 문서 | 내용 |
|---|---|
| [자세한 설명](docs/상세_설명.md) | 이전 README 전체 (문제 정의 · 기존 솔루션 비교 · 시스템 설계 · 모델 구조 · 수치 기록 · 기술 선택 Q&A) |
| [내가 쓴 QA 문서](docs/deliverables_authored_by_kim_taekyoung.pdf) | 품질 관리 계획서 · 위험 관리 계획서 · 단위 시험 계획서 · 단위 시험 결과서 |
| [최종 보고서](docs/final_report_redacted.pdf) · [사용자 매뉴얼](docs/user_manual_redacted.pdf) | 팀 산출물 (이름을 가린 판) |
| [발표 자료](docs/presentation_redacted.pptx) | 최종 발표 PPT |
| [LungCT3DNoduleAI](https://github.com/MoriochoRadio/LungCT3DNoduleAI) | PM을 맡은 1학기의 폐 CT 프로젝트 |

## 팀 T.O.P

| 역할 | 맡은 일 (2학기 · 5인) |
|---|---|
| PM | 제안서 · 개발 완료 보고서 · 일정 관리(MS Project) |
| PL | 초기 개발 기획서 · 요구사항 심사 · 통합 시험 |
| CM | 산출물 · 형상 관리 |
| **QA 김태경** | **품질 · 위험 관리 계획서 · 단위 시험 계획서 · 결과서** |
| ENG | 요구사항 분석서 · 설계서 · 사용자 매뉴얼 |

<sub>1학기는 6인 팀(PM 김태경) · 팀원 이름은 가렸습니다 · 건양대학교 의료IT공학과 2025 융합설계 · MIT License</sub>
