# JERP - 데이터베이스 스키마 설계서

## 프로젝트 정보
- **프로젝트명**: JERP (Just Logistics ERP)
- **DBMS**: PostgreSQL 15+ (권장) 또는 MySQL 8.0+
- **설계 원칙**: 정규화 + 성능 최적화 + 버전 관리

---

## 1. 스키마 개요

### 핵심 설계 원칙

1. **3-Way Match 보장**
   - 출하지시서 수량 == 카드 발행 수량 == PDA 검증 수량
   - 트랜잭션 단위로 일관성 유지

2. **버전 관리 (Version Control)**
   - 모든 서열 파일은 버전별로 저장
   - Soft Delete (삭제 시 deleted_at 컬럼 사용)

3. **동적 헤더 매핑 (Dynamic Header Mapping)**
   - 공장/날짜별로 헤더가 유동적으로 변경될 수 있음
   - JSON 컬럼 활용하여 유연성 확보

4. **감사 추적 (Audit Trail)**
   - 모든 테이블에 created_at, updated_at, created_by, updated_by

---

## 2. ERD (Entity Relationship Diagram)

```
┌─────────────────┐         ┌─────────────────┐
│   factories     │────1:N──│ sequence_files  │
│  (공장 마스터)   │         │  (서열 파일)     │
└─────────────────┘         └─────────────────┘
                                     │
                                     │ 1:N
                                     ▼
                            ┌─────────────────┐
                            │ sequence_headers│
                            │  (헤더 정보)     │
                            └─────────────────┘
                                     │
                                     │ 1:N
                                     ▼
                            ┌─────────────────┐         ┌─────────────────┐
                            │ sequence_items  │───N:1───│   items         │
                            │  (서열 상세)     │         │  (품목 마스터)   │
                            └─────────────────┘         └─────────────────┘
                                     │
                                     │ 1:N
                                     ▼
                            ┌─────────────────┐
                            │  instructions   │
                            │  (출하 지시서)   │
                            └─────────────────┘
                                     │
                                     │ 1:N
                                     ▼
                            ┌─────────────────┐
                            │ instruction_items│
                            │ (지시서 상세)    │
                            └─────────────────┘
                                     │
                                     │ 1:N
                                     ▼
                            ┌─────────────────┐
                            │   card_issues   │
                            │  (카드 발행)     │
                            └─────────────────┘
                                     │
                                     │ 1:N
                                     ▼
                            ┌─────────────────┐
                            │ pda_validations │
                            │  (PDA 검증)      │
                            └─────────────────┘
```

---

## 3. 테이블 상세 정의

### 3.1 사용자 및 인증 (Authentication)

#### users (사용자)
```sql
CREATE TABLE users (
    id                  BIGSERIAL PRIMARY KEY,
    username            VARCHAR(50) UNIQUE NOT NULL,
    email               VARCHAR(100) UNIQUE NOT NULL,
    password_hash       VARCHAR(255) NOT NULL,
    full_name           VARCHAR(100),
    role                VARCHAR(20) NOT NULL DEFAULT 'user',
                        -- 'admin', 'manager', 'user', 'viewer'
    is_active           BOOLEAN DEFAULT TRUE,
    last_login_at       TIMESTAMP,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_username (username),
    INDEX idx_email (email),
    INDEX idx_role (role)
);

COMMENT ON TABLE users IS '사용자 정보';
COMMENT ON COLUMN users.role IS 'admin: 전체 권한, manager: 기준정보 관리, user: 일반 사용, viewer: 조회만';
```

---

### 3.2 기준정보 (Master Data)

#### factories (공장 마스터)
```sql
CREATE TABLE factories (
    id                  BIGSERIAL PRIMARY KEY,
    factory_code        VARCHAR(20) UNIQUE NOT NULL,
    factory_name        VARCHAR(100) NOT NULL,
    description         TEXT,
    is_active           BOOLEAN DEFAULT TRUE,
    template_file_path  VARCHAR(500),
                        -- 공장별 출하지시서 양식 파일 경로
    template_version    VARCHAR(20),
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by          BIGINT REFERENCES users(id),
    updated_by          BIGINT REFERENCES users(id),

    INDEX idx_factory_code (factory_code),
    INDEX idx_is_active (is_active)
);

COMMENT ON TABLE factories IS '공장 마스터 정보';
COMMENT ON COLUMN factories.template_file_path IS 'S3/로컬 경로: 공장별 .xlsm 양식 파일';
```

