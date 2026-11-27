# 전·후공정 통합 Grafana SCADA 데이터베이스 설계서

본 문서는 `intel7-team2` 조직의 전체 저장소([battery-db](https://github.com/intel7-team2/battery-db), [digital-twin-a](https://github.com/intel7-team2/digital-twin-a), [digital-twin-b](https://github.com/intel7-team2/digital-twin-b))와 [배터리 카트리지 조립 라인 보고서](https://claude.ai/artifact/BgiEAtN6Wo8GdoXshRqRBu)를 대조하여 **현재 전공정·공용 DB 테이블 현황**을 확인하고, **후공정(`2B`) Grafana SCADA 구축을 위한 추천 테이블 및 영역별 상세 스키마**를 정리한 문서입니다.

---

## 1. 현재 전공정 및 팀 공용 DB(`battery-db`) 현황 확인

조직 저장소 확인 결과, 전체 공정은 **3단계(`2A` → `PACK` → `2B`)** 로 나뉘며 이미 팀 공용 **PostgreSQL 16** 저장소인 [intel7-team2/battery-db](https://github.com/intel7-team2/battery-db)에 **테이블 21개 + API 추적 테이블 1개 + Grafana 조회 뷰 9개**가 구축되어 있습니다.

> [!IMPORTANT]
> 현재 `battery-db`의 `docs/README.md` 및 `docs/architecture-proposal.md`에서 **`digital-twin-b`(`2B`, 후공정)가 쓸 테이블만 유일하게 "미정"으로 비어 있는 상태**입니다. 따라서 별도의 독자 DB를 새로 구축하기보다, **`battery-db`의 규칙에 맞춘 `2B` 섹션(`06_2b_tables.sql`, `07_2b_views.sql`)을 추가**하면 전공정(`2A`·`PACK`)부터 후공정(`2B`)까지 단일 Grafana에서 완벽하게 이어집니다.

### 1-1. 전체 공정 단계와 DB 기록 주체

| 라인 코드 | 담당 저장소 / 자료 | 공정 역할 | 현재 `battery-db` 반영 상태 |
| :--- | :--- | :--- | :--- |
| **`2A`** | [digital-twin-a](https://github.com/intel7-team2/digital-twin-a) (Cellect) | 셀 입고 · 1/2차 비전 · 4레인 OCV/IR 측정 · A/B/C 등급 4셀 박스 포장 · 인계 | **반영 완료** (`writer_2a`, Grafana 대시보드 5종 운영 중) |
| **`PACK`** | [카트리지 라인 보고서](https://claude.ai/artifact/BgiEAtN6Wo8GdoXshRqRBu) (`pack-production`) | 하우징 인입 · R1 셀 투입 · Vision 1/2 · 포고핀+아두이노 팩 전압 측정 · R3 분류 | **초안 9개 테이블 존재** (`writer_pack`, 단 11/24·11/26 개정 내용 미반영) |
| **`2B`** | [digital-twin-b](https://github.com/intel7-team2/digital-twin-b) *(우리 팀)* | 입고(RFID①) · AS/RS 24칸 에이징/발열 격리 · 메인/재검사(`ΔV`·`IR`·`온도`) · V7 2층 분류/팔레타이저 | **미반영 (`미정`)** — 로컬 SQLite(`inspection.db` 4개 테이블)만 별도 존재 |

### 1-2. 현재 `battery-db`에 이미 존재하는 테이블 목록 (총 22개)

#### (1) 전 라인 공통 테이블 (5개 + API 관리 1개) — `2A` · `PACK` · `2B` 공동 사용
`01_tables.sql`에 이미 `line IN ('2A', 'PACK', '2B')` 제약조건이 열려 있어 **후공정(`2B`)도 그대로 행을 추가해 재사용**합니다.

| 테이블명 | 기본키(PK) | 용도 및 특징 |
| :--- | :--- | :--- |
| `station` | `station_code` (`text`) | 라인별 설비/스테이션 마스터 (`2A` 17개, `PACK` 6개 시드 등록됨 · **`2B` 추가 필요**) |
| `sim_run` | `run_id` (`int identity`) | 시연/시험 회차 구분 (Factory I/O 재시작 시 PLC 번호가 1부터 다시 시작하는 충돌 방지) |
| `event_log` | `event_id` (`uuid`) | 모든 수집 이벤트 원본 (`payload jsonb`, `uuid5`로 재전송 중복 자동 제거) |
| `equipment_state` | `id` (`bigint`) | 설비 상태 전이 이력 (`idle`, `busy`, `blocked`, `starved`, `fault`, `stopped` — 주기 폴링 대신 상태 변경 시에만 1행 기록) |
| `alarm` | `id` (`bigint`) | 알람 발생(`raised_at`) · 확인(`acked_at`) · 해제(`cleared_at`) 및 심각도(`1~3`) |
| `api_access_log` | `id` (`bigint`) | (`05_api.sql`) FastAPI 수집/조회 키별 호출 감사 로그 |

#### (2) 전공정 1단계 — 셀 선별(`2A`, `digital-twin-a`) 기존 테이블 (7개)

| 테이블명 | 기본키(PK) | 주요 컬럼 및 역할 |
| :--- | :--- | :--- |
| `lot` | `lot_code` (`text`) | 입고 셀 LOT 번호 및 현재 보류 여부(`is_held`, 트리거 자동 동기화) |
| `lot_hold` | `id` (`bigint`) | LOT 단위 불량 누적(`ng_count`, 기준 3건) 보류·해제 이력 |
| `criteria_set` | `id` (`int`) | `2A` 셀 OCV 상·하한, IR 상한, A/B/C 등급 경계값 버전 이력 |
| `cell_box` | `box_id` (`text`) | 동일 등급(`A`/`B`/`C`) 4셀 키팅 박스 상태(`filling` → `full` → `handed_over` → `consumed`) |
| `cell` | `cell_id` (`text`) | 개별 셀 마스터 (`R0012-000037` 형식, `(run_id, plc_no)` 유일, 소속 `lot_code` · `box_id` · `grade`) |
| `cell_inspection` | `id` (`bigint`) | 셀 검사 이력 (`kind`: `id_read` / `appearance` / `electrical`, `attempt`: 1차/재검, `ocv_mv`, `ir_mohm`) |
| `supply_handoff` | `request_id` (`text`) | `2A` 셀 박스를 `PACK` 또는 `2B`로 배출·수신 확인하는 인계 테이블 |

#### (3) 전공정 2단계 — 팩 조립(`PACK`, 카트리지 보고서 라인) 기존 초안 테이블 (9개)
`battery-db/schema/01_tables.sql` 3절에 정의되어 있는 팩 조립 라인 테이블입니다.

| 테이블명 | 기본키(PK) | 주요 컬럼 및 역할 |
| :--- | :--- | :--- |
| `customer_order` | `order_id` (`text`) | 고객 주문 (`web`/`manual`, `pack_type` 4/6, 주문 수량, 상태) |
| `pack_recipe` | `recipe_id` (`int`) | 4S/6S 팩 조립 레시피 버전 마스터 |
| `recipe_slot` | `(recipe_id, slot_no)` | 레시피별 슬롯(`1~6`) 목표 셀 방향 (`1`: `+극 위`, `2`: `−극 위`) |
| `work_order` | `job_id` (`text`) | 현장 작업 지시 (`order_id`, `pack_type`, `recipe_id`, `queued`/`running`/`done`) |
| `pallet` | `pallet_id` (`text`) | 하우징 이송용 팔레트/트레이 QR 마스터 |
| `pack` | `pack_id` (`text`) | 조립 팩 마스터 (`status`: `identified`→`assembling`→`assembled`→`lidded`→`tested`→`sorted`, `final_result`: `OK`/`NG`) |
| `pack_slot` | `(pack_id, slot_no)` | 슬롯별 투입 셀 매핑 (`cell_id UNIQUE`, `source_box_id`, 실제 방향 `orientation`) |
| `pack_inspection` | `id` (`bigint`) | 전공정 팩 검사 이력 (`kind`: `assembly_vision` / `voltage`, `pack_voltage_mv`, `ng_reason`) |
| `rework` | `id` (`bigint`) | 빈 슬롯·방향 오류 등 재작업 이력 |

#### (4) 현재 `battery-db`에 정의된 기존 Grafana 뷰 (9개, `02_views.sql`)
* `v_cell_electrical_latest`, `v_box_spread`, `v_set_spread_compare`, `v_run_yield`, `v_tester_stats`, `v_equipment_time`, `v_lot_status`, `v_pack_trace`, `v_alarm_open`

---

### 1-3. 전공정 최신 보고서(11/24·11/26) ↔ `battery-db` ↔ 후공정(`digital-twin-b`) 정합성 점검

문서와 코드를 교차 검증한 결과, 팀 간 연결 시 반드시 짚고 넘어가야 할 **4가지 스키마 차이점**이 확인되었습니다.

> [!WARNING]
> 1. **전공정(`PACK`) 비전 2단계 분리 및 아두이노 포고핀 재접촉 미반영**: [카트리지 라인 보고서](https://claude.ai/artifact/BgiEAtN6Wo8GdoXshRqRBu) 11/24·11/26 개정안에서는 검사가 **Vision 1(셀 방향)** · **Vision 2(뚜껑 안착·포켓 방향)** · **팩 전압(1/5 분압 + `< 1.0 V` 시 포고핀 1회 재접촉)** 3곳이며 재작업 없이 NG 트레이로 직행합니다. 반면 `battery-db`의 `pack_inspection` 초안은 `kind IN ('assembly_vision', 'voltage')`만 허용하고 `lid_vision`, `< 1.0 V 접촉불량`(`contact_open`), `역삽입 의심 7~8V`(`reverse_suspect`), `pogo_retry_count`가 빠져 있습니다.
> 2. **전공정 셀 개별 ID 유무**: 11/24 전공정 개정안은 `+ 위 트레이` / `− 위 트레이`에서 셀 개별 측정·QR 리딩 없이 투입합니다. 이 경우 `pack_slot.cell_id NOT NULL` 제약이 있으면 실물 팩 기록이 막히므로 `cell_id` NULL 허용 또는 가상 매핑 합의가 필요합니다.
> 3. **PACK ID 타입 차이 (`text` vs `1~32767` 정수)**: `battery-db`의 `pack.pack_id`는 `text`인 반면, 후공정 PLC(`D1516`)와 Factory I/O RFID(`idx0`)는 16비트 정수(`1~32767`)를 사용합니다. `2A`의 `cell` 테이블(`cell_id text PK` + `(run_id, plc_no) UNIQUE`)과 동일하게 후공정에서도 **`pack_2b_id text PK` + `(run_id, plc_pack_no) UNIQUE` + `upstream_pack_id text REFERENCES pack`** 구조로 연결하는 것이 가장 안전합니다.
> 4. **내부저항(IR) 단위 정밀도 차이**: `2A`는 `ir_mohm`(`1 mΩ` 정수)을 쓰지만, 후공정(`2B`) [measurement_engine.py](https://github.com/intel7-team2/digital-twin-b/blob/main/measurement_engine.py)는 팩 IR 기준이 `10.00 / 12.80 mΩ`이라 **`0.01 mΩ` 단위 정수(`ir_x100`)** 를 씁니다. 컬럼명에 단위를 명시(`ir_uohm_x10` 또는 `ir_x100_mohm`)하고 Grafana 뷰에서 `numeric(6,2)`(`mΩ`)로 변환해 주어야 혼동이 없습니다.

---

## 2. 후공정(`2B`) Grafana SCADA용 추천 테이블 및 뷰 리스트

`battery-db`의 핵심 설계 원칙(**① 한 테이블은 한 팀만 쓰기(`writer_2b`)**, **② 주기적 센서 폴링 누적 금지·이벤트/상태 전이만 기록**, **③ 이력 삭제 금지**, **④ Grafana는 `statement_timeout = 10s` 보호를 위해 전용 View 조회**)을 100% 준수하는 구성안입니다.

### 2-1. 추천 구성 요약 (공통 재사용 5개 + `2B` 신규 테이블 6개 + Grafana 뷰 5개)

| 구분 | 이름 | 유형 | 쓰기 주체 | 설명 및 대응 PLC 번지 (`1500~19FF`) |
| :--- | :--- | :---: | :---: | :--- |
| **공통 재사용**<br>*(기존 테이블)* | `station` | Table | 초기 시드 | `2B` 설비 10개 스테이션 코드 등록 (`2B-IN`, `2B-CRA`, `2B-ASRS`, `2B-M1` 등) |
| | `sim_run` | Table | `writer_2b` | `line = '2B'` 시연/시험 회차 시작·종료 기록 |
| | `event_log` | Table | `writer_2b` | `source = '2B'` PLC 핸드셰이크·게이트 통과 원본 JSONB 로그 (중복 방지) |
| | `equipment_state` | Table | `writer_2b` | 크레인·검사기·라인 상태 전이 (`M1950` 운전/정지, `M1800` 재검사 만차 `blocked` 등) |
| | `alarm` | Table | `writer_2b` | `M1500`(비상정지), `M1951~1957`(크기불일치·RFID·Python 무응답), `M1690`(발열) 이력 |
| **`2B` 신규**<br>*(`06_2b_tables.sql`)* | **`pack_criteria_2b`** | Table | `writer_2b` | 4S/6S 셀당 `ΔV`·`AC-IR`·`온도` 판정 기준 및 LOCK 해제 시간(`20s`) 버전 관리 |
| | **`pack_2b`** | Table | `writer_2b` | 후공정 투입 팩 마스터 (`D1516` PACK ID, `D1518/1519` 크기 대조, 최종 `GOOD`/`NG`/`ISO`) |
| | **`asrs_storage_log`** | Table | `writer_2b` | AS/RS 24칸(`1~24`) 크레인 A 입고 ~ 크레인 B 출고(정상/발열 우선인출) 체류 이력 |
| | **`asrs_slot_lock`** | Table | `writer_2b` | 이상 발열(`M1690`) 발생 칸 LOCK 시작 ~ 자동(`20s`)/수동(`M1961`) 해제 이력 |
| | **`pack_2b_inspection`** | Table | `writer_2b` | 메인(`D1700~03`) · 재검사(`D1730~33`) · 발열격리(`D1650~53`) 회차별 계측 이력 |
| | **`pallet_shipment_2b`** | Table | `writer_2b` | V7 2층 팔레타이저 출하 묶음 이력 (GOOD 2박스=1팔레트, 배치 끝 1박스 배출 `T1581`) |
| **Grafana 뷰**<br>*(`07_2b_views.sql`)* | **`v_2b_run_yield`** | View | 읽기 전용 | 런별 투입·GOOD·NG(원인별)·발열격리(`ISO`)·재검 회복률·수율(`D1900~1904` 검증) |
| | **`v_2b_rack_current`** | View | 읽기 전용 | **주기 폴링 없이** `asrs_storage_log` + `asrs_slot_lock`으로 계산하는 **실시간 24칸 현황판** |
| | **`v_2b_tester_stats`** | View | 읽기 전용 | 메인 검사기(`2B-M1`)·재검사기(`2B-M2`) 처리량, NG율, 평균 응답 시간(안건 `A31` 감시) |
| | **`v_2b_pack_summary`** | View | 읽기 전용 | 팩별 입고 → 에이징 시간 → 1차/재검 계측값 → 최종 판정·출하 팔레트 요약 |
| | **`v_full_pack_genealogy`** | View | 읽기 전용 | **`2A`(셀·LOT·등급 박스) → `PACK`(조립·비전·초기전압) → `2B`(에이징·특성검사·출하)** 전 공정 추적 |

### 2-2. 전체 전·후공정 통합 ERD

```mermaid
erDiagram
    lot ||--o{ cell : "2A 셀 입고"
    cell ||--o{ cell_inspection : "2A OCV/IR"
    cell_box ||--o{ cell : "4셀 키팅"
    pack ||--o{ pack_slot : "PACK 슬롯 조립"
    cell ||--o| pack_slot : "셀 투입"
    pack ||--o{ pack_inspection : "Vision 1/2 및 전압"

    sim_run ||--o{ pack_2b : "2B 운전 회차"
    pack |o--o{ pack_2b : "전공정 PACK 인계"
    pallet_shipment_2b |o--o{ pack_2b : "V7 2층 팔레타이징"
    pack_2b ||--o{ asrs_storage_log : "AS/RS 24칸 입출고"
    pack_2b |o--o{ asrs_slot_lock : "발열 칸 LOCK 유발"
    pack_criteria_2b ||--o{ pack_2b_inspection : "판정 기준 적용"
    pack_2b ||--o{ pack_2b_inspection : "메인/재검사/격리 계측"

    station ||--o{ equipment_state : "설비 상태 전이"
    station ||--o{ alarm : "설비 알람"
    station ||--o{ event_log : "원본 이벤트"

    pack_2b {
        text pack_2b_id PK
        int run_id FK
        int plc_pack_no
        text upstream_pack_id FK
        smallint cell_count
        text status
        text final_result
        text ng_cause
    }
    asrs_storage_log {
        bigint id PK
        smallint slot_no
        text pack_2b_id FK
        timestamptz stored_at
        timestamptz out_at
        text out_reason
    }
    asrs_slot_lock {
        bigint id PK
        smallint slot_no
        text trigger_pack_id FK
        timestamptz locked_at
        timestamptz released_at
    }
    pack_2b_inspection {
        bigint id PK
        text pack_2b_id FK
        text station_code FK
        smallint attempt
        int dv_mv
        int ir_x100_mohm
        int temp_x10_c
        smallint verdict_code
    }
    pallet_shipment_2b {
        text shipment_id PK
        int run_id FK
        smallint box_count
        boolean is_partial
    }
```

---

## 3. 영역별 상세 스키마 추천안 (PostgreSQL 16 DDL)

아래 SQL은 `battery-db` 저장소의 명명 규칙·제약조건·권한 구조에 맞춰 바로 `schema/06_2b_tables.sql` 및 `schema/07_2b_views.sql`로 추가할 수 있도록 작성한 상세 스키마입니다.

### 3-1. 공통 마스터 확장 — `2B` 스테이션 시드 등록 (`station`)
후공정 V7(1층 검사 + 2층 분류) 흐름에 맞춘 10개 스테이션 코드입니다.

```sql
-- 2B 후공정 스테이션 등록 (03_seed.sql 확장)
INSERT INTO station (station_code, line, name, kind, lane, sort_order) VALUES
    ('2B-IN',   '2B', '입고 · RFID① · 크기대조',  'infeed',   NULL, 210),
    ('2B-CRA',  '2B', 'AS/RS 입고 크레인 A',       'robot',    1,    220),
    ('2B-ASRS', '2B', '에이징 랙 (6열×4단 24칸)',  'lane',     NULL, 225),
    ('2B-CRB',  '2B', 'AS/RS 출고 크레인 B',       'robot',    2,    230),
    ('2B-TT1',  '2B', '1차 분리 · 발열 격리 레일', 'sorter',   NULL, 240),
    ('2B-M1',   '2B', '메인 특성검사기 (RFID②)',   'tester',   1,    250),
    ('2B-M2',   '2B', '재검사 특성검사기 (RFID③)', 'retest',   2,    260),
    ('2B-E1',   '2B', '2층 이송 엘리베이터 E1',    'lane',     NULL, 270),
    ('2B-PNP',  '2B', '2층 픽앤플레이스 분류',     'sorter',   NULL, 280),
    ('2B-PAL',  '2B', 'GOOD 팔레타이저 · 배출',    'packer',   NULL, 290)
ON CONFLICT (station_code) DO NOTHING;
```

---

### 3-2. 영역 ① — 후공정 기준정보 및 출하 묶음 (`pack_criteria_2b`, `pallet_shipment_2b`)

* **`pack_criteria_2b`**: 셀 1개당 기준값(`CELL_DV`, `CELL_IR`, `TEMP_NG`)을 버전별로 기록합니다. 4S/6S 판정 시 `셀 기준 × cell_count` 규칙([measurement_engine.py](https://github.com/intel7-team2/digital-twin-b/blob/main/measurement_engine.py) D8)을 그대로 반영합니다.
* **`pallet_shipment_2b`**: V7 2층 팔레타이저에서 GOOD 상자 2개(배치 종료 10분 대기 시 1개 홀수 배출 `T1581`)를 한 팔레트로 묶어 내보낸 출하 단위입니다.

```sql
-- 후공정 판정 기준 버전 (셀 1개 기준값 저장, 팩 상한 = 셀 기준 × cell_count)
CREATE TABLE IF NOT EXISTS pack_criteria_2b (
    id                  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cell_dv_pass_mv     integer NOT NULL DEFAULT 80,    -- 4S: 320 mV, 6S: 480 mV
    cell_dv_retest_mv   integer NOT NULL DEFAULT 150,   -- 4S: 600 mV, 6S: 900 mV
    cell_ir_pass_x100   integer NOT NULL DEFAULT 250,   -- 0.01 mΩ 단위 (2.50 mΩ -> 4S 10.00 / 6S 15.00 mΩ)
    cell_ir_retest_x100 integer NOT NULL DEFAULT 320,   -- 0.01 mΩ 단위 (3.20 mΩ -> 4S 12.80 / 6S 19.20 mΩ)
    temp_ng_x10_c       integer NOT NULL DEFAULT 380,   -- 0.1 °C 단위 (38.0 °C 초과 시 NG-TEMP)
    retest_limit        smallint NOT NULL DEFAULT 1,    -- 재검사 최대 1회
    lock_release_sec    integer NOT NULL DEFAULT 20,    -- 발열 칸 자동 LOCK 해제 시간(초)
    valid_from          timestamptz NOT NULL DEFAULT now(),
    changed_by          text NOT NULL DEFAULT 'init',
    note                text,
    CHECK (cell_dv_pass_mv < cell_dv_retest_mv),
    CHECK (cell_ir_pass_x100 < cell_ir_retest_x100)
);

-- V7 2층 팔레타이저 GOOD 출하 묶음
CREATE TABLE IF NOT EXISTS pallet_shipment_2b (
    shipment_id   text PRIMARY KEY,                     -- 예: 'SHP-R0005-001'
    run_id        integer REFERENCES sim_run,
    box_count     smallint NOT NULL CHECK (box_count IN (1, 2)),
    is_partial    boolean NOT NULL DEFAULT false,       -- T1581(10분 대기 홀수 1박스 배출) 여부
    dispatched_at timestamptz NOT NULL DEFAULT now()
);
```

---

### 3-3. 영역 ② — 후공정 팩 마스터 및 특성검사 이력 (`pack_2b`, `pack_2b_inspection`)

기존 로컬 SQLite의 `packs` · `results` · `measurements` 역할을 수행하면서 전공정 `pack` 테이블과 매끄럽게 연결합니다.

| 컬럼명 (`pack_2b`) | 타입 | 대응 번지 / 출처 | 설명 |
| :--- | :--- | :--- | :--- |
| `pack_2b_id` | `text PK` | 수집기 생성 | 전역 유일 키 (가상 런: `'P0005-00017'`, 실물 연동 시 전공정 `pack_id`와 동일 사용 가능) |
| `run_id` | `int FK` | `sim_run` | 시뮬레이션 회차 (실물 단독 운전 시 `NULL` 허용) |
| `plc_pack_no` | `int` | `D1516` / RFID `idx0` | PLC 내부 PACK ID (`1~32767`, `(run_id, plc_pack_no)` 복합 유일) |
| `upstream_pack_id` | `text FK` | `pack.pack_id` | 전공정(`PACK`) 테이블의 원본 팩 ID (전공정 미연결 단독 시연 시 `NULL` 허용) |
| `cell_count` | `smallint` | `D1518` / RFID `idx9` | `4` (4S 2×2 Medium box) 또는 `6` (6S 2×3 Large box) |
| `size_sensor_code` | `smallint` | `D1519` (`X1511`) | 높이 센서 판별값 (`1`: 4S, `2`: 6S) — 불일치 시 `M1951` 알람 |
| `c_pack_mv` | `int` | RFID `idx1` | 전공정에서 인계된 초기 팩 전압 (`mV`, 향후 안건 `A1` OCV1−OCV2 계산에 활용) |
| `status` | `text` | 공정 단계 | `infeed` → `aging` → `testing` → `retest` → `good_out` / `ng_out` / `isolated` |
| `final_result` | `text` | 최종 결과 | `GOOD` (양품) / `NG` (검사 불량) / `ISO` (보관 중 발열 격리) |
| `ng_cause` | `text` | 불량 사유 | `DV` (`3`), `IR` (`4`), `TEMP` (`5`), `SIZE_MISMATCH`, `RFID_FAIL` |

```sql
CREATE TABLE IF NOT EXISTS pack_2b (
    pack_2b_id       text PRIMARY KEY,
    run_id           integer REFERENCES sim_run,
    plc_pack_no      integer NOT NULL CHECK (plc_pack_no BETWEEN 1 AND 32767),
    rfid_serial      integer,                           -- D1517 태그 시리얼
    upstream_pack_id text REFERENCES pack(pack_id),     -- 전공정 pack 테이블 연결 키
    cell_count       smallint NOT NULL CHECK (cell_count IN (4, 6)),
    box_kind         text NOT NULL CHECK (box_kind IN ('SMALL', 'MEDIUM', 'LARGE')),
    size_sensor_code smallint,                          -- D1519
    c_pack_mv        integer,                           -- 전공정 인계 팩 전압(mV)
    status           text NOT NULL DEFAULT 'infeed'
                     CHECK (status IN ('infeed', 'aging', 'isolated', 'testing', 'retest', 'good_out', 'ng_out')),
    final_result     text CHECK (final_result IN ('GOOD', 'NG', 'ISO')),
    ng_cause         text CHECK (ng_cause IN ('DV', 'IR', 'TEMP', 'SIZE_MISMATCH', 'RFID_FAIL')),
    final_station    text REFERENCES station(station_code),
    retest_count     smallint NOT NULL DEFAULT 0,
    shipment_id      text REFERENCES pallet_shipment_2b(shipment_id),
    infeed_at        timestamptz NOT NULL DEFAULT now(),
    completed_at     timestamptz,
    UNIQUE (run_id, plc_pack_no)
);
CREATE INDEX IF NOT EXISTS pack_2b_run_idx      ON pack_2b (run_id, infeed_at DESC);
CREATE INDEX IF NOT EXISTS pack_2b_upstream_idx ON pack_2b (upstream_pack_id);

-- 후공정 계측 이력 (1회 측정 = 1행, 이력 비삭제 원칙 준수)
CREATE TABLE IF NOT EXISTS pack_2b_inspection (
    id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    pack_2b_id    text NOT NULL REFERENCES pack_2b(pack_2b_id),
    station_code  text NOT NULL REFERENCES station(station_code), -- '2B-TT1'(격리), '2B-M1'(메인), '2B-M2'(재검)
    attempt       smallint NOT NULL DEFAULT 1 CHECK (attempt IN (0, 1, 2)), -- 0:발열격리, 1:메인, 2:재검
    dv_mv         integer NOT NULL DEFAULT 0,           -- D1701 / D1731 (격리 시 0)
    ir_x100_mohm  integer NOT NULL DEFAULT 0,           -- D1702 / D1732 (0.01 mΩ 단위, 격리 시 0)
    temp_x10_c    integer NOT NULL,                     -- D1703 / D1733 / D1652 (0.1 °C 단위)
    verdict_code  smallint NOT NULL CHECK (verdict_code BETWEEN 1 AND 5), -- 1:PASS, 2:RETEST, 3:NG-DV, 4:NG-IR, 5:NG-TEMP
    criteria_id   integer REFERENCES pack_criteria_2b(id),
    started_at    timestamptz,                          -- MEAS_REQ=1 감지 시각 (응답 지연 측정용)
    measured_at   timestamptz NOT NULL DEFAULT now(),   -- MEAS_DONE=1 회신 시각
    event_id      uuid REFERENCES event_log(event_id),
    UNIQUE (pack_2b_id, station_code, attempt)
);
CREATE INDEX IF NOT EXISTS pack_2b_insp_time_idx ON pack_2b_inspection (measured_at DESC);
```

---

### 3-4. 영역 ③ — AS/RS 24칸 자동창고 입·출고 및 발열 LOCK 이력 (`asrs_storage_log`, `asrs_slot_lock`)

> [!TIP]
> **주기적 폴링 없이 Grafana에서 실시간 24칸 그리드를 그리는 핵심 구조**입니다.
> 크레인 A가 입고할 때 `INSERT`(`out_at = NULL`), 크레인 B가 출고할 때 `UPDATE SET out_at = now()`만 수행하면, DB에 불필요한 주기 데이터를 쌓지 않으면서도 `out_at IS NULL` 조건으로 현재 점유 칸을 즉시 조회하고 에이징 체류 시간(`out_at - stored_at`) 통계까지 얻을 수 있습니다.

```sql
-- AS/RS 6열×4단(24칸) 입·출고 이력
CREATE TABLE IF NOT EXISTS asrs_storage_log (
    id                bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    run_id            integer REFERENCES sim_run,
    slot_no           smallint NOT NULL CHECK (slot_no BETWEEN 1 AND 24), -- R01~R24 (1~3열:4S, 4~6열:6S)
    crane_target_pos  smallint CHECK (crane_target_pos BETWEEN 1 AND 54), -- (단-1)*9 + 열 (안건 A27)
    pack_2b_id        text NOT NULL REFERENCES pack_2b(pack_2b_id),
    stored_at         timestamptz NOT NULL DEFAULT now(),                 -- 크레인 A 적재 완료 시각
    out_at            timestamptz,                                        -- 크레인 B 인출 완료 시각 (NULL이면 현재 보관중)
    out_reason        text CHECK (out_reason IN ('normal', 'overheat', 'reset')),
    overheat_temp_x10 integer,                                            -- M1690 발열 인출 시 가상 온도(0.1 °C)
    CHECK (out_at IS NULL OR out_at >= stored_at)
);
-- 같은 런에서 한 칸에 동시에 2개 팩이 들어갈 수 없음 (현재 보관 중인 행은 칸당 1개)
CREATE UNIQUE INDEX IF NOT EXISTS asrs_slot_occupied_uq
    ON asrs_storage_log (coalesce(run_id, 0), slot_no) WHERE out_at IS NULL;

-- 이상 발열(M1690) 칸 LOCK 및 해제 이력 (2A의 lot_hold와 동일 패턴)
CREATE TABLE IF NOT EXISTS asrs_slot_lock (
    id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    run_id          integer REFERENCES sim_run,
    slot_no         smallint NOT NULL CHECK (slot_no BETWEEN 1 AND 24),
    trigger_pack_id text REFERENCES pack_2b(pack_2b_id),
    locked_at       timestamptz NOT NULL DEFAULT now(),
    released_at     timestamptz,                                          -- NULL이면 현재 LOCK 상태
    release_type    text CHECK (release_type IN ('auto_timer', 'manual_reset')), -- 20초 자동해제 / M1961 초기화
    CHECK (released_at IS NULL OR released_at >= locked_at)
);
CREATE UNIQUE INDEX IF NOT EXISTS asrs_slot_lock_open_uq
    ON asrs_slot_lock (coalesce(run_id, 0), slot_no) WHERE released_at IS NULL;
```

---

### 3-5. 영역 ④ — Grafana 대시보드 전용 조회 뷰 (`07_2b_views.sql`)

`battery-db` 아키텍처 제안서의 규칙(*"패널마다 복잡한 SQL을 쓰지 말고 DB 뷰로 통일"*)에 맞춘 5개 핵심 뷰입니다.

```sql
-- 1) 런별 후공정 수율 및 게이트 카운터 대조 뷰 (PLC D1900~D1904 검증 겸용)
CREATE OR REPLACE VIEW v_2b_run_yield AS
SELECT p.run_id,
       count(*)                                                       AS packs_in,
       count(*) FILTER (WHERE p.final_result = 'GOOD')                AS cnt_good,      -- D1900
       count(*) FILTER (WHERE p.final_result = 'NG')                  AS cnt_ng,        -- D1901
       count(*) FILTER (WHERE p.final_result = 'ISO')                 AS cnt_iso,       -- D1902
       count(*) FILTER (WHERE p.ng_cause = 'DV')                      AS ng_dv,
       count(*) FILTER (WHERE p.ng_cause = 'IR')                      AS ng_ir,
       count(*) FILTER (WHERE p.ng_cause = 'TEMP' AND p.final_result = 'NG') AS ng_temp,
       count(*) FILTER (WHERE p.retest_count > 0)                     AS retested,
       count(*) FILTER (WHERE p.retest_count > 0 AND p.final_result = 'GOOD') AS retest_recovered,
       round(100.0 * count(*) FILTER (WHERE p.final_result = 'GOOD')
             / nullif(count(*) FILTER (WHERE p.final_result IS NOT NULL), 0), 1) AS yield_pct -- D1904 / 10.0
FROM pack_2b p
GROUP BY p.run_id;

-- 2) AS/RS 24칸(6열×4단) 실시간 상태 뷰 (빈칸 1~24까지 항상 24행 반환 -> Grafana Canvas/Grid 직결)
CREATE OR REPLACE VIEW v_2b_rack_current AS
WITH grid AS (
    SELECT s AS slot_no,
           ((s - 1) % 6) + 1 AS col_no,
           ((s - 1) / 6) + 1 AS row_level,
           CASE WHEN ((s - 1) % 6) + 1 <= 3 THEN '4S' ELSE '6S' END AS zone_type
    FROM generate_series(1, 24) AS s
)
SELECT g.slot_no, g.col_no, g.row_level, g.zone_type,
       occ.run_id,
       occ.pack_2b_id,
       p.plc_pack_no,
       p.cell_count,
       CASE
           WHEN lck.id IS NOT NULL THEN 'LOCK'
           WHEN occ.id IS NOT NULL THEN 'AGING'
           ELSE 'EMPTY'
       END AS slot_state,
       round(extract(epoch FROM (now() - occ.stored_at))::numeric, 0) AS aging_sec,
       round(extract(epoch FROM (now() - lck.locked_at))::numeric, 0) AS lock_elapsed_sec
FROM grid g
LEFT JOIN asrs_storage_log occ ON occ.slot_no = g.slot_no AND occ.out_at IS NULL
LEFT JOIN pack_2b p            ON p.pack_2b_id = occ.pack_2b_id
LEFT JOIN asrs_slot_lock lck   ON lck.slot_no = g.slot_no AND lck.released_at IS NULL;

-- 3) 메인 검사기(2B-M1) · 재검사기(2B-M2) 성능 및 단위 변환 뷰 (V, mΩ, °C 실수 변환 완료)
CREATE OR REPLACE VIEW v_2b_tester_stats AS
SELECT i.station_code, p.run_id, p.cell_count,
       count(*)                                                        AS tests,
       round(avg((i.verdict_code IN (3, 4, 5))::int) * 100, 1)         AS ng_pct,
       round(avg(i.dv_mv / 1000.0)::numeric, 3)                        AS avg_dv_v,
       round(avg(i.ir_x100_mohm / 100.0)::numeric, 2)                  AS avg_ir_mohm,
       round(avg(i.temp_x10_c / 10.0)::numeric, 1)                     AS avg_temp_c,
       round(avg(extract(epoch FROM i.measured_at - i.started_at) * 1000)::numeric, 0) AS avg_resp_ms
FROM pack_2b_inspection i
JOIN pack_2b p ON p.pack_2b_id = i.pack_2b_id
WHERE i.attempt IN (1, 2)
GROUP BY i.station_code, p.run_id, p.cell_count;

-- 4) 후공정 팩별 이력 요약 뷰 (단위 변환 포함)
CREATE OR REPLACE VIEW v_2b_pack_summary AS
SELECT p.pack_2b_id, p.run_id, p.plc_pack_no, p.upstream_pack_id,
       p.cell_count, p.box_kind, p.status, p.final_result, p.ng_cause, p.retest_count,
       round(p.c_pack_mv / 1000.0, 3)        AS c_pack_v,
       round(last_i.dv_mv / 1000.0, 3)       AS final_dv_v,
       round(last_i.ir_x100_mohm / 100.0, 2) AS final_ir_mohm,
       round(last_i.temp_x10_c / 10.0, 1)    AS final_temp_c,
       p.shipment_id, p.infeed_at, p.completed_at
FROM pack_2b p
LEFT JOIN LATERAL (
    SELECT dv_mv, ir_x100_mohm, temp_x10_c
    FROM pack_2b_inspection i
    WHERE i.pack_2b_id = p.pack_2b_id
    ORDER BY i.attempt DESC, i.id DESC
    LIMIT 1
) last_i ON true;

-- 5) 전 공정(2A 셀 -> PACK 조립 -> 2B 후공정) 통합 계보 추적 뷰
CREATE OR REPLACE VIEW v_full_pack_genealogy AS
SELECT p2b.pack_2b_id, p2b.run_id AS run_2b, p2b.plc_pack_no,
       p2b.final_result AS result_2b, p2b.ng_cause AS ng_cause_2b,
       pk.pack_id AS upstream_pack_id, pk.final_result AS result_pack,
       ps.slot_no, ps.orientation AS slot_orientation,
       c.cell_id, c.lot_code, c.grade AS cell_grade, ps.source_box_id,
       ce.ocv_mv AS cell_ocv_mv, ce.ir_mohm AS cell_ir_mohm
FROM pack_2b p2b
LEFT JOIN pack pk                    ON pk.pack_id = p2b.upstream_pack_id
LEFT JOIN pack_slot ps               ON ps.pack_id = pk.pack_id
LEFT JOIN cell c                     ON c.cell_id = ps.cell_id
LEFT JOIN v_cell_electrical_latest ce ON ce.cell_id = c.cell_id;
```

---

### 3-6. 영역 ⑤ — `writer_2b` 쓰기 권한 분리 (`04_roles.sql` 확장)

`battery-db`의 역할 분리 원칙에 맞춰 `writer_2b`는 공통 이벤트/상태/알람 테이블과 `2B` 전용 6개 테이블에만 쓸 수 있고, `grafana` 계정은 모든 테이블·뷰를 읽기 전용으로 조회합니다.

```sql
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'writer_2b') THEN
        CREATE ROLE writer_2b LOGIN;
    END IF;
END $$;

GRANT USAGE ON SCHEMA public TO writer_2b;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO reader, grafana, writer_2b;

-- 공통 테이블 쓰기 권한
GRANT INSERT ON event_log, equipment_state, alarm, sim_run TO writer_2b;
GRANT UPDATE (ended_at)                       ON equipment_state TO writer_2b;
GRANT UPDATE (acked_at, acked_by, cleared_at) ON alarm           TO writer_2b;
GRANT UPDATE (ended_at, note)                 ON sim_run         TO writer_2b;

-- 2B 전용 테이블 쓰기 권한
GRANT INSERT, UPDATE ON pack_criteria_2b, pallet_shipment_2b, pack_2b,
                        pack_2b_inspection, asrs_storage_log, asrs_slot_lock TO writer_2b;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO writer_2b;
```

---

## 4. Grafana 대시보드 화면 구성 매핑 (`2A` 대시보드 체계와 통일)

전공정 `digital-twin-a`의 Grafana 대시보드 5종 구조(`01 총괄` ~ `05 추적`)와 통일감 있게 `grafana/2b/` 폴더를 구성할 때의 패널 ↔ 뷰 연결표입니다.

| 화면 번호 · 이름 | 추천 Grafana 패널 | 연결 테이블 / 뷰 | 주요 시각화 항목 |
| :--- | :--- | :--- | :--- |
| **01 메인 · 회차 총괄** | `Stat`, `Bar gauge`, `Table` | `v_2b_run_yield`, `v_alarm_open` | 선택 `$run`의 투입 팩 수, 수율(`%`), GOOD / NG(원인별 `ΔV`·`IR`·`온도`) / 발열격리(`ISO`), 현재 활성 알람(`M1500`, `M1951~1957`) |
| **02 공정 · AS/RS 관제** | `Canvas` (평면도 + 24칸 격자) | `v_2b_rack_current`, `equipment_state` | V7 1층·2층 평면도 위 스테이션 상태(`idle`/`busy`/`blocked`/`fault`) + **6열×4단 24칸 실시간 상태(`EMPTY`/`AGING`/`LOCK` 색상 및 `plc_pack_no`)** |
| **03 출하 · 물류 흐름** | `Time series`, `Stat`, `Table` | `pallet_shipment_2b`, `pack_2b` | 분당 검사·배출 처리량, 4S vs 6S 처리 비율, 2층 팔레타이저 완료 팔레트 수 및 홀수 배출(`is_partial`) 내역 |
| **04 특성검사 · 설비 분석** | `Time series`, `Histogram`, `State timeline` | `pack_2b_inspection`, `v_2b_tester_stats`, `v_equipment_time` | 팩 `ΔV(V)` · `AC-IR(mΩ)` · `온도(°C)` 추이 및 판정 상한선(Threshold), 재검사 회복률, OPC/MC 핸드셰이크 응답 시간(`avg_resp_ms`), 크레인·검사기 가동률 |
| **05 전 공정 이력·추적** | `Table` + 변수 검색(`$pack_no`, `$cell_id`) | `v_2b_pack_summary`, `v_full_pack_genealogy`, `event_log` | `PACK ID` 하나로 **2A 셀 LOT·등급·개별 OCV/IR → PACK 조립 슬롯·전압 → 2B 에이징 칸·메인/재검사 계측값·출하 팔레트**까지 원스톱 조회 |

---

## 5. 팀 협의 및 확정이 필요한 주요 결정 사항

공용 DB(`battery-db`) 반영 및 전·후공정 통합 SCADA 연결 전에 각 담당 팀(`DB/2A` · `PACK` · `2B`)과 합의해야 할 6가지 핵심 안건입니다.

### 5-1. 안건별 협의 요약표

| 번호 | 안건명 | 협의 대상 | 선택지 | 권장안 및 근거 |
| :---: | :--- | :---: | :--- | :--- |
| **C-1** | **공용 DB(`battery-db`) 통합 방식** | `2B` ↔ `DB(2A)` | ① `battery-db`에 `06_2b_tables.sql` · `07_2b_views.sql` 추가<br>② `2B` 단독 PostgreSQL 별도 구축 | **①안 권장**: 단일 `grafana` 데이터소스로 `2A`→`PACK`→`2B` 전 공정 계보(`v_full_pack_genealogy`) 조회 가능 |
| **C-2** | **전공정(`PACK`) ↔ 후공정(`2B`) PACK ID 매핑** | `PACK` ↔ `2B` | ① `pack.pack_id`(`text`) 안에 숫자 번호 규칙 통일 (예: `'H0017'` ↔ `D1516 = 17`)<br>② `pack` 테이블에 정수형 `plc_pack_no` 컬럼 추가 | **①+② 병행 권장**: 후공정 PLC(`D1516`)와 RFID(`idx0`)는 16비트 정수(`1~32767`)만 다루므로 1:1 변환 규칙 필수 |
| **C-3** | **전공정(`PACK`) 11/24·11/26 공정 개정 반영** | `PACK` ↔ `DB(2A)` | ① `pack_inspection`에 `lid_vision` · `pogo_retry_cnt` · 신규 `ng_reason` 추가<br>② 기존 `01_tables.sql` 초안 유지 | **①안 권장**: 카트리지 보고서의 최신 공정(Vision 1/2 분리, `< 1.0 V` 1회 재접촉, 재작업 삭제)과 스키마 일치 필요 |
| **C-4** | **전공정 슬롯 투입 시 `cell_id` 필수 여부** | `2A` ↔ `PACK` | ① `pack_slot.cell_id`를 `NULL` 허용으로 완화<br>② 실물 시연에서도 `2A` 출고 박스(`cell_box`)의 가상 `cell_id`를 순서대로 자동 할당 | **②안(불가 시 ①안)**: `NOT NULL` 그대로 두면 셀 QR 리더가 없는 11/24 트레이 공정에서 INSERT 오류 발생 |
| **C-5** | **후공정(`2B`) 수집기 DB 쓰기 경로** | `2B` ↔ `DB(2A)` | ① FastAPI(`POST /events`, `write:2b` 스코프) 경유<br>② SSH 터널(`localhost:5433`) + `writer_2b` 계정 SQL 직접 기록 | **단기 ②안 → 장기 ①안**: 현재 `battery-db`의 `POST /events`는 `event_log`만 적재하므로, 테이블 반영 로직 완성 전에는 `writer_2b` 직결이 빠름 |
| **C-6** | **Grafana 인스턴스 운영 위치** | 전 팀 (`2A`·`PACK`·`2B`) | ① 각 팀 시연 PC의 로컬 Grafana(:3300) + SSH 터널 + 대시보드 JSON Git 공유<br>② 클라우드 VM에 공용 Grafana 1대 설치 | **①안 권장**: 현재 VM(1 GB RAM) 여유 메모리 제약을 피하면서 `grafana/2b/` 폴더로 대시보드 JSON 버전 관리 가능 |

---

### 5-2. 안건별 상세 체크리스트

#### 1) `battery-db` 권한 및 API 확장 요청 사항 (`DB 관리자` 협의)
* `schema/04_roles.sql`에 `writer_2b` 역할 추가 및 `06_2b_tables.sql` 6개 테이블 `INSERT, UPDATE` 권한 부여 (`grafana`, `reader` 역할에는 새 테이블·뷰 `SELECT` 권한 재부여 필요).
* FastAPI 사용 시 `api/app/auth.py`(`WRITE_SCOPES`), `api/app/db.py`(`WRITER_FOR_LINE`), `api/app/routes_write.py`(`Literal["2A", "PACK", "2B"]`)에 `'2B'` 및 `'write:2b'` 추가.

#### 2) 전공정(`PACK`) 스키마 보완 제안 사항 (`팩 조립 팀` 협의)
* `station` 시드에 전공정 최신 스테이션 반영 확인 (`PACK-VIS1` 셀 방향 비전, `PACK-R2` 뚜껑 안착, `PACK-VIS2` 뚜껑 체결 비전, `PACK-VT` 포고핀+아두이노 전압 측정, `PACK-R3` OK/NG 분류).
* `pack_inspection` 테이블 보완 항목:
  * `kind` 허용값: `'cell_vision'`(Vision 1), `'lid_vision'`(Vision 2), `'voltage'`(포고핀 전압) 구분 여부
  * `ng_reason` 허용값: `'contact_open'`(`< 1.0 V` 재접촉 후에도 미통전), `'reverse_suspect'`(`7~8 V` 역삽입 의심), `'lid_misaligned'`(뚜껑 들뜸·방향 불량) 추가 여부
  * 포고핀 재접촉 여부(`pogo_retry_count smallint DEFAULT 0`) 컬럼 추가 여부

#### 3) 후공정(`2B`) 내부 확정 사항 (`우리 팀` 자체 결정)
* **시뮬레이션 vs 실기 구분**: Factory I/O 반복 시험 시에는 `sim_run`에서 새 `run_id`(`purpose = 'demo'` 또는 `'test'`)를 발급받아 기록하고, Grafana 상단 `$run` 변수로 회차를 선택해 조회.
* **단절 대비 로컬 스풀링**: 실습실 인터넷이나 SSH 터널이 일시 끊겨도 PLC 핸드셰이크(`measurement_engine.py serve`)가 멈추지 않도록, 기존 로컬 SQLite(`inspection.db`) 또는 JSONL 스풀에 먼저 기록한 뒤 비동기로 공용 PostgreSQL에 반영하는 구조 채택 여부.
* **팩 `ΔV` 산출 기준 ([확인필요_및_논의사항.md](https://github.com/intel7-team2/digital-twin-b/blob/main/%ED%99%95%EC%9D%B8%ED%95%84%EC%9A%94_%EB%B0%8F_%EB%85%BC%EC%9D%98%EC%82%AC%ED%95%AD.md) 안건 `A1`)**: 현재처럼 시드 난수 `ΔV`를 그대로 쓸지, 전공정 `pack_inspection.pack_voltage_mv`(OCV1)와 후공정 측정 전압(OCV2)의 차이로 계산할지 확정.

