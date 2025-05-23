# 🎯 AOP 적용이 안 되는 이유? args(...) 때문이었다
커스텀 애너테이션 @RedisLock을 만들고, 이를 AOP로 처리하려고 했다.
그런데 이상하게도 해당 애너테이션이 붙은 메서드임에도 AOP가 전혀 작동하지 않는 현상을 겪었다.

이 글에서는 그 문제의 원인과 해결 과정을 공유하려 합니다.


## 문제 상황
커스텀 애너테이션을 만들고
~~~java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RedisLock {
    String keyPrefix();
    long waitTime() default 30;
    long leaseTime() default 30;
}
~~~

만들었던 애너테이션을 서비스에 있는 예매 생성하여 사용했습니다.
~~~java
@Transactional
@RedisLock(keyPrefix = "lock:reservation")
public ReservationIdResponseDto createReservation(Long userId, ReservationCreateRequestDto reservationCreateRequestDto) {
    ...
}
~~~

그럼 아래에 aspect코드를 사용하게 만들었습니다.
~~~java
@Component
@Aspect
@RequiredArgsConstructor
public class RedisLockAspect {
	private final RedissonClient redissonClient;

	@Around("@annotation(redisLock) && args(requestDto)")
	public Object around(ProceedingJoinPoint joinPoint, RedisLock redisLock, ReservationCreateRequestDto requestDto) throws Throwable {
		String key = buildKey(redisLock.keyPrefix(), requestDto);
		System.out.println(key);

		RLock lock = redissonClient.getLock(key);

		boolean isLocked = false;
		try {
			isLocked = lock.tryLock(redisLock.waitTime(), redisLock.leaseTime(), TimeUnit.SECONDS);
			System.out.println(isLocked);
			// if (!isLocked) {
			// 	throw new BusinessException(ResultCode.FAIL, "실패");
			// }
			if (isLocked) {
				return joinPoint.proceed();
			}
			throw new BusinessException(ResultCode.FAIL, "실패");

		} finally {
			if (isLocked && lock.isHeldByCurrentThread()) {
				lock.unlock();
			}
		}
	}

	private String buildKey(String prefix, ReservationCreateRequestDto requestDto) {
		return prefix + ":schedule:" + requestDto.scheduleId() + ":seat:" + requestDto.seatInformationId();
	}
}
~~~

제가 느끼기에 전혀 문제 없어보였던 이 코드였지만 테스트 코드를 사용하여 디버깅을 해보면 RedisLockAspect 클래스로 사용되지 않고 있다는 것을 알았습니다.

***
## 🧨 문제의 원인: args(...) 매칭 실패
문제는 바로 args(requestDto)였습니다.

args(...)는 AOP 포인트컷에서 메서드 인자까지 매칭하려고 사용할 수 있는 표현식입니다.
하지만 다음과 같은 전제가 있어야 제대로 작동해야합니다:

- 메서드의 파라미터 이름이 컴파일된 클래스 파일에 포함되어 있어야 함
- 포인트컷의 인자 순서, 개수, 타입까지 정확히 매칭돼야 함

특히 이름이 requestDto로 지정되어 있더라도 런타임에서 인자 이름이 유지되지 않는 경우가 많다는 것을 알게 되었습니다.
실제로도 모든 조건들을 충족시켰다는 생각을 하고 테스트해봤습니다.
결과는 이 클래스를 존재를 찾지 못하였습니다.

결과적으로 args(...) 때문에 해당 메서드는 포인트컷에 매칭되지 않아 AOP가 적용되지 않았던 것입니다.

***
## 해결방법
### 파라미터를 보내지 AOP로 보내지 않는다.
args(...)로 하면 코드를 줄일 수 있고 key를 만드는 것에 용이하다는 생각을 했기 때문에 찾아본 것입니다.
하지만 어떻게 보면 명시적으로 적어야 더 직관적이고 다른 개발자가 보기에도 이해하기 빠르다는 생각을 했습니다.

~~~java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RedisLock {
	String key();                    // 락 키 (SpEL 지원)
	long waitTime() default 30;      // 락 대기 시간 (초)
	long leaseTime() default 30;     // 락 점유 시간 (초)
}
~~~
~~~java
@Transactional
    @RedisLock(key = "lock:reservation:")
    public ReservationIdResponseDto createReservation(
            Long userId,
            ReservationCreateRequestDto reservationCreateRequestDto
    ) {...}
~~~

### 파라미터를 보내고 싶다면...
#### 만든 RedisLock 어노테이션을 이용하기 1
~~~java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RedisLock {
	String key();                    // 락 키 (SpEL 지원)
	long waitTime() default 30;      // 락 대기 시간 (초)
	long leaseTime() default 30;     // 락 점유 시간 (초)
}
~~~
~~~java
@Transactional
    @RedisLock(key = "'lock:reservation:' + #reservationCreateRequestDto.scheduleId() + ':' + #reservationCreateRequestDto.seatInformationId()")
    public ReservationIdResponseDto createReservation(
            Long userId,
            ReservationCreateRequestDto reservationCreateRequestDto
    ) {...}
~~~
#### 만든 RedisLock 어노테이션을 이용하기 2
~~~java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RedisLock {
	String key();                    // 락 키 (SpEL 지원)
	String userId();
    String seatId();
	long waitTime() default 30;      // 락 대기 시간 (초)
	long leaseTime() default 30;     // 락 점유 시간 (초)
}
~~~
~~~java
@Transactional
    @RedisLock(key = "lock:reservation", userId = "#userId", seatId = "#seatId")
    public ReservationIdResponseDto createReservation(
            Long userId,
            ReservationCreateRequestDto reservationCreateRequestDto
    ) {...}
~~~

#### joinPoint 이용하기
ProceedingJoinPoint는 JointPoint를 extends하고 있습니다.
그리고 JoinPoint안에 getArgs() 메서드를 사용할 수 있는데 이것을 호출하면 aop를 불러오던 메서드의 파라미터의 정보를 가져오는 것을 확인 할 수 있었습니다.
~~~java
@Around("@annotation(redisLock)")
public Object around(ProceedingJoinPoint joinPoint, RedisLock redisLock) throws Throwable {
	
    System.out.println(joinPoint.getArgs());
}
~~~

~~~java
@Transactional
@RedisLock(key = "lock:reservation")
public ReservationIdResponseDto createReservation(
	Long userId,
	ReservationCreateRequestDto reservationCreateRequestDto
) {...}
~~~

~~~java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RedisLock {
	String key();                    // 락 키 (SpEL 지원)
	long waitTime() default 30;      // 락 대기 시간 (초)
	long leaseTime() default 30;     // 락 점유 시간 (초)
}
~~~


***
## 마무리
처음에는 단순한 기능이라고 생각했지만, 실제로 AOP와 Redis를 함께 사용하는 과정에서 작은 설정 하나가 전체 흐름을 막을 수 있다는 걸 몸소 느꼈습니다. 이번 경험을 통해 단순히 "코드를 참고해서 구현한다"가 아니라, 왜 이렇게 동작하는지, AOP의 작동 원리는 무엇인지, 애너테이션과 Aspect의 연결이 어떻게 되는지에 대한 깊은 이해가 필요하다는 걸 깨달았습니다.

이제는 args가 왜 작동하지 않았는지 설명할 수 있고, 해결책 또한 제시할 수 있게 되었습니다.
앞으로도 이런 작은 문제들을 단순히 "안 된다"에서 멈추는 것이 아니라, 직접 원인을 추적하고 해결해 나가는 습관을 더 키워나가고 싶습니다.