#### items (품목 마스터)
```sql
CREATE TABLE items (
    id                  BIGSERIAL PRIMARY KEY,
    item_code           VARCHAR(50) UNIQUE NOT NULL,
    item_name           VARCHAR(200) NOT NULL,
    specification       VARCHAR(200),
    unit                VARCHAR(10) DEFAULT 'EA',
                        -- 'EA', 'KG', 'SET', etc.
    category            VARCHAR(50),
    is_active           BOOLEAN DEFAULT TRUE,
    attributes          JSONB,
                        -- 확장 가능한 품목 속성 (JSON)
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by          BIGINT REFERENCES users(id),
    updated_by          BIGINT REFERENCES users(id),

    INDEX idx_item_code (item_code),
    INDEX idx_item_name (item_name),
    INDEX idx_is_active (is_active),
    INDEX idx_category (category)
);

COMMENT ON TABLE items IS '품목 마스터 (품번, 품명 등)';
COMMENT ON COLUMN items.attributes IS 'JSON 형식: {"color": "red", "weight": 5.2, ...}';
```

---

### 3.3 서열 관리 (Sequence Management) - 핵심

#### sequence_files (서열 파일)
```sql
CREATE TABLE sequence_files (
    id                  BIGSERIAL PRIMARY KEY,
    factory_id          BIGINT NOT NULL REFERENCES factories(id) ON DELETE RESTRICT,
    shipping_date       DATE NOT NULL,
                        -- 출하 예정 날짜
    upload_date         DATE NOT NULL DEFAULT CURRENT_DATE,
    original_filename   VARCHAR(500) NOT NULL,
                        -- 예: 서열계획_Rev.03.xlsm
    stored_filename     VARCHAR(500) NOT NULL,
                        -- 서버 저장 파일명 (UUID)
    file_path           VARCHAR(1000) NOT NULL,
                        -- S3 또는 로컬 파일 경로
    file_size_bytes     BIGINT,
    version             VARCHAR(20),
                        -- 파일명에서 추출: Rev.01 → "01"
    auto_detected_info  JSONB,
                        -- 자동 인식된 정보 (공장명, 날짜 등)
    status              VARCHAR(20) DEFAULT 'pending',
                        -- 'pending', 'processing', 'completed', 'error'
    error_message       TEXT,
    total_rows          INT,
                        -- 파싱된 총 행 수
    is_deleted          BOOLEAN DEFAULT FALSE,
    deleted_at          TIMESTAMP,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by          BIGINT REFERENCES users(id),
    updated_by          BIGINT REFERENCES users(id),

    INDEX idx_factory_shipping_date (factory_id, shipping_date),
    INDEX idx_upload_date (upload_date),
    INDEX idx_version (version),
    INDEX idx_status (status),
    INDEX idx_is_deleted (is_deleted)
);

COMMENT ON TABLE sequence_files IS '업로드된 서열 파일 메타데이터';
COMMENT ON COLUMN sequence_files.auto_detected_info IS 'JSON: {"detected_factory": "공장1", "detected_date": "2024-01-15"}';
```

#### sequence_headers (서열 헤더 정보) ⭐ 핵심
```sql
CREATE TABLE sequence_headers (
    id                  BIGSERIAL PRIMARY KEY,
    sequence_file_id    BIGINT NOT NULL REFERENCES sequence_files(id) ON DELETE CASCADE,
    header_key          VARCHAR(100) NOT NULL,
                        -- 예: '1차', '2차', '익일조출', '주간', '야간'
    header_display_name VARCHAR(200),
                        -- 화면 표시용 이름
    header_order        INT DEFAULT 0,
                        -- 정렬 순서
    item_count          INT DEFAULT 0,
                        -- 해당 헤더의 아이템 수
    is_active           BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    UNIQUE (sequence_file_id, header_key),
    INDEX idx_sequence_file_id (sequence_file_id),
    INDEX idx_header_key (header_key)
);

COMMENT ON TABLE sequence_headers IS '동적 헤더 정보 - 파일마다 다를 수 있음';
COMMENT ON COLUMN sequence_headers.header_key IS '엑셀 시트에서 추출한 헤더 값';
```

