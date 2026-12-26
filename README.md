# Hi there. 👋

영어통번역을 공부하며 LLM·RAG 기반 AI 서비스를 만들고 있는 개발자 최동훈입니다.

KT Cloud TechUp 과정에서 세 번의 팀 프로젝트를 거치며 데이터 정제와 Vector DB, 웹 화면과 API, LLM 사후 분석 파이프라인까지 맡는 범위를 넓혀 왔습니다.

지금은 `LangGraph`, `FastAPI`, `React`, `SwiftUI`를 활용해 주변에서 필요로 하는 서비스를 직접 만들고 있습니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-donghoon.vercel.app-F47321?style=for-the-badge)](https://donghoon.vercel.app)

## 핵심 역량

- `LangGraph` 기반 LLM 검토 파이프라인 설계와 실패 시 대체 판정 구성
- `ClickHouse` / `PostgreSQL` / `Redis` 역할 분리와 스키마 migration 정리
- 공공데이터 정제, 임베딩, `ChromaDB` 검색 구조 구축
- `React` 화면과 `FastAPI` 연결, 개인 서비스의 기획부터 배포까지의 경험

## 🛠️ Tech Stack

### 💻 Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)

### 🤖 AI Systems
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-4B5563?style=flat-square) ![LangSmith](https://img.shields.io/badge/LangSmith-111827?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-2F82A6?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square) ![ChromaDB](https://img.shields.io/badge/ChromaDB-7B3FE4?style=flat-square)

### 🌐 Frontend & App
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)

### ☁️ Platform
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## 핵심 프로젝트

### 1. Playball · 야구 예매 AI 방어
- 기간: 2026.01 ~ 2026.04
- 팀: 15명 (AI 파트 2명)
- 역할: AI 방어 시스템 설계와 구현 (실시간 판단, 사후 검토, 저장 구조, 정책 안전장치)
- 핵심 기술: Python, FastAPI, LangGraph, ClickHouse, PostgreSQL, Redis
- 주요 내용
  - 애매하게 처리된 세션을 다시 검토하는 6단계 파이프라인 구현
  - 정책 조회 실패 시 차단 처리, 5 → 20 → 50 → 100% 단계 적용
- **성과**: 실무통합프로젝트 **대상**

[![AI 방어 서버](https://img.shields.io/badge/AI%20%EB%B0%A9%EC%96%B4%20%EC%84%9C%EB%B2%84-1F2937?style=for-the-badge&logo=github&logoColor=white)](https://github.com/goorm-gongbang/201-goormgb-ai) [![전체 프로젝트](https://img.shields.io/badge/%EC%A0%84%EC%B2%B4%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-1F2937?style=for-the-badge&logo=github&logoColor=white)](https://github.com/goorm-gongbang) [![문서](https://img.shields.io/badge/%EB%AC%B8%EC%84%9C-8EA8C3?style=for-the-badge)](https://docs.playball.one)

### 2. CRM 메시지 생성
- 기간: 2025.11 ~ 2026.01
- 팀: 6명
- 역할: 프론트엔드, 메시지 API 일부
- 핵심 기술: React, TypeScript, FastAPI, LangGraph
- 주요 내용
  - 페르소나, 채널, 캠페인 선택 화면과 결과·이력 화면 구현
- **성과**: 대상 선택부터 메시지 확인·생성 이력까지 이어지는 화면 완성

[![CRM 메시지 생성기](https://img.shields.io/badge/CRM%20%EB%A9%94%EC%8B%9C%EC%A7%80%20%EC%83%9D%EC%84%B1%EA%B8%B0-1F2937?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wkdwlgus/crm-message-generator)

### 3. 키즈 액티비티 가이드 챗봇
- 기간: 2025.10 ~ 2025.11
- 팀: 4명
- 역할: DB와 검색
- 핵심 기술: Python, LangChain, ChromaDB, Docker
- 주요 내용
  - 공공데이터 수집·정제, 자연어 문서화, Vector DB 구축
  - Docker Compose 구성
- **성과**: 약 3만 개 시설 검색 데이터 구축 (팀 기준)

[![키즈 챗봇 서비스](https://img.shields.io/badge/%ED%82%A4%EC%A6%88%20%EC%B1%97%EB%B4%87%20%EC%84%9C%EB%B9%84%EC%8A%A4-1F2937?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wkdwlgus/kids-chatbot-service)

### 4. iPraise · 말씀과 묵상으로 찾는 찬양
- 기간: 2026.05 ~ 2026.06
- 개인 프로젝트
- 핵심 기술: Python, Supabase, OpenAI, React
- 주요 내용
  - 2,128곡 분석 데이터와 하이브리드 검색 구현
  - DB 조회 병렬화로 평균 응답 4.83초 → 3.24초 단축 (로컬 측정)
- **성과**: 서비스 배포 및 응답 속도 개선

[![ipraise.kr](https://img.shields.io/badge/ipraise.kr-8EA8C3?style=for-the-badge)](https://ipraise.kr)

### 5. 수능 영어 지문의 언어적 복잡성 분석
- 기간: 2026년 2학기
- 형태: 경희대 「언어분석을 위한 프로그래밍」 팀 프로젝트 (2명)
- 역할: 지문 수집·정리, 전처리와 분석 코드 작성
- 핵심 기술: Python, Google Colab, pandas, spaCy, TAASSC
- 주요 내용
  - 수능 140개, CLEAR 2,304개, 모의고사 395개 지문의 가독성·어휘·통사 지표 비교
- **성과**: 수능 영어의 난도가 다양한 어휘와 절 중심 구조에서 드러남을 확인

[![프로젝트 페이지](https://img.shields.io/badge/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%ED%8E%98%EC%9D%B4%EC%A7%80-8EA8C3?style=for-the-badge)](https://donghoon.vercel.app/csat.html) [![발표자료](https://img.shields.io/badge/%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C-F47321?style=for-the-badge)](https://donghoon.vercel.app/files/csat-clear-slides.pdf)

## 🏆 Awards & Education

- KT Cloud TechUp 실무통합프로젝트 **대상** (Playball 팀, 2026.04)
- KT Cloud TechUp 생성형 AI 과정 1기 **우수 수료생** (2025.09 ~ 2026.04)
- 경희대학교 응용영어통번역학과

## 지금 만드는 것

- **rubilog**: 영어·일본어 표현 학습 웹·iOS 앱
- **Open Table**: 소그룹 성경 나눔 앱
