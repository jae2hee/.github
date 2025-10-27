# 🧠 AI 프레젠테이션 스크립트 생성기

> **“PPT 파일만 넣으면 AI가 발표 대본까지 자동으로 만들어주는 서비스”**  
> 슬라이드 파일(OneDrive / SharePoint)을 업로드하면,  
> AI가 각 슬라이드 내용을 분석해 발표 대본을 자동 생성합니다.

---

## 🚀 1. 제안 아이디어 (MVP 버전)

### 💡 아이디어 명
**AI 프레젠테이션 스크립트 생성기**

### 🎯 핵심 기능
> **PPT 파일 기반 발표 대본 자동 생성**

1. 사용자가 **OneDrive 또는 SharePoint에서 PPT 파일을 업로드하거나 링크를 입력**합니다.  
2. 시스템이 **Microsoft Graph API**를 통해 슬라이드별 텍스트와 그래픽 요소를 추출합니다.  
3. **Azure OpenAI API**가 이를 바탕으로 청중을 사로잡는 **전문 발표 대본**을 작성합니다.  
4. 생성된 대본은 텍스트, 오디오(TTS), 슬라이드 노트 형태로 제공합니다.

---

## 🧩 2. 기술 스택

| 구분 | 기술 | 설명 |
|------|------|------|
| 🖥️ Frontend | **React** | PPT 링크 또는 파일 업로드 UI, 생성 결과 출력 영역 |
| ⚙️ Backend | **FastAPI** | Graph API와 OpenAI API를 연동해 PPT 분석 및 대본 생성 |
| 🔗 File Access | **Microsoft Graph API** | OneDrive/SharePoint에서 PPT 요소(텍스트, 도형, 그래프 등) 추출 |
| 🧠 AI | **Azure OpenAI (GPT 모델)** | 슬라이드 콘텐츠 기반 발표 대본 생성 |
| 🔊 Voice | **Azure Speech TTS** | 생성된 대본을 오디오로 변환 |
| ☁️ 배포 | **Azure App Service** | React + FastAPI 통합 배포 |

---

## 📁 3. 주요 기능 상세

### 🔹 입력
- **OneDrive / SharePoint PPT 파일**
  - 사용자가 **공유 링크(URL)** 또는 **파일 업로드**로 입력
  - `Microsoft Graph API`를 통해 다음 데이터 추출:
    - 슬라이드 제목 / 본문 텍스트
    - 도형, 표, 이미지 캡션 등 핵심 요소
    - 슬라이드별 구조(`{ slide_no: { title, content } }` 형태)

- **보조 입력**
  - 직접 텍스트 붙여넣기 (`<textarea>`)를 통해 테스트 가능

---

### 🔹 출력
- **AI 발표 대본**
  - 각 슬라이드별로 자연스러운 흐름의 발표용 스크립트 생성  
  - “청중의 주의를 끄는 오프닝 → 핵심 설명 → 마무리” 구조로 구성

- **결과 활용**
  - 📋 `복사하기` — 클립보드에 복사  
  - 💾 `.txt`로 저장  
  - 🗣️ 오디오 파일 저장 (TTS 기능)  
  - 📝 **슬라이드 노트 자동 삽입** (Graph API로 PPT 수정 예정)

---

## 🧱 4. 프론트엔드 UI 구성

| 구역 | 구성 요소 | 설명 |
|------|-------------|------|
| 🔗 SharePoint 링크 입력 | 링크 입력창 + ‘대본 생성’ 버튼 | OneDrive/SharePoint에서 파일 불러오기 |
| 🧠 AI 생성 대본 | 결과 출력창 | 슬라이드별 대본 표시, 스크롤 가능 |
| 💾 결과 저장 | 복사하기 / .txt 저장 / 오디오 저장 버튼 | 생성된 대본 활용 기능 |

---

## 📘 참고 자료

- Microsoft Graph API → [https://learn.microsoft.com/en-us/graph/use-the-api](https://learn.microsoft.com/en-us/graph/use-the-api)  
- Azure OpenAI Service → [https://learn.microsoft.com/en-us/azure/cognitive-services/openai](https://learn.microsoft.com/en-us/azure/cognitive-services/openai)  
- Azure Speech TTS → [https://learn.microsoft.com/en-us/azure/cognitive-services/speech-service](https://learn.microsoft.com/en-us/azure/cognitive-services/speech-service)

---

### 🪄 “PPT만 올리면, 발표 준비는 끝입니다!”