#### sequence_items (서열 상세 데이터)
```sql
CREATE TABLE sequence_items (
    id                  BIGSERIAL PRIMARY KEY,
    sequence_file_id    BIGINT NOT NULL REFERENCES sequence_files(id) ON DELETE CASCADE,
    sequence_header_id  BIGINT REFERENCES sequence_headers(id) ON DELETE SET NULL,
                        -- NULL 허용: 헤더 없는 데이터도 가능
    item_id             BIGINT REFERENCES items(id) ON DELETE RESTRICT,
                        -- NULL 허용: 미등록 품번 임시 저장
    item_code           VARCHAR(50) NOT NULL,
                        -- 품번 (items 테이블과 별도로 저장)
    item_name           VARCHAR(200),
    quantity            DECIMAL(10, 2) NOT NULL,
    row_number          INT,
                        -- 엑셀 원본 행 번호
    raw_data            JSONB,
                        -- 엑셀의 모든 컬럼 데이터 (확장성)
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_sequence_file_id (sequence_file_id),
    INDEX idx_sequence_header_id (sequence_header_id),
    INDEX idx_item_id (item_id),
    INDEX idx_item_code (item_code),
    INDEX idx_row_number (row_number)
);

COMMENT ON TABLE sequence_items IS '서열 파일의 실제 데이터 (행 단위)';
COMMENT ON COLUMN sequence_items.raw_data IS 'JSON: {"col1": "value1", "col2": "value2", ...}';
```

---

### 3.4 출하 지시 (Instruction Hub) - 핵심 비즈니스 로직

#### instructions (출하 지시서)
```sql
CREATE TABLE instructions (
    id                  BIGSERIAL PRIMARY KEY,
    instruction_number  VARCHAR(50) UNIQUE NOT NULL,
                        -- 지시서 번호: 공장코드-날짜-순번 (예: F1-20240115-001)
    factory_id          BIGINT NOT NULL REFERENCES factories(id) ON DELETE RESTRICT,
    sequence_file_id    BIGINT NOT NULL REFERENCES sequence_files(id) ON DELETE RESTRICT,
    shipping_date       DATE NOT NULL,
    issue_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    selected_headers    JSONB NOT NULL,
                        -- 사용자가 선택한 헤더 목록 (배열)
                        -- 예: ["1차", "2차", "주간"]
    total_quantity      DECIMAL(10, 2),
    total_items_count   INT,
    status              VARCHAR(20) DEFAULT 'draft',
                        -- 'draft', 'issued', 'card_issued', 'completed', 'cancelled'
    generated_file_path VARCHAR(1000),
                        -- 생성된 출하지시서 파일 경로
    notes               TEXT,
    is_deleted          BOOLEAN DEFAULT FALSE,
    deleted_at          TIMESTAMP,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by          BIGINT REFERENCES users(id),
    updated_by          BIGINT REFERENCES users(id),

    INDEX idx_instruction_number (instruction_number),
    INDEX idx_factory_shipping_date (factory_id, shipping_date),
    INDEX idx_sequence_file_id (sequence_file_id),
    INDEX idx_issue_date (issue_date),
    INDEX idx_status (status),
    INDEX idx_is_deleted (is_deleted)
);

COMMENT ON TABLE instructions IS '발행된 출하 지시서 헤더';
COMMENT ON COLUMN instructions.selected_headers IS 'JSON 배열: ["1차", "2차", "주간"]';
```

