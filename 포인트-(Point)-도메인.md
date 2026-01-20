## 포인트 도메인
# 포인트 시스템 요구사항

## 1. 개요

사용자가 미션 및 게임을 통해 포인트를 적립하고, 상품 구매 시 포인트를 사용할 수 있는 시스템

---

## 2. 핵심 개념

### 2.1 포인트 잔액 (Point Balance)
- 사용자별 현재 보유 포인트
- 실시간 조회 가능
- 음수 불가 (차감 시 잔액 검증 필수)

### 2.2 포인트 이력 (Point History)
- 모든 포인트 적립/차감 기록
- 취소 불가 (Append-Only)
- 추적 가능성 보장

### 2.3 포인트 유형 (Point Type)
- **REVIEW**: 리뷰 작성 적립
- **PAYMENT**: 결제 완료 적립
- **MISSION**: 미션 완료 적립 (향후 확장)
- **GAME**: 게임 완료 적립 (향후 확장)

---

## 3. 기능 요구사항

### 3.1 포인트 조회

#### 3.1.1 잔액 조회
- **API**: `GET /api/v1/point`
- **권한**: 본인만 조회 가능
- **응답**:
  - 현재 잔액
  - 포인트 이력 목록 (최근순)
    - 유형 (적립/차감)
    - 포인트 타입
    - 금액
    - 적용 시각
    - 잔액 (해당 시점)

#### 3.1.2 이력 조회
- 페이징 지원 (Optional)
- 기간별 필터링 (Optional)
- 유형별 필터링 (Optional)

---

### 3.2 포인트 적립

#### 3.2.1 리뷰 작성 적립
- **시점**: 리뷰 작성 완료 시
- **금액**: 1,000 포인트 (고정)
- **조건**: 
  - 구매 확정된 상품에 대해서만 작성 가능
  - 동일 상품에 대해 1회만 적립
- **참조 ID**: 리뷰 ID

#### 3.2.2 결제 완료 적립
- **시점**: 결제 승인 완료 시
- **금액**: 2,000 포인트 (고정)
- **조건**: 결제 상태가 SUCCESS일 때만
- **참조 ID**: 결제 ID

---

### 3.3 포인트 차감

#### 3.3.1 결제 시 사용
- **시점**: 결제 승인 요청 시 (트랜잭션 내)
- **금액**: 사용자 지정 금액
- **조건**:
  - 보유 잔액 이상 사용 불가
  - 0원 이상만 사용 가능
- **참조 ID**: 결제 ID

#### 3.3.2 리뷰 삭제 시 회수
- **시점**: 리뷰 삭제 시
- **금액**: 적립했던 포인트 차감 (1,000 포인트)
- **조건**: 
  - 잔액 부족 시 음수 방지 검증
  - 삭제 시점 기준으로 차감
- **참조 ID**: 리뷰 ID

---

### 3.4 포인트 취소/복구

#### 3.4.1 결제 취소 시
- **적립 포인트 회수**: 결제로 받은 2,000 포인트 차감
- **사용 포인트 복구**: 결제 시 사용한 포인트 재적립
- **시점**: 결제 취소 완료 시 (트랜잭션 내)
- **참조 ID**: 결제 ID

---

## 4. 데이터 모델

### 4.1 포인트 잔액 (point_balance)

| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 잔액 ID |
| user_id | BIGINT | NOT NULL, UNIQUE | 사용자 ID |
| balance | DECIMAL(10,0) | NOT NULL, DEFAULT 0 | 현재 잔액 |
| version | BIGINT | NOT NULL, DEFAULT 0 | 낙관적 락 버전 |
| created_at | DATETIME | NOT NULL | 생성 시각 |
| updated_at | DATETIME | NOT NULL | 수정 시각 |

**인덱스**:
- `udx_user_id`: user_id (UNIQUE)

**제약조건**:
- balance >= 0 (CHECK 제약)

---

### 4.2 포인트 이력 (point_history)

| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 이력 ID |
| user_id | BIGINT | NOT NULL | 사용자 ID |
| type | VARCHAR(20) | NOT NULL | 포인트 유형 (ENUM) |
| reference_id | BIGINT | NOT NULL | 참조 ID (리뷰/결제 ID) |
| amount | DECIMAL(10,0) | NOT NULL | 변동 금액 (양수: 적립, 음수: 차감) |
| balance_after | DECIMAL(10,0) | NOT NULL | 적용 후 잔액 |
| created_at | DATETIME | NOT NULL | 적용 시각 |

**인덱스**:
- `idx_user_id_created_at`: (user_id, created_at DESC)
- `idx_type_reference_id`: (type, reference_id)

**특징**:
- Append-Only (삭제/수정 불가)
- amount가 양수면 적립, 음수면 차감

---

## 5. 비즈니스 규칙

### 5.1 동시성 제어
- **포인트 잔액 변경 시 낙관적 락 사용** (`@Version`)
- 동시 요청 시 재시도 로직 (최대 3회)
- 실패 시 명확한 에러 메시지 반환

### 5.2 트랜잭션 관리
- 포인트 적립/차감은 **원인이 되는 작업과 동일 트랜잭션**에서 처리
  - 예: 결제 승인 트랜잭션 내에서 포인트 적립
  - 예: 리뷰 작성 트랜잭션 내에서 포인트 적립
- 트랜잭션 실패 시 포인트 변경도 함께 롤백

### 5.3 음수 방지
- 차감 전 항상 잔액 검증
- 잔액 부족 시 `POINT_EXCEEDS_BALANCE` 에러 반환
- 엔티티 레벨에서도 음수 검증 (방어적 프로그래밍)

### 5.4 적립 금액
- 리뷰 작성: **1,000 포인트** (상수 관리)
- 결제 완료: **2,000 포인트** (상수 관리)
- 향후 확장성을 위해 `PointAmount` 객체로 관리

