









## Redis 분산 락과 트랜잭션, 그 순서가 중요한 이유

Redis 기반 분산 락은 멀티스레드 환경에서 공유 자원에 대한 동시 접근을 제어하기 위한 강력한 수단이다. 하지만 트랜잭션과의 순서가 잘못 설정되면, **락은 풀렸지만 트랜잭션은 아직 커밋되지 않은 상태**가 되어 데이터 정합성 문제가 발생할 수 있다.

## ✅ 현재 코드에서의 실행 순서

LockRedisRepository

```java
package com.inity.tickenity.global.lock;

import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Repository;

import java.time.Duration;

@Repository
@RequiredArgsConstructor
public class LockRedisRepository {

    private final StringRedisTemplate redisTemplate;

    public Boolean lock(String key, String value, Duration timeout) {
        return redisTemplate
                .opsForValue()
                .setIfAbsent(key, value, timeout); // NX 옵션 + TTL 부여
    }

    public void unlock(String key, String value) {
        String currentValue = redisTemplate.opsForValue().get(key);
        if (value.equals(currentValue)) {
            redisTemplate.delete(key); // 자신이 Lock을 가지고 있을 때만 해제
        }
    }
}

```

LockService

```java
 public void executeWithLock(String key, Runnable task) {
        String uuid = UUID.randomUUID().toString();
        boolean isLocked = lockRedisRepository.lock(key, uuid, Duration.ofMillis(3000));

        if (!isLocked) {
            throw new BusinessException(ResultCode.LOCK_FAIL, "락 획득 실패");
        }

        try {
            task.run();
        } finally {
            lockRedisRepository.unlock(key, uuid);
        }
    }
```

ReservationService

```java
    @Transactional
    public ReservationIdResponseDto createReservation(
            Long userId,
            ReservationCreateRequestDto reservationCreateRequestDto
    ) {
        String lockKey = "reservation:" + reservationCreateRequestDto.scheduleId() + ":" + reservationCreateRequestDto.seatInformationId();
        AtomicReference<Reservation> savedReservation = new AtomicReference<>();

        lockService.executeWithLock(lockKey, () -> {
            if (reservationRepository.existsBySchedule_IdAndSeatInformation_Id(
                    reservationCreateRequestDto.scheduleId(),
                    reservationCreateRequestDto.seatInformationId())) {
                throw new BusinessException(ResultCode.DB_FAIL, "이미 예약된 좌석입니다.");
            }

            Reservation reservation = Reservation.builder()
                    .user(userRepository.findByIdOrElseThrow(userId))
                    .schedule(scheduleRepository.findByIdOrElseThrow(reservationCreateRequestDto.scheduleId()))
                    .seatInformation(seatInformationRepository.findByIdOrElseThrow(reservationCreateRequestDto.seatInformationId()))
                    .build();

            savedReservation.set(reservationRepository.save(reservation));
        });

        return ReservationIdResponseDto.of(savedReservation.get().getId());
    }

```

### 실제 실행 순서 :

1. `@Transactional`에 의해 `createReservation()` 진입 시 **트랜잭션이 시작됨**
2. `lockService.executeWithLock()` 호출됨
3. **락이 Redis에서 먼저 걸림**
4. 람다 내부의 비즈니스 로직 실행 (`task.run()`)
5. `finally`에서 락 해제됨
6. `createReservation()` 메서드 종료되며 **트랜잭션 커밋됨**

### **🔄 실행 흐름 요약**

1️⃣ 트랜잭션 시작 (@Transactional)
2️⃣ 락 획득
3️⃣ 비즈니스 로직 실행
4️⃣ 락 해제 (⚠️ 아직 트랜잭션 커밋 전)
5️⃣ 트랜잭션 커밋

락 해제가 트랜잭션 커밋보다 먼저 일어날 수 있다는 점에서 약간의 위험 요소가 있다.

### ⚠️ 문제점

- `finally`에서 락을 해제한 뒤, 아직 트랜잭션이 커밋되지 않았다면:
    - 다른 스레드가 락을 다시 획득하고 DB에 접근할 수 있는 가능성이 생김
    - 이때 DB 커밋이 지연되면 정합성 문제( 데이터 이중 저장, 좌석 중복 예약**)** 발생 가능

---

## ✅ 이상적인 구조로 바꾸려면?

> 락 해제가 반드시 트랜잭션 커밋 이후에 일어나야 한다.
> 

### 락 해제를 트랜잭션 이벤트에 연결

```java
@Transactional
public ReservationIdResponseDto createReservation(
        Long userId,
        ReservationCreateRequestDto reservationCreateRequestDto
) {
    String lockKey = "reservation:" + reservationCreateRequestDto.scheduleId() + ":" + reservationCreateRequestDto.seatInformationId();
    String uuid = UUID.randomUUID().toString();
    AtomicReference<Reservation> savedReservation = new AtomicReference<>();

    // 2. 락 점유
    boolean locked = lockService.tryLock(lockKey, uuid, 3000);
    if (!locked) {
        throw new BusinessException(ResultCode.LOCK_FAIL, "락 획득 실패");
    }

    try {
        // 3. 비즈니스 로직 실행
        if (reservationRepository.existsBySchedule_IdAndSeatInformation_Id(
                reservationCreateRequestDto.scheduleId(),
                reservationCreateRequestDto.seatInformationId())) {
            throw new BusinessException(ResultCode.DB_FAIL, "이미 예약된 좌석입니다.");
        }

        Reservation reservation = Reservation.builder()
                .user(userRepository.findByIdOrElseThrow(userId))
                .schedule(scheduleRepository.findByIdOrElseThrow(reservationCreateRequestDto.scheduleId()))
                .seatInformation(seatInformationRepository.findByIdOrElseThrow(reservationCreateRequestDto.seatInformationId()))
                .build();

        savedReservation.set(reservationRepository.save(reservation));

        // 5. 커밋 후 락 해제 예약
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                lockService.unlock(lockKey, uuid);
            }
        });

    } catch (Exception e) {
        // 예외 발생 시 즉시 락 해제 (rollback 되더라도 unlock은 반드시 필요)
        lockService.unlock(lockKey, uuid);
        throw e;
    }

    return ReservationIdResponseDto.of(savedReservation.get().getId());
}
```

Lock Service

```java
public boolean tryLock(String key, String uuid, long millis) {
    return lockRedisRepository.lock(key, uuid, Duration.ofMillis(millis));
}

public void unlock(String key, String uuid) {
    lockRedisRepository.unlock(key, uuid);
}
```

### **🔄 실행 흐름 요약 (개선 후)**

1️⃣ 트랜잭션 시작 (@Transactional)
2️⃣ Redis 락 획득
3️⃣ 비즈니스 로직 실행 (DB 저장)
4️⃣ 트랜잭션 커밋
5️⃣ 커밋 완료 후 락 해제 (afterCommit)

| 순서 | 설명 |
| --- | --- |
| 1 | 트랜잭션이 먼저 시작되어 롤백 시점까지 보장됨 |
| 2 | Redis 락을 점유하여 다른 스레드의 접근 차단 |
| 3 | 예약 정보 검증 및 저장 |
| 4 | 트랜잭션이 정상적으로 커밋됨 |
| 5 | 커밋 이후에 락을 해제하여 다음 요청 처리 가능 |





































































































































