#### instruction_items (출하 지시서 상세)
```sql
CREATE TABLE instruction_items (
    id                  BIGSERIAL PRIMARY KEY,
    instruction_id      BIGINT NOT NULL REFERENCES instructions(id) ON DELETE CASCADE,
    sequence_item_id    BIGINT REFERENCES sequence_items(id) ON DELETE RESTRICT,
                        -- 원본 서열 아이템 추적
    item_id             BIGINT REFERENCES items(id) ON DELETE RESTRICT,
    item_code           VARCHAR(50) NOT NULL,
    item_name           VARCHAR(200),
    quantity            DECIMAL(10, 2) NOT NULL,
    unit                VARCHAR(10),
    header_type         VARCHAR(100),
                        -- '1차', '2차' 등
    line_number         INT,
                        -- 지시서 내 순번
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_instruction_id (instruction_id),
    INDEX idx_sequence_item_id (sequence_item_id),
    INDEX idx_item_id (item_id),
    INDEX idx_item_code (item_code),
    INDEX idx_header_type (header_type)
);

COMMENT ON TABLE instruction_items IS '출하 지시서 상세 항목 (3-Way Match의 첫 번째 단계)';
```

---

### 3.5 카드 발행 (Card Issue)

#### card_issues (카드 발행)
```sql
CREATE TABLE card_issues (
    id                  BIGSERIAL PRIMARY KEY,
    card_number         VARCHAR(50) UNIQUE NOT NULL,
                        -- 카드 번호
    instruction_id      BIGINT NOT NULL REFERENCES instructions(id) ON DELETE RESTRICT,
    instruction_item_id BIGINT NOT NULL REFERENCES instruction_items(id) ON DELETE RESTRICT,
    item_id             BIGINT REFERENCES items(id) ON DELETE RESTRICT,
    item_code           VARCHAR(50) NOT NULL,
    item_name           VARCHAR(200),
    quantity            DECIMAL(10, 2) NOT NULL,
    issue_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    status              VARCHAR(20) DEFAULT 'pending',
                        -- 'pending', 'validated', 'cancelled'
    barcode             VARCHAR(200),
                        -- 바코드 정보
    qr_code             TEXT,
                        -- QR 코드 데이터
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by          BIGINT REFERENCES users(id),

    INDEX idx_card_number (card_number),
    INDEX idx_instruction_id (instruction_id),
    INDEX idx_instruction_item_id (instruction_item_id),
    INDEX idx_item_code (item_code),
    INDEX idx_issue_date (issue_date),
    INDEX idx_status (status)
);

COMMENT ON TABLE card_issues IS '카드 발행 정보 (3-Way Match의 두 번째 단계)';
```

---

### 3.6 PDA 검증 (PDA Validation)

#### pda_validations (PDA 검증)
```sql
CREATE TABLE pda_validations (
    id                  BIGSERIAL PRIMARY KEY,
    card_issue_id       BIGINT NOT NULL REFERENCES card_issues(id) ON DELETE RESTRICT,
    validated_quantity  DECIMAL(10, 2) NOT NULL,
    validation_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    pda_device_id       VARCHAR(50),
    operator_name       VARCHAR(100),
    location            VARCHAR(200),
    is_valid            BOOLEAN DEFAULT TRUE,
                        -- 수량 일치 여부
    discrepancy_reason  TEXT,
                        -- 불일치 사유
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_card_issue_id (card_issue_id),
    INDEX idx_validation_time (validation_time),
    INDEX idx_is_valid (is_valid)
);

COMMENT ON TABLE pda_validations IS 'PDA 현장 검증 정보 (3-Way Match의 세 번째 단계)';
```

---

### 3.7 외부 연동 (External Integration)

#### external_uploads (외부 시스템 업로드)
```sql
CREATE TABLE external_uploads (
    id                  BIGSERIAL PRIMARY KEY,
    instruction_id      BIGINT REFERENCES instructions(id) ON DELETE RESTRICT,
    system_type         VARCHAR(50) NOT NULL,
                        -- 'LAPDOS', 'MSCP', 'ETC'
    upload_date         DATE NOT NULL DEFAULT CURRENT_DATE,
    generated_file_path VARCHAR(1000),
    status              VARCHAR(20) DEFAULT 'pending',
                        -- 'pending', 'uploaded', 'failed'
    response_data       JSONB,
                        -- 외부 시스템 응답 데이터
    error_message       TEXT,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by          BIGINT REFERENCES users(id),

    INDEX idx_instruction_id (instruction_id),
    INDEX idx_system_type (system_type),
    INDEX idx_upload_date (upload_date),
    INDEX idx_status (status)
);

COMMENT ON TABLE external_uploads IS '랩도스/MSCP 등 외부 시스템 업로드 이력';
```

