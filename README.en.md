<img src="docs/readme/banner_en.png" width="100%" alt="L-POT — AI diagnosis support and 3D visualization for liver and lung CT. Grand Prize at the DYC project competition, Excellence Award at the design-course showcase, 12 of 12 screen function tests passed">

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?logo=qt&logoColor=white) ![pydicom](https://img.shields.io/badge/pydicom-555555) ![trimesh](https://img.shields.io/badge/trimesh-555555)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> This is a design-course project for academic purposes. It is not a medical device and does not replace clinical reading.

## At a glance

<table>
<tr><th width="130" align="left">Why</th><td>Let AI find whether and where there is a nodule in a CT, so patients can look at their own CT and a 3D view as a reference</td></tr>
<tr><th align="left">Period · team</th><td>Mar – Nov 2025 (28 weeks) · team of 6 in semester 1, team of 5 in semester 2 · Convergence Design</td></tr>
<tr><th align="left">Tech stack</th><td>Python · PyTorch · pydicom · trimesh · PyQt6 · MS Project</td></tr>
<tr><th align="left">My role</th><td><b>Semester 1: PM + took part in CT data collection and preprocessing → Semester 2: QA (quality · risk · testing)</b></td></tr>
<tr><th align="left">Key results</th><td>Lung CT in semester 1 → extended <b>to liver CT</b> in semester 2<br>As QA in semester 2, tested 12 screen functions → <b>all passed</b><br>Student-Designed Convergence Course (DYC) Project Competition, <b>Grand Prize</b> (2025-2) · Design-Course Showcase, <b>Excellence Award</b> (2025-1, the semester I was PM)</td></tr>
</table>

<p align="center">
<a href="#1-why-we-built-it">Why we built it</a> ·
<a href="#2-what-it-does">What it does</a> ·
<a href="#3-how-we-built-it">How we built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#how-to-run">How to run</a>
</p>

## 1. Why we built it

Early diagnosis matters for lung and liver cancer, but while patients wait for the reading they have little way to understand their own condition.

So we built **a program where patients upload their own CT, see it in 3D, and get suspected nodules marked as a reference.**

| Problem | Direction |
|---|---|
| Reports full of medical terms and grayscale CT are hard for patients to understand | Turn grayscale CT into a **3D model** |
| Existing AI reading solutions are mostly for medical staff | Patients upload **their own CT file** (DICOM, the standard medical imaging format) |
| No way to know the abnormal area while waiting for the result | AI finds and marks **suspected nodules** — a reference that does not replace diagnosis |

## 2. What it does

| Function | What it does | Tech |
|---|---|---|
| CT upload | Choose lung or liver mode and upload a CT file (DICOM ZIP) | pydicom |
| 3D reconstruction | Stacks the CT slices into a 3D model | trimesh |
| Suspected nodule marking | AI finds suspected nodules in the 3D data and marks them with red dots | PyTorch |
| Result screen | Rotate the 3D view, and slide through the 2D slices | PyQt6 |

<p align="center"><img src="docs/readme/demo.gif" width="760" alt="Demo: uploading a lung CT file shows the 3D view with suspected nodules, a liver CT is analyzed the same way, then the 3D view is rotated and the 2D slices are browsed"></p>

<p align="center"><b>Upload a CT file and the 3D view with suspected nodules appears (about 2× speed)</b><br>Lung CT analysis → liver CT analysis → rotate · zoom in 3D → browse 2D slices<br><sub>The captions in the recording are in Korean.</sub></p>

## 3. How we built it

We built it over two semesters, and I took a different role each semester.

<img src="docs/readme/two_semesters_en.png" width="100%" alt="Semester 1: team of 6, PM plus CT data collection and preprocessing, lung CT nodule detection and 3D view, Excellence Award. Semester 2: team of 5, QA, desktop program extended to liver CT, Grand Prize">

My part in the build flow is shown below.

```mermaid
flowchart LR
    subgraph QA["Semester 2 QA · tested the whole flow, extended to liver CT"]
        direction LR
        A[CT dataset collection<br/>public lung CT · TCIA] --> B[DICOM preprocessing<br/>pydicom]
        B --> C[AI nodule detection model<br/>PyTorch]
        C --> D[Result screen<br/>trimesh · PyQt6]
    end
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    class A mine
    class B shared
    style QA fill:none,stroke:#C8322B,stroke-width:2px,color:#C8322B
```

<sub>Thick red border = my part in semester 1, dashed red = done with teammates, outer border = the scope I tested as QA in semester 2</sub>

### What I did

<table>
<tr><th width="130" align="left">Semester 1<br>PM</th><td>
Managed owners and deadlines with <b>MS Project</b> (a scheduling tool).<br>
Time was short, so we put <b>AI accuracy and processing logic first</b> and design later.<br>
Used progress reports to agree on direction first, so teammates could focus on their own work.<br>
Collected anonymized lung CT from a public archive (TCIA) and took part in preprocessing.
</td></tr>
<tr><th align="left">Semester 2<br>QA</th><td>
Wrote the <b>quality and risk management plans</b> (re-assessed the semester 1 risk table).<br>
Wrote the expected results first, then <b>tested 12 screen functions</b>.<br>
Checked the model performance figures reported by the team against the result documents.<br>
Presented at the Student-Designed Convergence Course review.
</td></tr>
</table>

### What I cared about most: does the extended program still work as first specified?

<img src="docs/readme/unit_test_en.png" width="100%" alt="Screen function tests — six groups (buttons, CT upload, 3D view, preprocessing, AI analysis, result output), two items each, 12 of 12 passed">

<table>
<tr><th width="130" align="left">Situation</th><td>The program was built for lung CT; extending it to liver CT changed the screens and the processing flow</td></tr>
<tr><th align="left">What I did</th><td>Based on the requirements analysis and detailed design documents, I <b>wrote 12 test items and their expected results first</b> (unit test plan), then ran the program and checked them one by one (unit test report)<br>I also looked at button placement and feel, asking "what if I were the user?"</td></tr>
<tr><th align="left">Result</th><td><b>12 of 12 passed</b> (10 high-importance · 2 medium, test period 2025.11.09 – 11.13)</td></tr>
</table>

## 4. Results and limits

<img src="docs/readme/screens_en.png" width="100%" alt="Left: 3D viewer and result summary, red dots are suspected nodules. Right: 2D viewer with a slider for CT slices">

| Item | Result |
|---|---|
| Scope | Lung CT in semester 1 → extended **to liver CT** in semester 2, packaged as a desktop program (exe) |
| Screen function tests | **12 of 12 passed** (QA, semester 2) |
| Awards | DYC Project Competition, **Grand Prize** (2025-2) · Design-Course Showcase, **Excellence Award** (2025-1) |

> [!WARNING]
> **Limits** — This is a reference, not a diagnosis, so the screen always shows "This system does not replace clinical reading." The team reported model accuracy figures, but the measuring basis differed between the two semesters, so they cannot be compared side by side. As QA I checked those figures against the result documents and did not re-measure them. → [Detailed record](docs/details.en.md)

## 5. Review

As PM in semester 1, time was short, so I put AI accuracy and processing logic first and design after — and learned **to plan a schedule by weighing what matters most**. As QA in semester 2, I learned **to test through the eyes of the person using it**.

**If I did it again**, as QA I would first agree with the team on how to measure performance, and compare every semester on the same basis.

## How to run

```bash
git clone https://github.com/MoriochoRadio/AILungandLiver.git
cd AILungandLiver
git lfs pull                        # two model weight files (54MB each)
pip install -r requirements.txt
python dashboard_main.py            # opens a desktop window (checked on Python 3.12)
```

<sub>This repository preserves the code as it was at the December 2025 presentation. CT files (DICOM ZIP) are not included.</sub>

## More

| Document | Contents |
|---|---|
| [Detailed description](docs/details.en.md) | The full previous README (problem definition · comparison with existing solutions · system design · model structure · record of figures · technology choices Q&A) |
| [QA documents I wrote](docs/deliverables_authored_by_kim_taekyoung.pdf) | Quality management plan · risk management plan · unit test plan · unit test report (in Korean) |
| [Final report](docs/final_report_redacted.pdf) · [User manual](docs/user_manual_redacted.pdf) | Team deliverables (names redacted, in Korean) |
| [Presentation](docs/presentation_redacted.pptx) | Final presentation slides |
| [LungCT3DNoduleAI](https://github.com/MoriochoRadio/LungCT3DNoduleAI) | The semester 1 lung CT project, where I was PM |

## Team T.O.P

| Role | Work (semester 2 · team of 5) |
|---|---|
| PM | Proposal · completion report · schedule (MS Project) |
| PL | Initial development plan · requirements review · integration test |
| CM | Deliverable and configuration management |
| **QA Kim Taekyoung** | **Quality and risk management plans · unit test plan · unit test report** |
| ENG | Requirements analysis · design documents · user manual |

<sub>Semester 1 was a team of 6 (PM Kim Taekyoung) · teammates' names are withheld · Konyang University, Dept. of Medical IT Engineering, 2025 Convergence Design · MIT License</sub>
