<div align="center">

# 📅 DramaCalendar

### 여러 출처에 분산된 국내 드라마 편성 정보를 자동으로 수집·정제하여 캘린더로 제공하는 드라마 일정 통합 플랫폼

<img src="https://img.shields.io/badge/DRAMACALENDAR-6C63FF?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/드라마_편성_통합_플랫폼-FF6B6B?style=for-the-badge" />

<br/>

![개발기간](https://img.shields.io/badge/개발기간-정보_입력_필요-2C3E50?style=flat-square&logo=googlecalendar&logoColor=white)
![팀원](https://img.shields.io/badge/팀원-4명-6C63FF?style=flat-square&logo=people&logoColor=white)
![프로젝트유형](https://img.shields.io/badge/졸업작품-완료-4CAF50?style=flat-square&logo=checkmarx&logoColor=white)

<br/>

[📄 기능 소개](#-주요-기능) · [🛠 기술 스택](#-기술-스택) · [🗂 DB 스키마](#-db-스키마-구조) · [🔄 ETL 파이프라인](#-etl--데이터-처리-파이프라인) · [🐛 트러블슈팅](#-트러블슈팅)

</div>

<br/>

---

## 📖 목차

| | | |
|---|---|---|
| 1. [📝 프로젝트 소개](#-프로젝트-소개) | 2. [🚀 주요 기능](#-주요-기능) | 3. [🛠 기술 스택](#-기술-스택) |
| 4. [🗂 DB 스키마 구조](#-db-스키마-구조) | 5. [🔄 ETL 파이프라인](#-etl--데이터-처리-파이프라인) | 6. [🐛 트러블슈팅](#-트러블슈팅) |
| 7. [🐶 팀원 소개](#-팀원-소개) | 8. [📁 프로젝트 산출물](#-프로젝트-산출물) | |

---

<br/>

## 📝 프로젝트 소개

### 🎯 기획 배경

> 💡 **국내 드라마 편성 정보를 한곳에, 날짜 기준으로 직관적으로 제공합니다.**

국내 드라마의 방영 일정은 방송사 홈페이지, 위키, TMDB 등 여러 사이트에 분산되어 있으며,

- 📅 편성일 확인이 어렵고
- 🔀 데이터 형식이 사이트마다 서로 다르며
- 🔁 지속적인 업데이트가 필요했습니다

또한 대부분의 서비스는 단순 검색 기능만 제공할 뿐, **"오늘 어떤 드라마가 방영되는지"** 를 직관적으로 확인하기 어려웠습니다.

이를 해결하기 위해 다양한 데이터 소스를 자동으로 수집하고, **ETL 과정을 통해 정제**하여 PostgreSQL에 통합 저장한 뒤, React 캘린더 UI로 날짜별 방영 정보를 제공하는 서비스를 개발했습니다.

<br/>

### 👥 대상 사용자

<div align="center">

| 구분 | 설명 |
|:---:|---|
| 📺 **드라마 시청자** | 편성 일정을 한눈에 확인하고 싶은 사용자 |
| 🔍 **정보 탐색자** | 방송 일정 데이터를 활용하려는 개발자 |
| 📊 **데이터 분석가** | 드라마 데이터 분석·연구 목적의 사용자 |

</div>

<br/>

### ✨ 핵심 가치

| 가치 | 내용 |
|---|---|
| 📆 날짜 기반 조회 | 날짜별 방영 드라마를 캘린더 형태로 직관적으로 제공 |
| 🔗 데이터 통합 | 방송사·위키·TMDB 등 여러 소스의 데이터를 하나로 통합 |
| ⚙️ 자동 정제 | ETL 파이프라인을 통한 데이터 정규화 및 검증 |
| 🎭 장르별 조회 | 장르 기반 필터링 및 인기 드라마 추천 |
| 🚧 확장 가능성 | 즐겨찾기, 개인 일정 관리 기능으로 확장 가능한 구조 |

<br/>

---

## 🚀 주요 기능

<details open>
<summary><b>📅 드라마 캘린더 조회</b></summary>
<br/>

월별 캘린더에서 날짜별 방영 드라마를 표시하고, 클릭 시 상세 정보를 확인할 수 있습니다.

```
React Calendar → Express API → drama_daily_schedule 조회
→ air_date 기준 매핑 → 캘린더 렌더링
```

</details>

<details>
<summary><b>🔍 드라마 검색</b></summary>
<br/>

제목 검색 기능. PostgreSQL의 `pg_trgm` + `similarity()` + GIN Index를 활용한 **유사검색**을 지원하여, 오타가 있어도 원하는 드라마를 찾을 수 있도록 설계했습니다.

</details>

<details>
<summary><b>🎭 장르별 조회</b></summary>
<br/>

장르 목록 조회 및 장르별 인기 드라마 조회 기능. `genre` ↔ `drama_genre`(N:M) ↔ `drama` 구조로 다대다 관계를 관리합니다.

</details>

<details>
<summary><b>🔥 오늘의 인기 드라마</b></summary>
<br/>

Home 화면에서 평점(`avg_rating`) 기준 상위 드라마를 노출합니다.

</details>

<details>
<summary><b>📋 드라마 상세 조회</b></summary>
<br/>

제목, 장르, 방송사, 방영기간, 방송시간, 회차, 이미지, 줄거리 등 상세 정보를 조회합니다.

</details>

<details>
<summary><b>🗓 방영 일정 조회</b></summary>
<br/>

`drama_daily_schedule` 테이블 기반으로 날짜별 방영 데이터를 조회합니다.

</details>

<details>
<summary><b>⚙️ ETL 데이터 자동 적재</b></summary>
<br/>

```
CSV → staging → 정제 → 정규화 → 실서비스 테이블 저장
```

</details>

<br/>

---

## 🛠 기술 스택

**Frontend**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![ReactQuery](https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)

**Database**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pg_trgm](https://img.shields.io/badge/pg__trgm-336791?style=for-the-badge&logoColor=white)
![pgcrypto](https://img.shields.io/badge/pgcrypto-336791?style=for-the-badge&logoColor=white)

**ETL**

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

**Infra / External API**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![TMDB](https://img.shields.io/badge/TMDB_API-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)

<br/>

---

## 🗂 DB 스키마 구조

**Schema**: `DramaCalendar`

**주요 테이블**: `app_user`, `drama`, `channel`, `genre`, `drama_genre`, `episode`, `drama_weekly`, `drama_daily_schedule`, `person`, `drama_person`

### 테이블 관계

```
channel  1 ──── N  drama
drama    N ──── N  genre        (drama_genre 조인 테이블)
drama    1 ──── N  episode
drama    1 ──── N  drama_weekly
drama    1 ──── N  drama_daily_schedule
```

### `drama` 테이블 주요 컬럼

| 컬럼 | 설계 의도 |
|---|---|
| `title` | 드라마명 |
| `first_day` | 방영 시작일 |
| `end_day` | 종영일 |
| `status` | `planned` / `airing` / `finished` 3단계 상태 관리 |
| `avg_rating` | 0~50 범위로 평점 저장 (소수점 없이 정수 스케일 관리) |
| `episode_count` | 총 회차 수 |

<br/>

---

## 🔄 ETL / 데이터 처리 파이프라인

```
CSV → staging_dramas → 데이터 정제 → channel upsert → genre upsert
→ drama upsert → drama_genre 생성 → 서비스 테이블
```

### Staging 테이블을 쓰는 이유

원본 데이터를 그대로 보존하면서 **중복 제거 → 정규화 → 검증** 과정을 거친 뒤 서비스 테이블에 적재하기 위함입니다. 원본 손실 없이 재처리가 가능한 구조입니다.

### CSV Import 인코딩 처리

```
UTF-8 시도 → 실패 시 CP949(WIN949) 자동 폴백
```

한국어 CSV 특유의 인코딩 혼용 문제를 해결하기 위한 처리입니다.

### `import_genre_csvs.ps1` (PowerShell)

- CSV 자동 Import
- UTF-8 우선 시도, 실패 시 WIN949로 재시도
- 여러 CSV 파일 순차 반복 Import

<br/>

---

## 🐛 트러블슈팅

<details open>
<summary><b>① CSV 인코딩 깨짐</b></summary>
<br/>

**문제**: 한국어 CSV 데이터가 깨져서 표시됨
**원인**: UTF-8과 CP949 인코딩 혼용
**해결**: UTF-8 시도 → 실패 시 WIN949로 자동 재시도하는 폴백 로직 구현

</details>

<details>
<summary><b>② 장르 매핑 실패</b></summary>
<br/>

**문제**: 동일 장르가 다른 이름으로 저장됨 (예: `로코` vs `로맨틱 코미디`)
**원인**: 데이터 소스마다 장르명 표기가 상이함
**해결**: 장르 표준화 테이블을 만들어 매핑 일원화

</details>

<details>
<summary><b>③ React Calendar 데이터 매핑 실패</b></summary>
<br/>

**문제**: 캘린더에 실제 API 데이터가 반영되지 않음
**원인**: Mock 함수가 그대로 남아있어 API 데이터를 사용하지 못함
**해결**: `getDramasForDate()` → `getDramasForDateFromApi()`로 분기 처리

</details>

<details>
<summary><b>④ 날짜 하루 밀림 현상</b></summary>
<br/>

**문제**: 캘린더에 표시되는 날짜가 하루씩 밀려서 표시됨
**원인**: JavaScript `toISOString()`이 UTC 기준으로 변환하면서 발생하는 시간대 오차
**해결**: 로컬 타임존 기준 `YYYY-MM-DD` 포맷을 직접 생성하는 함수 작성

</details>

<details>
<summary><b>⑤ 검색 성능 저하</b></summary>
<br/>

**문제**: 제목 검색 시 오타에 대응하지 못하고 성능도 저하됨
**해결**: `pg_trgm` 확장 적용 + GIN Index 생성으로 유사검색 및 검색 성능 개선

</details>

<br/>

---

## 🐶 팀원 소개

<div align="center">

| 김윤열 🏅 | 문경구 | 임채환 |
|:---:|:---:|:---:|
| 팀원 | 팀원 | 팀원 |
| 팀장<br/>DB 설계, ETL 파이프라인 구축<br/>백엔드 API 개발 | 프론트엔드 개발 | 크롤링 |

</div>

<br/>

---

## 📁 프로젝트 산출물

- 📐 ERD
- 🗄️ DB 스키마
- 📜 SQL 스크립트
- ⚙️ ETL 스크립트
- 💻 API 구현 코드
- 🖥️ React 화면
- 📊 발표 PPT / PDF
- 📄 졸업 논문
- 🔗 GitHub Repository

<br/>

<div align="center">

made with 📺 by DramaCalendar Team

</div>