---

### 3.8 거래명세서 (Transaction Statement)

#### transaction_statements (거래명세서)
```sql
CREATE TABLE transaction_statements (
    id                  BIGSERIAL PRIMARY KEY,
    statement_number    VARCHAR(50) UNIQUE NOT NULL,
    instruction_id      BIGINT REFERENCES instructions(id) ON DELETE RESTRICT,
    customer_code       VARCHAR(50),
    customer_name       VARCHAR(200),
    issue_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    total_amount        DECIMAL(15, 2),
    pdf_file_path       VARCHAR(1000),
    status              VARCHAR(20) DEFAULT 'draft',
                        -- 'draft', 'issued', 'sent', 'confirmed'
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by          BIGINT REFERENCES users(id),

    INDEX idx_statement_number (statement_number),
    INDEX idx_instruction_id (instruction_id),
    INDEX idx_customer_code (customer_code),
    INDEX idx_issue_date (issue_date),
    INDEX idx_status (status)
);

COMMENT ON TABLE transaction_statements IS '거래명세서 (PDF 출력용)';
```

---

### 3.9 감사 로그 (Audit Log)

#### audit_logs (감사 로그)
```sql
CREATE TABLE audit_logs (
    id                  BIGSERIAL PRIMARY KEY,
    user_id             BIGINT REFERENCES users(id) ON DELETE SET NULL,
    action              VARCHAR(50) NOT NULL,
                        -- 'CREATE', 'UPDATE', 'DELETE', 'DOWNLOAD', 'UPLOAD'
    table_name          VARCHAR(100),
    record_id           BIGINT,
    old_values          JSONB,
    new_values          JSONB,
    ip_address          VARCHAR(50),
    user_agent          TEXT,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_user_id (user_id),
    INDEX idx_action (action),
    INDEX idx_table_name (table_name),
    INDEX idx_created_at (created_at)
);

COMMENT ON TABLE audit_logs IS '모든 중요 작업에 대한 감사 로그';
```

---

## 4. 뷰 (Views)

### 4.1 3-Way Match 검증 뷰
```sql
CREATE VIEW v_three_way_match AS
SELECT
    ii.instruction_id,
    ii.item_code,
    ii.item_name,
    ii.quantity AS instruction_quantity,
    COALESCE(SUM(ci.quantity), 0) AS card_issue_quantity,
    COALESCE(SUM(pv.validated_quantity), 0) AS pda_validated_quantity,
    CASE
        WHEN ii.quantity = COALESCE(SUM(ci.quantity), 0)
         AND ii.quantity = COALESCE(SUM(pv.validated_quantity), 0)
        THEN TRUE
        ELSE FALSE
    END AS is_matched
FROM instruction_items ii
LEFT JOIN card_issues ci ON ii.id = ci.instruction_item_id
LEFT JOIN pda_validations pv ON ci.id = pv.card_issue_id
GROUP BY ii.instruction_id, ii.item_code, ii.item_name, ii.quantity;

COMMENT ON VIEW v_three_way_match IS '3-Way Match 검증 결과 (실시간)';
```

### 4.2 대시보드 통계 뷰
```sql
CREATE VIEW v_dashboard_stats AS
SELECT
    f.factory_name,
    COUNT(DISTINCT sf.id) AS total_sequences,
    COUNT(DISTINCT i.id) AS total_instructions,
    COUNT(DISTINCT ci.id) AS total_card_issues,
    SUM(CASE WHEN i.issue_date = CURRENT_DATE THEN 1 ELSE 0 END) AS today_instructions,
    ROUND(
        COUNT(DISTINCT CASE WHEN i.issue_date >= DATE_TRUNC('week', CURRENT_DATE) THEN i.id END) * 100.0 /
        NULLIF(COUNT(DISTINCT CASE WHEN sf.shipping_date >= DATE_TRUNC('week', CURRENT_DATE) THEN sf.id END), 0),
        2
    ) AS week_issue_rate
FROM factories f
LEFT JOIN sequence_files sf ON f.id = sf.factory_id AND sf.is_deleted = FALSE
LEFT JOIN instructions i ON f.id = i.factory_id AND i.is_deleted = FALSE
LEFT JOIN instruction_items ii ON i.id = ii.instruction_id
LEFT JOIN card_issues ci ON ii.id = ci.instruction_item_id
GROUP BY f.id, f.factory_name;

COMMENT ON VIEW v_dashboard_stats IS '대시보드용 공장별 통계';
```

