# CobbleNote | 기록을 쌓고 다시 찾는 메모 앱

PC와 모바일에서 메모를 작성하고 기기 간에 동기화하는 앱입니다. 로컬에서 변경한 내용을 기록해 서버와 주고받고, 데스크톱 앱 안에서 MCP 도구를 제공해 AI 도구와 메모를 연결합니다.

**주요 기술** Electron · React · TypeScript · SQLite · Capacitor · Rust · WebAssembly

## 서비스 화면

<table><tr><td align="center"><strong>메모 목록과 검색</strong></td><td align="center"><strong>메모 작성</strong></td></tr><tr><td><img src="images/note-list.jpg" alt="메모 목록과 검색 화면" width="360"></td><td><img src="images/note-editor.jpg" alt="메모 편집 화면" width="360"></td></tr></table>

## 주요 기능

- 메모 작성과 노트북별 정리
- PC·모바일의 로컬 데이터 저장 및 기기 간 동기화
- 데스크톱 앱 내 MCP를 통한 메모 조회·작성
- HWP·HWPX 문서 미리보기

## 구조

```mermaid
flowchart LR
    PC[PC 앱] --> LocalPC[(로컬 데이터)]
    Mobile[모바일 앱] --> LocalMobile[(로컬 데이터)]
    PC <--> Server[동기화 서버]
    Mobile <--> Server
    AI[AI 도구] --> MCP[PC 앱 내 로컬 MCP]
    MCP --> PC
```

## 설계에서 집중한 부분

**오프라인 변경과 동기화** — 변경 기록과 전송 대기 목록을 분리해 네트워크 요청 전에 변경 내용을 저장하고, 서버 응답에 따라 결과를 반영합니다. 충돌이 발생한 메모는 로컬 복사본을 남기는 경로가 있습니다. [상세 보기](docs/offline-sync.md)

**앱 내 MCP** — 데스크톱 앱에서 로컬 MCP 서버를 열고 앱의 메모 저장 기능을 재사용합니다. 별도 프로세스가 데이터베이스를 직접 함께 사용하는 구조를 피하고, 저장 후 앱 화면이 변경 내용을 반영하도록 구성했습니다. [상세 보기](docs/mcp.md)

**한글 문서 미리보기** — Rust와 WebAssembly를 이용해 HWP·HWPX를 HTML로 변환합니다. 파싱에는 MIT 라이선스의 [openhwp](https://github.com/openhwp/openhwp)를 사용하고 일부 처리를 수정했습니다. [상세 보기](docs/document-viewer.md)

> 이 저장소는 앱의 구현 방식을 설명하기 위한 문서입니다.
