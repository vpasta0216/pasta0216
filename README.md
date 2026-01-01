# JERP - Just Logistics ERP

![JERP Logo](./assets/jerp-logo-horizontal.svg)

> **"입력은 단순하게, 출력은 정교하게, 관리는 유연하게."**

---

## 프로젝트 개요

**JERP**는 자동차 부품 물류 현장을 위한 **하이브리드 ERP 시스템**입니다.
기존 엑셀 매크로(.xlsm) 워크플로우를 존중하면서, 웹 기반의 정확한 데이터 필터링 및 생성 기능을 제공합니다.

### 핵심 특징

- **하이브리드 워크플로우**: 엑셀의 유연성 + 웹의 정확성
- **동적 필터링**: 업로드된 서열 파일의 헤더를 자동 인식하여 필터링
- **3-Way Match**: 출하지시서 수량 == 카드 발행 수량 == PDA 검증 수량 보장
- **보안 우선**: 서버는 VBA를 실행하지 않음 (데이터만 파싱)
- **Industrial Design**: Dark & Smart UI/UX

---

## 기술 스택 (예정)

### Frontend
- React 18+ / Next.js 14+
- TypeScript
- Tailwind CSS (Industrial Pro Theme)
- Recharts (대시보드 차트)

### Backend
- Node.js / Express (또는 NestJS)
- PostgreSQL 15+ (권장) / MySQL 8.0+
- Prisma ORM
- Excel.js / SheetJS (엑셀 파싱)

### Infrastructure
- Docker / Docker Compose
- AWS S3 (파일 저장) 또는 로컬 스토리지
- Nginx (리버스 프록시)

---

## 문서

### 디자인 문서
- [UI/UX 와이어프레임](./docs/design/WIREFRAME.md) - 전체 화면 설계 및 인터랙션 가이드
- [데이터베이스 스키마](./docs/design/DATABASE_SCHEMA.md) - ERD 및 테이블 정의

### 로고 에셋
- [메인 로고](./assets/jerp-logo.svg) - 정사각형 (200x200)
- [가로형 로고](./assets/jerp-logo-horizontal.svg) - 헤더용 (300x80)
- [아이콘 전용](./assets/jerp-icon-only.svg) - 파비콘용 (64x64)

---

## 주요 기능

### 1. 대시보드 (Dashboard)
- 공장별 서열 등록 현황 실시간 모니터링
- 지시서 발행률 추이 차트
- 최근 활동 및 알림

### 2. 서열 관리 (Input Center)
- 드래그&드롭 파일 업로드 (.xlsm, .xlsx)
- 자동 파일명 파싱 (공장, 날짜, 버전)
- 업로드 이력 관리

### 3. 출하 지시 (Instruction Hub) - 핵심 기능
- **동적 필터링**: 날짜 → 공장 → 헤더 선택 (1차, 2차, 익일조출, 주간, 야간 등)
- 미리보기 후 출하지시서 발행
- 공장별 양식 .xlsm에 데이터 매핑

### 4. 라벨/문서 (Doc Center)
- 카드 발행 리스트 생성 (Excel)
- 외부 연동 (랩도스, MSCP 업로드용 양식 변환)
- 거래명세서 PDF 인쇄

### 5. 기준정보 (Master Data)
- 품목 관리 (엑셀 대량 업로드 + 퀵 추가)
- 양식 관리 (공장별 .xlsm 템플릿 업로드/교체)
- 공장/사용자 관리

---

## 프로세스 플로우

```
┌─────────────────┐
│ 1. 서열 업로드   │  (.xlsm 파일 드래그&드롭)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 2. 자동 파싱     │  (파일명, 시트, 헤더 자동 인식)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 3. 동적 필터링   │  (날짜/공장/헤더 선택)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 4. 지시서 발행   │  (공장별 양식에 데이터 매핑)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 5. 카드 발행     │  (3-Way Match 시작)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 6. PDA 검증      │  (현장 수량 확인)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 7. 외부 연동     │  (랩도스/MSCP 업로드)
└─────────────────┘
```

---

## 3-Way Match 검증

JERP의 핵심 데이터 무결성 검증 프로세스:

```
출하지시서 수량 (instruction_items.quantity)
        ║
        ╠═══ MATCH? ═══
        ║
카드 발행 수량 (card_issues.quantity)
        ║
        ╠═══ MATCH? ═══
        ║
PDA 검증 수량 (pda_validations.validated_quantity)
```

**보장 사항**:
- 3개 수량이 모두 일치해야만 정상 처리
- 불일치 시 자동 알림 및 로그 기록
- 실시간 대시보드 표시

---

## 설치 및 실행 (예정)

### 사전 요구사항
- Node.js 18+
- PostgreSQL 15+ (또는 MySQL 8.0+)
- Docker (선택 사항)

### 로컬 개발 환경

```bash
# 1. 저장소 클론
git clone https://github.com/your-org/jerp.git
cd jerp

# 2. 의존성 설치
npm install

# 3. 환경 변수 설정
cp .env.example .env
# .env 파일 수정 (DB 연결 정보 등)

# 4. 데이터베이스 마이그레이션
npm run db:migrate

# 5. 시드 데이터 삽입
npm run db:seed

# 6. 개발 서버 실행
npm run dev
```

### Docker 실행

```bash
# Docker Compose로 전체 스택 실행
docker-compose up -d
```

---

## 디자인 시스템

### 컬러 팔레트

| 용도          | 색상 코드   | 설명                      |
|---------------|-------------|---------------------------|
| Primary       | `#1E293B`   | Deep Navy (신뢰감)        |
| Action        | `#10B981`   | Excel Green (긍정 액션)   |
| Background    | `#0F172A`   | 다크 배경                 |
| Text Primary  | `#F1F5F9`   | 주요 텍스트               |
| Text Secondary| `#94A3B8`   | 보조 텍스트               |
| Danger        | `#EF4444`   | 삭제, 오류                |

### 타이포그래피
- **본문**: Inter, Pretendard (Sans-serif)
- **품번**: JetBrains Mono (Monospace)
- **헤더**: 24-36px, Bold

---

## 로드맵

### Phase 1: 기본 인프라 (Q1 2024)
- [x] 프로젝트 초기화
- [x] UI/UX 와이어프레임 완료
- [x] 데이터베이스 스키마 설계
- [ ] 백엔드 API 구축
- [ ] 프론트엔드 레이아웃 구현

### Phase 2: 핵심 기능 (Q2 2024)
- [ ] 서열 관리 (파일 업로드/파싱)
- [ ] 출하 지시 (동적 필터링)
- [ ] 카드 발행 시스템
- [ ] 3-Way Match 검증

### Phase 3: 확장 기능 (Q3 2024)
- [ ] 외부 연동 (랩도스/MSCP)
- [ ] 거래명세서 PDF 생성
- [ ] 대시보드 실시간 차트
- [ ] 모바일 반응형 최적화

### Phase 4: 안정화 (Q4 2024)
- [ ] 성능 최적화
- [ ] 보안 강화 (파일 업로드 검증)
- [ ] 사용자 교육 및 매뉴얼
- [ ] 현장 파일럿 테스트

---

## 기여하기

### 개발 가이드라인
1. `main` 브랜치는 항상 배포 가능한 상태 유지
2. 새로운 기능은 `feature/기능명` 브랜치에서 작업
3. Commit 메시지는 [Conventional Commits](https://www.conventionalcommits.org/) 규칙 준수
4. Pull Request 전 코드 리뷰 필수

### 브랜치 전략
```
main
  └── develop
       ├── feature/sequence-upload
       ├── feature/dynamic-filtering
       └── feature/3way-match
```

---

## 라이선스

이 프로젝트는 **MIT License**를 따릅니다. 자세한 내용은 [LICENSE](./LICENSE) 파일을 참조하세요.

---

## 문의 및 지원

- **이슈 트래킹**: [GitHub Issues](https://github.com/your-org/jerp/issues)
- **프로젝트 관리자**: [Your Name](mailto:your.email@example.com)
- **문서 업데이트**: 2024-01-15

---

## 감사의 말

JERP는 현장 실무자들의 피드백을 바탕으로 설계되었습니다.
더 나은 물류 관리 시스템을 위해 함께 노력해 주신 모든 분들께 감사드립니다.

---

**Built with ❤️ for Logistics Professionals**