---

## 5. 인덱스 전략

### 5.1 복합 인덱스
```sql
-- 출하 지시 조회 최적화
CREATE INDEX idx_instructions_factory_date_status
ON instructions(factory_id, shipping_date, status)
WHERE is_deleted = FALSE;

-- 서열 파일 검색 최적화
CREATE INDEX idx_sequence_files_factory_ship_date
ON sequence_files(factory_id, shipping_date)
WHERE is_deleted = FALSE;

-- 카드 발행 조회 최적화
CREATE INDEX idx_card_issues_instruction_status
ON card_issues(instruction_id, status);
```

### 5.2 부분 인덱스 (Partial Index)
```sql
-- 활성 데이터만 인덱싱
CREATE INDEX idx_active_factories
ON factories(factory_code)
WHERE is_active = TRUE;

CREATE INDEX idx_active_items
ON items(item_code)
WHERE is_active = TRUE;
```

---

## 6. 제약 조건 (Constraints)

### 6.1 체크 제약
```sql
ALTER TABLE sequence_items
ADD CONSTRAINT chk_quantity_positive
CHECK (quantity > 0);

ALTER TABLE instruction_items
ADD CONSTRAINT chk_quantity_positive
CHECK (quantity > 0);

ALTER TABLE card_issues
ADD CONSTRAINT chk_quantity_positive
CHECK (quantity > 0);

ALTER TABLE users
ADD CONSTRAINT chk_role_valid
CHECK (role IN ('admin', 'manager', 'user', 'viewer'));
```

### 6.2 트리거 (Triggers)

#### 업데이트 시간 자동 갱신
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 모든 테이블에 적용
CREATE TRIGGER update_factories_updated_at
BEFORE UPDATE ON factories
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_items_updated_at
BEFORE UPDATE ON items
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- (기타 테이블에도 동일하게 적용)
```

#### 3-Way Match 검증 트리거
```sql
CREATE OR REPLACE FUNCTION validate_three_way_match()
RETURNS TRIGGER AS $$
DECLARE
    v_instruction_qty DECIMAL;
    v_card_qty DECIMAL;
    v_pda_qty DECIMAL;
BEGIN
    -- 지시서 수량 조회
    SELECT quantity INTO v_instruction_qty
    FROM instruction_items
    WHERE id = (SELECT instruction_item_id FROM card_issues WHERE id = NEW.card_issue_id);

    -- 카드 발행 수량 조회
    SELECT quantity INTO v_card_qty
    FROM card_issues
    WHERE id = NEW.card_issue_id;

    -- PDA 검증 수량
    v_pda_qty := NEW.validated_quantity;

    -- 일치 여부 확인
    IF v_instruction_qty = v_card_qty AND v_card_qty = v_pda_qty THEN
        NEW.is_valid := TRUE;
    ELSE
        NEW.is_valid := FALSE;
        NEW.discrepancy_reason := FORMAT('지시서: %s, 카드: %s, PDA: %s',
                                          v_instruction_qty, v_card_qty, v_pda_qty);
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_three_way_match
BEFORE INSERT OR UPDATE ON pda_validations
FOR EACH ROW EXECUTE FUNCTION validate_three_way_match();
```

---

## 7. 초기 데이터 (Seed Data)

```sql
-- 관리자 계정 (비밀번호: admin123 - 해싱 필요)
INSERT INTO users (username, email, password_hash, full_name, role) VALUES
('admin', 'admin@jerp.com', '$2b$12$...', 'System Admin', 'admin'),
('manager1', 'manager@jerp.com', '$2b$12$...', 'Plant Manager', 'manager');

-- 공장 마스터
INSERT INTO factories (factory_code, factory_name, description) VALUES
('F1', '공장1', '서울 본사 공장'),
('F2', '공장2', '평택 공장'),
('F3', '공장3', '울산 공장');

