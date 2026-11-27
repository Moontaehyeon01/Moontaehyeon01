<div align="center">

# 안녕하세요, 문태현입니다

**음성 AI와 LLM 에이전트를 실제로 돌아가는 서비스로 만듭니다.**

호출어 모델을 직접 학습하고, 숫자로 재고, 배포까지 이어 붙이는 일을 좋아합니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-moontaehyeon01.github.io-3b5bfd?style=for-the-badge)](https://moontaehyeon01.github.io)
[![Email](https://img.shields.io/badge/Email-mthen@naver.com-03C75A?style=for-the-badge&logo=naver&logoColor=white)](mailto:mthen@naver.com)

</div>

---

## 대표 프로젝트

| 프로젝트 | 한 줄 소개 | 담당 | 기간 |
| --- | --- | --- | --- |
| [**자비서 (JARVISEO)**](https://github.com/Mook-Industries/JARVISEO) | 안경에 카메라를 단 착용형 AI 비서. "자비서, 저거 뭐야?" 하면 본 장면을 음성으로 답함 ([팀 소개](https://github.com/Mook-Industries) · [발표 영상](https://youtu.be/3HMGT7gajqM)) | 호출어 직접 학습 · STT/TTS · 끼어들기 · 기억 검색(RAG) · AWS 배포 | 2026.09 ~ 11 |
| [**선행퀘스트 (Good Deed Quest)**](https://github.com/QuestismTeam/GoodDeedQuest) | 작은 선행을 퀘스트로. AI 추천 · 사진 인증 · 숏폼 영상 공익 플랫폼 앱 ([팀 소개](https://github.com/QuestismTeam) · [발표 영상](https://youtu.be/8RYjzFgwSRk)) | LangGraph AI 숏폼 생성 파이프라인 · 배지 · 마이 페이지 | 2026.06 ~ 08 |
| [**Chzzk 멀티뷰 Hub**](https://github.com/Moontaehyeon01/chzzk-multiview-hub) | 치지직 스트리머 팔로우 대시보드 + 라이브 최대 6개 동시 시청 웹 앱 (개인 프로젝트) | 기획 · UI 설계 · 프론트엔드 · Express 프록시 · hls.js 멀티 재생 | 2026.05 |
| [**AI 실시간 통역 & 회의 어시스턴트**](https://github.com/201930425/If_Project) | 실시간 통역 + 회의 뒤 화자 분리 · 요약 웹 앱 | 초기 구조 · 실시간 음성 스트리밍 · Socket.IO 연동 · TTS(이후 제거) | 2025.10 ~ 12 |

### 자비서에서 낸 숫자

- 한국어 호출어 "자비서": 기성 모델 FRR **100% → 5.6%** (커스텀 학습 6회차), 비슷한 발음 FAR **5%**
- 호출어 2단계 확인으로 TV 1시간 48분 최종 오탐 **0회**
- 같은 호출어 모델을 브라우저(onnxruntime-web)에서도 실행 — 노트북과 점수 차 최대 **0.000011**
- 기억 질문 30개 중 지어낸 대답 **0개**
- "잠깐만요" 뒤 대답까지 빈틈 **1000ms → 297ms**, TTS 합성 도중 멈춤 10번 중 **6번 → 0번**

---

## 기술

**AI / ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Infra / Frontend**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2_·_S3-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js_·_Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)
