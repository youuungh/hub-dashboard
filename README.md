<div align="center">

<img src="docs/logo.svg" width="96" />

<h1>Halo Dashboard</h1>

<p>Halo 서비스 운영을 위한 관리자 대시보드<br/>사용자 · 신고 · 서버 상태 · 로그 · 자동화</p>

<p>
<img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" /> <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" /> <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" /> <img src="https://img.shields.io/badge/License-Apache_2.0-0969da?style=flat-square" alt="License Apache 2.0" />
<br/>
<a href="https://github.com/youuungh/halo-server"><img src="docs/buttons/server.svg" alt="API 서버" /></a>
<a href="https://haloapp.cc"><img src="docs/buttons/site.svg" alt="프로젝트 소개" /></a>
<a href="https://github.com/youuungh/halo-app"><img src="docs/buttons/app.svg" alt="Android 앱" /></a>
</p>

</div>

## 화면

<img src="docs/screens/overview.jpg" alt="대시보드" />

<img src="docs/screens/monitoring.jpg" alt="서버 상태" />

<img src="docs/screens/logs.jpg" alt="로그" />

## 기능

<table>
<tr><th>화면</th><th>기능</th></tr>
<tr><td><b>대시보드</b></td><td>사용자 · 주문 · 크리에이터 · 매출 요약, 주문 현황, 처리할 일</td></tr>
<tr><td><b>사용자</b></td><td>아이디 검색, 권한 필터, 크리에이터 강등</td></tr>
<tr><td><b>크리에이터 신청</b></td><td>신청 사유 확인, 승인 · 반려</td></tr>
<tr><td><b>포스트</b></td><td>공개 · 숨김 · 블라인드 필터, 블라인드 · 해제</td></tr>
<tr><td><b>신고 관리</b></td><td>포스트 · 댓글 · 사용자 신고 수, 블라인드 · 해제</td></tr>
<tr><td><b>서버 상태</b></td><td>CPU · 메모리 · 디스크 · DB 연결, 엔드포인트별 요청 수 · 오류율 · 지연, 유지보수 작업 실행</td></tr>
<tr><td><b>로그</b></td><td>기간 · 수준 · 출처 필터, 시간대별 막대 그래프, 실시간 갱신</td></tr>
<tr><td><b>자동화</b></td><td>활동 봇 켜기 · 끄기, 작업 기록 · 다시 실행, 월간 일정표, AI 댓글 관리</td></tr>
<tr><td><b>계정 설정</b></td><td>프로필, 메일 인증 코드로 비밀번호 변경</td></tr>
</table>

## 기술 스택

| 영역 | 사용 |
|---|---|
| **프레임워크** | Next.js 16 (App Router, Turbopack), React 19, TypeScript 5 |
| **UI** | Tailwind CSS 4, shadcn/ui (Radix), motion |
| **데이터** | TanStack Query 5, TanStack Table 8, axios |
| **상태 · 폼** | nuqs, React Hook Form, Zod 4 |

## 구조

- 화면 라우트는 `app/dashboard/<화면>`, 본문은 `features/<화면>/components`
- 서버 호출은 `lib/api/<영역>.ts` 한 곳, 공통 표는 `components/ui/data-table`

## 주요 구현

#### 토큰 갱신

- 동시에 401이 나도 갱신 요청은 하나만 보내고, 나머지 요청은 그 결과로 다시 보냄
- 갱신까지 실패하면 그때 로그인 화면으로 이동

#### 서버 기반 표

- 검색 · 필터 · 정렬 · 페이지를 서버에 넘겨 처리해 데이터가 많아도 표가 가벼움
- 표 상태를 URL에 저장해 새로고침 · 링크 공유 뒤에도 같은 화면

#### 실시간 갱신

- 로그는 짧은 기간은 3초, 긴 기간은 15초마다 새로 받음
- 대시보드 요약 · 자동화 상태는 30초마다 다시 받아 새로고침 없이 최신

## 실행

Node.js 20 이상

1. `.env.local`에 `NEXT_PUBLIC_API_URL`(서버 주소) 입력
2. `npm install`
3. `npm run dev`

## 라이선스

```
Copyright 2026 youuungh

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