-- 샘플 품목
INSERT INTO items (item_code, item_name, specification, unit) VALUES
('A1234567', '범퍼 ASSY', '850×300', 'EA'),
('B9876543', '도어 패널', '1200×400', 'EA'),
('C1111111', '헤드램프 RH', '250×180', 'EA'),
('D2222222', '테일램프 LH', '200×150', 'EA');
```

---

## 8. 성능 최적화 전략

### 8.1 파티셔닝 (Partitioning)
```sql
-- 대용량 데이터 테이블은 월별 파티셔닝
CREATE TABLE sequence_items (
    -- ... (컬럼 정의)
) PARTITION BY RANGE (created_at);

CREATE TABLE sequence_items_2024_01 PARTITION OF sequence_items
FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE sequence_items_2024_02 PARTITION OF sequence_items
FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
```

### 8.2 JSONB 인덱싱
```sql
-- JSONB 컬럼에 GIN 인덱스
CREATE INDEX idx_sequence_items_raw_data_gin
ON sequence_items USING GIN (raw_data);

CREATE INDEX idx_instructions_selected_headers_gin
ON instructions USING GIN (selected_headers);
```

### 8.3 쿼리 최적화 예시
```sql
-- 출하 지시서 목록 조회 (필터링 + 페이지네이션)
PREPARE get_instructions AS
SELECT
    i.id,
    i.instruction_number,
    f.factory_name,
    i.shipping_date,
    i.issue_date,
    i.total_quantity,
    i.status,
    u.full_name AS created_by_name
FROM instructions i
INNER JOIN factories f ON i.factory_id = f.id
LEFT JOIN users u ON i.created_by = u.id
WHERE i.factory_id = $1
  AND i.shipping_date BETWEEN $2 AND $3
  AND i.is_deleted = FALSE
ORDER BY i.issue_date DESC, i.id DESC
LIMIT $4 OFFSET $5;
```

---

## 9. 백업 및 유지보수

### 9.1 백업 전략
- **전체 백업**: 매일 새벽 2시
- **증분 백업**: 매 6시간
- **트랜잭션 로그**: 실시간

### 9.2 데이터 보관 정책
- **서열 파일**: 2년 보관 후 아카이빙
- **출하 지시서**: 영구 보관
- **감사 로그**: 5년 보관

### 9.3 인덱스 재구성
```sql
-- 월 1회 실행
REINDEX DATABASE jerp_db;
VACUUM ANALYZE;
```

---

## 10. 보안 고려사항

### 10.1 Row-Level Security (PostgreSQL)
```sql
-- 사용자는 자신이 속한 공장 데이터만 조회
ALTER TABLE instructions ENABLE ROW LEVEL SECURITY;

CREATE POLICY instructions_access_policy ON instructions
FOR SELECT
USING (
    factory_id IN (
        SELECT factory_id FROM user_factory_assignments WHERE user_id = current_user_id()
    )
);
```

### 10.2 민감 데이터 암호화
- 파일 경로: AES-256 암호화
- 사용자 비밀번호: bcrypt 해싱

---

## 부록: 마이그레이션 스크립트 예시

### A.1 초기 스키마 생성
```bash
# PostgreSQL
psql -U postgres -d jerp_db -f schema_v1.0.sql

# MySQL
mysql -u root -p jerp_db < schema_v1.0.sql
```

### A.2 버전 관리
```sql
CREATE TABLE schema_migrations (
    version VARCHAR(20) PRIMARY KEY,
    applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO schema_migrations (version) VALUES ('1.0.0');
```

---

## 요약: 핵심 설계 포인트

1. **동적 헤더 처리**: `sequence_headers` 테이블로 유연성 확보
2. **3-Way Match**: `instruction_items` → `card_issues` → `pda_validations` 연결
3. **버전 관리**: 모든 파일은 버전별로 저장, Soft Delete 적용
4. **성능 최적화**: 복합 인덱스, 부분 인덱스, JSONB GIN 인덱스
5. **감사 추적**: 모든 테이블에 created_by, updated_by, 별도 audit_logs 테이블
6. **확장성**: JSONB 컬럼으로 스키마 변경 최소화

---

**문서 버전**: 1.0
**작성일**: 2024-01-15
**작성자**: Claude (JERP Development Team)
