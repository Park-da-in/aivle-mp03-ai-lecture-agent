# 🎬 AI 강사 Agent v2.0 — PDF 기반 강의 영상 자동 제작

**KT AIVLE School 10기 · Mini Project 03 · AI 04-06반 13조 · 2026.11.11 (결과보고서 기준)**

PDF 교안을 업로드하면 페이지별 텍스트와 시각 요소를 분석하고, 강의 대본·음성·영상을 생성한 뒤 최종 MP4로 결합하는 멀티모달 AI Agent입니다. LangGraph를 활용해 생성과 검증을 분리하고 다중 페이지 제작 과정을 연결했습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-147D79?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-LLM%20%26%20TTS-222222?style=flat-square) ![FFmpeg](https://img.shields.io/badge/FFmpeg-Video-007808?style=flat-square) ![Tavily](https://img.shields.io/badge/Tavily-Web%20Search-4475AE?style=flat-square) ![Gradio](https://img.shields.io/badge/Gradio-UI-F97316?style=flat-square)

## 1. 핵심 성과 (Key Results)

| 구분 | 핵심 결과 |
|---|---|
| 개인 Step1 | 단일 페이지 PDF → 강의 영상 생성, LangGraph 6개 노드 |
| 개인 Step2 작업본 | 다중 페이지 처리, Writer/Reviewer, TTS·영상 합성·병합을 포함한 10개 노드 |
| 개인 영상 결과 | Notebook에 저장된 MP4: **386.4초**, 1920×1080, H.264 / AAC |
| 팀 최종 구조 | **13개 노드**, LLM 호출 노드 7개, 조건부 분기 4개 |
| 팀 최종 실행 | 5페이지 PDF 처리 로그, 합본 영상 길이 **349.7초**, 음성 합계 349.7초 |
| 팀 고도화1 실행 | 3페이지 음성 82.7 / 71.1 / 84.5초 (목표 60~90초 모두 충족) |

![팀 페이지별 음성 길이](images/team_duration_results.png)

> 개인 영상 수치는 개인 Step2 Notebook에 내장된 MP4를 ffprobe로 분석한 값입니다. 팀 5페이지 수치는 최종 제출 Notebook에 저장된 로그, 3페이지 수치는 발표자료 6페이지의 발표자 메모에서 가져왔습니다. 서로 다른 입력과 실행 조건이므로 속도 개선율 또는 동일 조건 성능 비교로 해석하지 않습니다. 영상 길이는 제작 소요 시간이 아닙니다.

## 2. 프로젝트 개요 (Storyline)

### 문제 정의

- 수동 강의 제작은 교안 분석, 스크립트 작성, 녹음 및 편집 작업을 반복해야 합니다.
- PDF의 텍스트만 추출하면 표·그래프·이미지의 의미가 누락될 수 있습니다.
- 생성된 대본과 외부 검색 결과의 품질을 검토할 과정이 필요합니다.
- 페이지별 결과를 올바른 순서대로 생성하고 합쳐야 합니다.

### 나의 역할 (My Role)

**박다인 | 타임키퍼 · 영상 합성 담당**

| 담당 영역 | 개인 수행 및 증빙 범위 |
|---|---|
| 개인 기본 Agent | Step1에서 PDF 분석, 이미지 캡셔닝, 내용 정리, 대본 생성, TTS, 영상 합성의 6개 노드를 연결 |
| 영상 합성 | `node_make_video`, `render_mp4`를 이용한 이미지·음성 결합 및 페이지별 MP4 출력 구조 구현·검토 |
| 영상 병합 | 개인 Step2 작업본에서 `node_concat`, `concat_videos_ffmpeg`를 활용해 누적 영상의 최종 합본 생성 |
| 실행 검증 | 개인 Step2에 실제 합본 영상 출력 저장; 해상도·코덱·길이 확인 가능 |
| 웹 검색 검증 | 이전 개인 작업 기록에서 관련성 검증 노드 개선 및 검증 전후 비교 경험을 정리. 현재 `_me` Notebook에는 해당 노드가 없으므로 팀 최종 구현 전체를 개인 성과로 귀속하지 않음 |
| 협업 | 타임키퍼로서 일정 관리 참여; 이전 개인 회고에서 State 변수명·노드 입출력 기준을 설계 문서로 정리하고 공유한 경험을 기록 |

개인 Step2는 조별과제 과정의 개인 작업본입니다. 그 안의 모든 함수가 독자적으로 작성됐다는 뜻은 아니며 공통 제공 함수와 팀 협업 코드가 포함될 수 있습니다. 팀의 검증 노드 전체, State 설계, 프롬프트 고도화, Gradio 최종 통합 및 최종 실행 결과는 팀 성과로 별도 표기합니다. 개인 코드 기여율은 산정하지 않았습니다.

## 3. 기술적 선택 및 시스템 설계 (Problem Fit)

| 문제 | 적용 방법 | 선택 이유 |
|---|---|---|
| PDF의 시각 정보 누락 | PyMuPDFLoader + pdf2image + Vision LLM | 텍스트와 페이지 스냅샷을 함께 활용 |
| 다단계 콘텐츠 생성 | LangGraph StateGraph | 기능별 노드와 상태 전달, 조건부 실행 구성 |
| 교안 설명 보충 | Tavily 검색 | 관련 배경지식 확보 |
| 부적절한 검색·정리 내용 | 팀 최종 `validate_search`, `validate_review_page`, `rewrite_page` | 관련 정보 선별, 원문 기준 정리본 검토 |
| 대본 품질 | Writer/Reviewer 및 코드 검사 | 의미 품질은 LLM으로, 분량·금지 기호는 코드로 검토 |
| 실제 강의 영상 출력 | OpenAI TTS + FFmpeg | 생성 대본을 음성 및 재생 가능한 MP4 형식으로 연결 |
| 다중 페이지 결과 혼재 | `page_index`, `cur_*`, `acc_step` | 페이지별 산출물 누적 및 임시 상태 초기화 |

### 3.1 영상 합성 구조 — 개인 담당 핵심

![영상 합성 구조](images/video_synthesis.png)

- `ffprobe_duration()`으로 MP3 길이를 조회하고 영상의 재생 길이를 설정합니다.
- `render_mp4()`에서 정지 이미지를 반복하고, 원본 비율을 유지한 채 1920×1080으로 맞추며 검정 여백을 채웁니다.
- H.264(`libx264`), AAC(192 kbps), `yuv420p` 설정을 공통으로 사용합니다.
- Step2의 `node_make_video()`는 현재 페이지 이미지와 `cur_audio`를 사용하고, 페이지 번호가 포함된 MP4 경로를 반환합니다.
- `acc_step`이 페이지 결과를 순서대로 누적하고 `node_concat()`이 `concat_videos_ffmpeg()`를 호출해 재인코딩 없이(`-c copy`) `final_lecture.mp4`를 생성합니다. 동일한 인코딩 설정이 전제입니다.
- `subprocess.run(..., check=True)`는 FFmpeg 명령 실패를 예외로 처리합니다. 다만 전체 재생 품질이나 발음까지 검증하는 기능은 아닙니다.

### 3.2 개인 구현 워크플로

<table>
  <tr><th>Step1 · 개인 과제 (6개 노드)</th><th>Step2 · 개인 작업본 (10개 노드)</th></tr>
  <tr><td valign="top"><img src="images/personal_v1_graph.png" alt="개인 Step1 실행 그래프" width="215"></td><td valign="top"><img src="images/personal_v2_graph.png" alt="개인 Step2 작업본 실행 그래프" width="270"></td></tr>
</table>

> 두 그림은 각 Notebook의 저장된 LangGraph 출력 원본입니다. Step1은 단일 페이지 순차 처리, Step2 작업본은 웹 검색·Writer/Reviewer·페이지 순회·영상 병합을 포함합니다.

### 3.3 팀 최종 워크플로

<p align="center"><img src="images/team_final_graph.png" alt="팀 최종 LangGraph 실행 그래프" width="474"></p>

13개 노드: `parse_all`, `caption_image`, `tool_search`, `validate_search`, `gen_page`, `validate_review_page`, `rewrite_page`, `write_script`, `review_script`, `tts`, `make_video`, `acc_step`, `concat`.

4개 조건부 분기 (코드 기준):

| 분기 | 정상/종료 경로 | 반복 경로 |
|---|---|---|
| `validate_search` | PASS / DONE → `gen_page` | RETRY → `tool_search` |
| `validate_review_page` | APPROVED / MAX_ROUNDS → `write_script` | REJECTED → `rewrite_page` |
| `review_script` | APPROVED / MAX_ROUNDS → `tts` | REJECTED → `write_script` |
| `acc_step` | DONE → `concat` | CONTINUE → `caption_image` |

> 그래프는 팀 최종 Notebook의 원본 출력입니다. 동일 목적지로 향하는 분기 키 일부는 그림에서 생략돼 위 표에 코드상 전체 분기를 보완했습니다. 재검색 상한은 설정돼 있으나 카운터 증가 누락이 있습니다.

### 3.4 팀 최종 State 및 품질 검증

- `pages`: 각 페이지의 `index`, `title`, `text`, `image`를 묶은 `PageInfo` 목록.
- `cur_*`: 현재 페이지의 검색 결과, 정리본, 대본, 음성, 영상 및 판정·피드백.
- `page_contents`, `scripts`, `audios`, `videos`: `acc_step`에서 순서대로 누적. 페이지 이동 시 임시 값과 카운터 초기화.
- `messages`만 `add_messages` reducer로 누적, 나머지는 노드 반환값으로 덮어쓰기.
- 웹 검색 관련성 검증: LLM이 관련 결과 번호 목록을 반환하고, `ast.literal_eval`로 파싱해 범위 밖 번호·비정수 값·형식 오류를 제외. 필터링은 `cur_search_context`에 반영하며 검색 원본 목록은 유지합니다.
- 정리본 검증: 정확성, 완전성, 웹 검색 사용, 이미지 설명 사용의 4개 기준. 재정리 최대 2회.
- 대본 검증: 정확성, 완전성, 낭독 적합성, 페이지 흐름을 LLM으로 검토하고 분량·금지 기호를 코드로 검사. 최대 검토 2회 후 마지막 초안으로 진행 가능.
- 청중(신입·고객·임원 등), 목소리, 톤을 UI에서 선택해 Writer와 TTS에 전달합니다.

## 4. 구현 및 실험 결과 (Artifacts)

### 4.1 버전별 구현 범위

| 기능 | 개인 Step1 | 개인 Step2 (`_me`) | 팀 최종본 |
|---|:---:|:---:|:---:|
| 노드 수 | 6 | 10 | 13 |
| PDF 텍스트·이미지 분석 | O | O | O |
| 대본·TTS·영상 생성 | O | O | O |
| 다중 페이지 순회 및 합본 | — | O | O |
| Tavily 웹 검색 | — | O | O |
| Writer/Reviewer | — | O | O |
| 독립 웹 검색 관련성 검증 노드 | — | — | O |
| 정리본 검증·재정리 | — | — | O |
| Gradio UI | O | O | O (청중·톤·목소리 선택 확장) |

※ 기능이 파일에 존재한다는 뜻이며 해당 기능의 전체 코드가 개인 단독 작성이라는 뜻은 아닙니다. 별도의 `Step2_AI 강사 Agent v2.0`과 1차 통합본도 13개 노드를 포함하지만 작성자 범위가 분명하지 않아 개인 독자 구현 표에는 포함하지 않았습니다.

### 4.2 개인 실행 기록

| 자료 | 확인된 결과 |
|---|---|
| 개인 Step1 단위 테스트 | MP3 길이 118.056초, 영상 경로 출력 |
| 개인 Step1 Gradio 실행 | MP3 길이 94.416초, 별도 실행 |
| 개인 Step2 저장 MP4 | 386.410667초, 1920×1080, H.264 + AAC (ffprobe 분석) |

위 수치는 서로 다른 실행 기록으로, 영상 생성의 성공률·정확도 또는 제작시간 단축률로 해석하지 않습니다. 개인 Step2 영상의 전체 내용을 청취·검수하지는 않았습니다.

### 4.3 팀 최종 실제 산출물

![팀 최종 영상 단위 테스트 프레임](images/team_video_frame.png)

> 최종 Notebook의 TTS·영상 단위 테스트(모델 성능 모니터링 교안 1페이지)에 저장된 MP4에서 추출한 실제 프레임입니다. 파일 자체에서 1920×1080, H.264/AAC, 약 71.856초를 확인했습니다. 이미지의 원본 교안에 대한 공개 허용 여부를 확인한 후 게시해야 합니다. 공개할 수 없다면 이 이미지와 참조 문단을 제거하세요.

#### 팀 최종 Notebook · 5페이지 통합 실행

설정: 목소리 `echo`, 차분하고 논리적인 대화체, 청중 `임원`.

| 페이지 | 검색 결과 → 통과 | 대본 검토 횟수 | 마지막 판정 | 음성 길이 |
|---|---:|---:|---|---:|
| 1 | 3 → 3 | 1 | APPROVED | 88.5초 |
| 2 | 3 → 3 | 1 | APPROVED | 75.4초 |
| 3 | 3 → 3 | 2 | REJECTED | 56.8초 |
| 4 | 3 → 3 | 1 | APPROVED | 66.3초 |
| 5 | 3 → 2 | 2 | REJECTED | 62.7초 |
| 합계 | 15 → 14 | 7 | 승인 3 / 반려 2 | **349.7초** |

최종 합본 영상 길이와 음성 길이 합계는 로그상 모두 349.7초입니다. 60~90초 목표 범위는 5페이지 중 4페이지가 충족했습니다. 3·5페이지는 검토 상한에서 반려 상태로 다음 단계에 진행됐으므로 모든 대본이 품질 검증을 통과했다고 표현하지 않습니다. 검색 결과 통과 수 역시 검색 정확도가 아닙니다.

#### 팀 발표자료 · 3페이지 별도 사례

| 구분 | 발표자료 6페이지 (고도화1) |
|---|---|
| 대본 글자 수 | 586 / 499 / 614자 |
| 음성 길이 | 82.7 / 71.1 / 84.5초 |
| 검토 | 3페이지는 2회 반려 후 MAX_ROUNDS 진행 |
| 기타 기록 | 3페이지 제목 추출 정확, 금지 기호 0건 (발표자료 보고 결과) |

발표자료 7페이지의 고도화2 사례(`sample2.pdf`, nova, 열정적 톤, 임원)는 검색 통과 수 3→2, 3→3, 3→2를 기록했고, 1·2페이지 음성 길이는 69.0초와 62.6초입니다. 3페이지 이후 전체 영상 길이는 그 사례 자료에서 확인되지 않아 기재하지 않았습니다.

## 5. 문제 해결과 개선 방향 (Reflection)

| 문제 | 적용한 방법 | 확인된 결과 / 남은 과제 |
|---|---|---|
| 페이지 이미지와 음성 결합 (개인 담당) | ffprobe 기반 길이 설정, 공통 해상도·코덱으로 렌더링, 순차 병합 | 개인 작업본 저장 영상의 길이·해상도·코덱 확인. 실제 음성 품질과 전 페이지 재생 검수는 별도 필요 |
| State/노드 입출력 불일치 (개인 회고 및 팀 협업) | 설계 문서로 변수명·입출력·분기 기준 정리, 실행 결과 비교 | 통합 기준 공유 경험; 오류 감소량은 미측정 |
| 제목 대신 부제목 추출 (팀) | 최대 글꼴 크기를 우선하는 제목 추출 | 발표자료 3페이지 사례에서 모두 정확 |
| 대본 분량 부족 및 부적절한 기호 (팀) | 글자 수 지침과 금지 기호 코드 검사, 이전 대본 기반 연결 | 3페이지 별도 사례 목표 길이 충족, 5페이지 최종 로그에서는 1페이지 미달 |
| 웹 검색의 관련성 문제 (팀 통합) | 관련 인덱스만 선택하고 파싱 오류 시 결과 제외 | 5페이지 사례에서 15개 중 14개 통과. 관련성 정답 라벨 기반 평가 필요 |

### 현재 한계 및 향후 개선

- 팀 최종 코드에 `MAX_SEARCH_RETRIES = 2`가 있으나 `search_retry_count`를 증가시키는 경로가 없습니다. 관련 문서가 없을 경우 반복이 지속되어 `recursion_limit=100` 오류에 도달할 수 있으므로 카운터 갱신 및 종료 조건을 수정해야 합니다. 상세 설계 문서의 Decision Policy도 이 문제를 지적합니다.
- 정리본 및 대본이 검토 상한에 도달하면 반려 상태라도 진행할 수 있습니다. 미통과 결과 표시 또는 안전한 중단 정책이 필요합니다.
- 대본 작성 지침 430~650자와 코드 검사 430~690자의 차이를 통일하고, 실제 낭독 시간을 함께 평가해야 합니다.
- FFmpeg 명령 성공과 길이 일치는 영상 전체의 정상 재생이나 설명 정확성을 보장하지 않습니다. `ffprobe` 스트림 검사, 디코딩 테스트, 페이지 누락 및 음성 대응 검증이 필요합니다.
- 검색 관련성, 정리본 정확성, 교육 효과, 제작 소요 시간, API 비용에 대한 독립 정량 평가가 필요합니다.

## 6. 실행 환경 (Getting Started)

원본 Notebook은 Google Colab 기준입니다. Python 패키지 버전은 잠겨 있지 않아 아래는 설치 예시이며, 동일 환경에서 재실행을 보장하지는 않습니다.

```bash
pip install langgraph langchain-openai langchain-community pymupdf pdf2image pillow gradio langchain-tavily tavily-python openai
```

Colab/Linux 시스템 도구 설치 예시:

```bash
apt-get update -qq
apt-get install -y ffmpeg poppler-utils
```

Windows에서는 FFmpeg/ffprobe 및 Poppler를 별도 설치하고 실행 경로를 설정해야 합니다. 원본의 Colab `drive.mount`, `files.upload`, Google Drive 경로는 로컬 환경에 맞게 수정해야 합니다.

- 개인 Step1: 한 페이지 PDF, OpenAI API Key.
- Step2: 다중 페이지 PDF, OpenAI API Key, Tavily API Key.
- 모델: `gpt-4.1-mini`, `gpt-4o-mini-tts` (원본 코드 설정).
- 원본은 Drive의 `api_key.txt`를 읽는 구조입니다. 공개하지 말고, 환경변수로 관리하는 방식으로 변경하세요. Notebook에 있는 키 앞 30자 출력 셀과 해당 저장 출력은 제거해야 합니다.
- Notebook에서 설치 → API Key 설정 → 공통 함수 → 노드 정의 → 그래프 컴파일 → 입력 PDF 선택 → 실행 순서로 진행합니다. Gradio UI를 사용할 경우 공유 링크는 공개 범위에 유의하세요.

```python
import os
from getpass import getpass

os.environ['OPENAI_API_KEY'] = getpass('OpenAI API key: ')
# Step2에서만 사용
os.environ['TAVILY_API_KEY'] = getpass('Tavily API key: ')
```

이 설정을 사용할 경우 원본의 `load_api_keys(...)` 호출을 대체하고 키 확인용 `print`는 제거합니다. 실제 키를 코드에 입력하거나 커밋하지 마세요.

## 7. 저장소 구성 (Repository Structure)

아래는 권장 업로드 구조입니다. 이번 README 패키지에는 README와 이미지, 보안용 설정 파일만 포함하며 Notebook과 발표·설계 원본은 별도로 추가합니다. 팀 코드와 교안의 공개 허용 여부를 먼저 확인하세요.

```text
aivle-mp03-ai-lecture-agent/
├── README.md
├── .gitignore
├── images/
│   ├── video_synthesis.png
│   ├── personal_v1_graph.png
│   ├── personal_v2_graph.png
│   ├── team_final_graph.png
│   ├── team_duration_results.png
│   └── team_video_frame.png
└── notebooks/
    ├── 01_personal_agent_v1.ipynb
    ├── 02_personal_agent_v2_working.ipynb
    └── 03_team_final_agent_v2.ipynb
```

| 업로드 권장 파일명 | 원본 파일 |
|---|---|
| `01_personal_agent_v1.ipynb` | `Step1_개인과제_AI 강사 Agent v1.0(2).ipynb` |
| `02_personal_agent_v2_working.ipynb` | `Step2_조별과제_AI 강사 Agent v2.0_me.ipynb` |
| `03_team_final_agent_v2.ipynb` | `Step2_조별과제_AI 강사 Agent v2.0 (최종본)(1).ipynb` |

`Step2_조별과제_AI_강사_Agent_v2.0_1차_통합본.ipynb`는 팀 중간 통합 이력, `Step2_AI 강사 Agent v2.0.ipynb`는 작성 주체 미확정 별도 v2.0 파일이므로 우선 업로드 목록에서는 제외합니다. 원본은 보관합니다.

### 공개 전 확인

- 키 출력 셀 및 저장 출력, 개인 Drive 경로, 임시 Gradio URL, 업로드 파일명·개인정보를 점검합니다. 모든 Notebook에서 키 확인 출력 셀이 발견됐습니다.
- 내장 오디오·영상 및 원본 교육자료의 공개 가능 여부를 확인합니다. 팀 코드 공개는 팀 및 교육기관 정책을 확인합니다.
- `.gitignore`는 Git 추적 설정이며 웹 직접 업로드를 자동 차단하지 않습니다. 기존 저장 이력에 실제 키가 노출됐다면 폐기·재발급이 필요합니다.

## 8. 기술 키워드 및 증빙자료 (Keywords & Evidence)

Python · LangGraph · StateGraph · Multimodal LLM · PDF Parsing · Tavily · Relevance Validation · Writer/Reviewer · OpenAI TTS · FFmpeg · ffprobe · Video Synthesis · Gradio · Technical Documentation

- 개인 Step1 및 Step2 작업본: 그래프, 영상 합성 노드, 저장된 실행 결과
- 팀 최종 Notebook: 13개 노드, 4개 분기, 5페이지 실행 로그
- `AI_04-06반_13조.pptx`: 3~7페이지 및 발표자 메모, 고도화 결과
- `상세 설계 문서.docx`: 노드 역할, Workflow·State·Decision Policy·Prompt 명세와 실행 결과
- Notion 포트폴리오: 공개 가능한 프로젝트 상세 페이지 링크 추가 예정

**Credits:** KT AIVLE School 10기 AI 04-06반 13조. 팀 프로젝트의 통합 결과이며 개인 작업본과 개인 담당 범위를 별도 명시했습니다.