### 5.5 중복 적립 방지
- 리뷰 작성: 동일 상품에 대해 1회만 적립 가능
  - `point_history`에 `(type='REVIEW', reference_id={reviewId})` 존재 여부 확인
- 결제 완료: 동일 결제에 대해 1회만 적립 가능
  - `point_history`에 `(type='PAYMENT', reference_id={paymentId})` 존재 여부 확인

---

## 6. 에러 처리

### 6.1 에러 코드

| 코드 | HTTP Status | 메시지 | 설명 |
|------|-------------|--------|------|
| POINT_EXCEEDS_BALANCE | 400 | 보유 포인트를 초과하여 사용할 수 없습니다 | 잔액 부족 |
| POINT_NOT_FOUND | 404 | 포인트 정보를 찾을 수 없습니다 | 포인트 잔액 미존재 |
| POINT_ALREADY_EARNED | 400 | 이미 포인트를 적립받았습니다 | 중복 적립 방지 |
| POINT_CONCURRENCY_FAILED | 409 | 포인트 처리 중 오류가 발생했습니다 | 낙관적 락 실패 |

---

## 7. 기술 구현 가이드

### 7.1 포인트 핸들러 (PointHandler)
- 포인트 적립/차감의 **저수준 작업** 담당
- 다른 서비스에서 호출
- `@Component`로 관리
- **메서드**:
  - `earn(user, type, targetId, amount)`: 포인트 적립
  - `deduct(user, type, targetId, amount)`: 포인트 차감

### 7.2 포인트 서비스 (PointService)
- 포인트 조회 전용
- `@Service`로 관리
- **메서드**:
  - `balance(user)`: 잔액 조회
  - `histories(user)`: 이력 조회

### 7.3 통합 지점
- **ReviewService**: 리뷰 작성/삭제 시 PointHandler 호출
- **PaymentService**: 결제 승인/취소 시 PointHandler 호출
- **CancelService**: 결제 취소 시 PointHandler 호출

### 7.4 초기 데이터
- 사용자 생성 시 `point_balance` 레코드 자동 생성 (balance=0)
- 또는 첫 포인트 적립 시 생성 (Upsert 패턴)

---

## 8. 참고 프로젝트 분석 (dev-practice-commerce)

### 8.1 구조
```
core-api/domain/
├── PointHandler.kt          # 적립/차감 저수준 처리
├── PointService.kt           # 조회 서비스
└── PointAmount.kt            # 적립 금액 상수

storage/db-core/
├── PointBalanceEntity.kt     # 잔액 엔티티 (@Version)
├── PointHistoryEntity.kt     # 이력 엔티티
├── PointBalanceRepository.kt
└── PointHistoryRepository.kt
```

### 8.2 핵심 패턴
- **PointHandler를 Component로 분리**: 재사용성 향상
- **낙관적 락 사용**: `@Version`으로 동시성 제어
- **Append-Only 이력**: 포인트 변동 추적
- **도메인 객체 사용**: Service 간 통신 시 DTO가 아닌 도메인 객체 전달

---

## 9. 향후 확장 가능성

### 9.1 포인트 만료
- 적립일로부터 1년 후 자동 소멸
- 배치 작업으로 만료 처리
- `point_history`에 만료 이력 기록

### 9.2 포인트 선물
- 사용자 간 포인트 전송
- 일일 전송 한도 설정
- 수수료 부과 (Optional)

### 9.3 포인트 등급
- 누적 적립 금액에 따른 등급 부여
- 등급별 추가 적립률 차등 적용

### 9.4 이벤트 적립
- 특정 기간 2배 적립
- 첫 구매 보너스 포인트
- 친구 추천 포인트

---

## 10. 테스트 시나리오

### 10.1 단위 테스트
- [ ] 포인트 적립 시 잔액 증가
- [ ] 포인트 차감 시 잔액 감소
- [ ] 잔액 부족 시 차감 실패
- [ ] 중복 적립 방지
- [ ] 이력 정상 기록

### 10.2 통합 테스트
- [ ] 리뷰 작성 시 포인트 적립
- [ ] 리뷰 삭제 시 포인트 차감
- [ ] 결제 완료 시 포인트 적립
- [ ] 결제 시 포인트 사용
- [ ] 결제 취소 시 포인트 복구

### 10.3 동시성 테스트
- [ ] 동시 적립/차감 요청 시 낙관적 락 동작
- [ ] 재시도 로직 정상 동작
- [ ] 최종 잔액 일치

---

## 11. API 명세 (간략)

### 11.1 포인트 조회
```
GET /api/v1/point
Authorization: Required
Response: {
  userId: Long,
  balance: BigDecimal,
  histories: [
    {
      type: PointType,
      amount: BigDecimal,
      appliedAt: LocalDateTime
    }
  ]
}
```

### 11.2 포인트 적립/차감
- 별도 API 없음
- 리뷰/결제 API 내부에서 자동 처리

---

## 12. 마이그레이션

### 12.1 point_balance 테이블
```sql
CREATE TABLE point_balance (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    balance DECIMAL(10,0) NOT NULL DEFAULT 0,
    version BIGINT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    UNIQUE KEY udx_user_id (user_id),
    CHECK (balance >= 0)
);
```

### 12.2 point_history 테이블
```sql
CREATE TABLE point_history (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    type VARCHAR(20) NOT NULL,
    reference_id BIGINT NOT NULL,
    amount DECIMAL(10,0) NOT NULL,
    balance_after DECIMAL(10,0) NOT NULL,
    created_at DATETIME NOT NULL,
    INDEX idx_user_id_created_at (user_id, created_at DESC),
    INDEX idx_type_reference_id (type, reference_id)
);
```