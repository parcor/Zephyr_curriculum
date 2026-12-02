## Zephyr Timer API
Zephyr에서 타이머를 사용하려면 주로 `k_timer` API를 사용합니다.

`k_timer`는 특정 시간 후에 함수를 실행하거나, 일정한 주기로 반복 실행할 때 사용하는 Kernel Timer입니다.

예를 들어 다음과 같은 기능을 구현할 수 있습니다.
- 1초 후에 LED 끄기
- 100ms마다 센서 상태 확인
- 5초 동안 이벤트가 없으면 Timeout 발생
- 주기적으로 Semaphore를 발생시켜 Thread를 깨우기
Zephyr Timer는 하드웨어 타이머를 직접 제어하는 API가 아니라, Zephyr Kernel이 관리하는 소프트웨어 타이머입니다.

# 1. 기본 Timer 사용법
```

#include <zephyr/kernel.h>
#include <zephyr/sys/printk.h>

void timer_expiry(struct k_timer *timer)
{
    printk("Timer expired!\n");
}

K_TIMER_DEFINE(my_timer, timer_expiry, NULL);

int main(void)
{
    /* 첫 만료: 1초 후
     * 이후 만료: 매 1초
     */
    k_timer_start(&my_timer,
                  K_SECONDS(1),
                  K_SECONDS(1));

    while (1) {
        k_sleep(K_SECONDS(10));
    }

    return 0;
}
```

'K_TIMER_DEFINE()'를 사용하면 Timer를 선언하고 초기화하는 작업을 한 번에 할 수 있습니다. 별도의 k_timer_init() 호출이 필요하지 않습니다
# 2. Timer의 주요 API
API 설명
K_TIMER_DEFINE() Timer 정적 선언 및 초기화
k_timer_init() Timer 초기화
k_timer_start() Timer 시작 또는 재시작
k_timer_stop() Timer 정지
k_timer_status_get() 만료 횟수 확인
k_timer_status_sync() Timer 만료까지 Thread 대기
k_timer_remaining_get() 다음 만료까지 남은 시간(ms)

##  k_timer_init()
k_timer_init()은 Zephyr에서 Timer 객체를 초기화하는 API입니다.

K_TIMER_DEFINE()와 달리, 런타임에 Timer를 초기화하거나 구조체로 선언한 Timer를 초기화할 때 사용합니다.

1. API 형식
```
void k_timer_init(struct k_timer *timer,   // 초기화할 Timer 객체의 주소
                  k_timer_expiry_t expiry_fn,  // Timer 만료 시 호출되는 Callback
                  k_timer_stop_t stop_fn);   // Timer가 Stop될 때 호출되는 Callback
```
Callback 함수 형식:
```
void expiry_fn(struct k_timer *timer);
void stop_fn(struct k_timer *timer);
```
두 Callback 모두 void를 반환하고, Timer 포인터를 인자로 받습니다.
2. 사용예제
```

#include <zephyr/kernel.h>
#include <zephyr/sys/printk.h>

static struct k_timer my_timer;

static void timer_expiry(struct k_timer *timer)
{
    printk("Timer expired\n");
}

static void timer_stop(struct k_timer *timer)
{
    printk("Timer stopped\n");
}

int main(void)
{
    /* 1. Timer 초기화 */
    k_timer_init(&my_timer,
                 timer_expiry,
                 timer_stop);

    /* 2. Timer 시작 */
    k_timer_start(&my_timer,
                  K_SECONDS(1),
                  K_SECONDS(1));

    while (1) {
        k_sleep(K_SECONDS(5));
    }

    return 0;
}
```
차이점은 초기화 시점입니다.
- K_TIMER_DEFINE() : 컴파일 시 정적으로 선언하고 초기화
- k_timer_init() : 코드 실행 중 직접 초기화
따라서 일반적인 전역 Timer는 K_TIMER_DEFINE()를 사용하면 편리하고, 구조체나 동적으로 관리하는 객체 내부에 Timer를 포함할 경우 k_timer_init()이 유용합니다.
# Timer를 구조체 안에 포함하는 예
zephyr에서 객체별 Timer를 관리할 때 자주 사용하는 패턴입니다.
```
struct sensor_device {
    struct k_timer timer;
    int sensor_id;
};

static struct sensor_device sensor1;

static void sensor_timer_expiry(struct k_timer *timer)
{
    struct sensor_device *dev =
        CONTAINER_OF(timer,
                     struct sensor_device,
                     timer);

    printk("Sensor ID: %d\n", dev->sensor_id);
}

void sensor_init(void)
{
    sensor1.sensor_id = 1;

    k_timer_init(&sensor1.timer,
                 sensor_timer_expiry,
                 NULL);

    k_timer_start(&sensor1.timer,
                  K_MSEC(100),
                  K_MSEC(100));
}
```
여기서 CONTAINER_OF()는 Timer 포인터를 이용해 Timer를 포함하고 있는 상위 구조체의 주소를 가져옵니다.

이 패턴은 여러 센서, 여러 연결 객체, 여러 DSP 인스턴스마다 각각 Timer를 관리할 때 유용합니다.

주의: 이미 초기화된 Timer를 다시 k_timer_init()으로 초기화하기 전에 반드시 기존 Timer가 정지 상태인지 확인해야 합니다. Timer가 실행 중인 상태에서 재초기화하면 안 됩니다.


# Timer 시작
```
k_timer_start(&my_timer,
              K_MSEC(100),
              K_MSEC(500));
```
두 번째 인자는 최초 만료 시간이고, 세 번째 인자는 반복 주기입니다.
```
Timer 동작 예시
Duration = 100ms, Period = 500ms
Start(0ms) --> Expire(100ms) --> Expire(600ms)
이후 1100ms, 1600ms ... 에 만료됩니다.
```
# One-shot Timer
한 번만 실행하고 싶다면 period를 K_NO_WAIT으로 설정합니다.
```
k_timer_start(&my_timer,
              K_SECONDS(3),
              K_NO_WAIT);
```

3초 후 한 번 만료되고 Timer는 정지 상태가 됩니다.
# Timer 정지
```
k_timer_stop(&my_timer);
```

이미 정지된 Timer에 호출해도 안전합니다.

## 3. 가장 중요한 부분: Timer Callback은 ISR Context
Zephyr에서 k_timer의 expiry callback은 System Clock Interrupt Handler 문맥에서 실행됩니다.

따라서 callback 안에서 다음 작업을 직접 수행하면 안 됩니다.
- k_sleep() 호출
- Semaphore를 기다리는 Blocking 작업
- 오래 걸리는 DSP 알고리즘 실행
- 긴 Loop 또는 복잡한 처리
Callback은 짧게 실행하고, 실제 작업은 Thread에서 수행하는 것이 좋습니다.

# Timer + Work Queue
예를 들어 10ms마다 DSP 처리를 해야 한다면 다음과 같이 구현할 수 있습니다.
```

#include <zephyr/kernel.h>

void dsp_work_handler(struct k_work *work)
{
    /* Thread context */
    /* DSP processing */
}

K_WORK_DEFINE(dsp_work, dsp_work_handler);

void timer_expiry(struct k_timer *timer)
{
    /* ISR context */
    k_work_submit(&dsp_work);
}

K_TIMER_DEFINE(dsp_timer, timer_expiry, NULL);

void start_dsp_timer(void)
{
    k_timer_start(&dsp_timer,
                  K_MSEC(10),
                  K_MSEC(10));
}
```
동작 구조는 다음과 같습니다.
```
System Clock(10ms Timer Expiration) --> Timer Callback (ISR) k_work_submit() --> Work Queue Thread ,dsp_work_handler()
```
주의할 점은 `k_work_submit()`은 Work를 Queue에 넣는 것이지, 반드시 즉시 실행한다는 의미는 아닙니다. Work Queue Thread의 우선순위와 현재 처리 중인 작업에 따라 실행 시점이 달라집니다.

또한 10ms마다 Work를 제출하더라도 이전 Work가 끝나지 않았다면 동일한 Work item이 중복으로 Queue에 쌓이지 않을 수 있습니다.

## 5. Zephyr에서 기억할 핵심
Zephyr Timer를 사용할 때 가장 중요한 것은 다음 세 가지입니다.
1. duration은 최초 만료 시간
2. period는 반복 주기
3. Expiry callback은 ISR context## Zephyr Timer API
Zephyr에서 타이머를 사용하려면 주로 `k_timer` API를 사용합니다.

`k_timer`는 특정 시간 후에 함수를 실행하거나, 일정한 주기로 반복 실행할 때 사용하는 Kernel Timer입니다.

예를 들어 다음과 같은 기능을 구현할 수 있습니다.
- 1초 후에 LED 끄기
- 100ms마다 센서 상태 확인
- 5초 동안 이벤트가 없으면 Timeout 발생
- 주기적으로 Semaphore를 발생시켜 Thread를 깨우기
Zephyr Timer는 하드웨어 타이머를 직접 제어하는 API가 아니라, Zephyr Kernel이 관리하는 소프트웨어 타이머입니다.

# 1. 기본 Timer 사용법
```

#include <zephyr/kernel.h>
#include <zephyr/sys/printk.h>

void timer_expiry(struct k_timer *timer)
{
    printk("Timer expired!\n");
}

K_TIMER_DEFINE(my_timer, timer_expiry, NULL);

int main(void)
{
    /* 첫 만료: 1초 후
     * 이후 만료: 매 1초
     */
    k_timer_start(&my_timer,
                  K_SECONDS(1),
                  K_SECONDS(1));

    while (1) {
        k_sleep(K_SECONDS(10));
    }

    return 0;
}
```

'K_TIMER_DEFINE()'를 사용하면 Timer를 선언하고 초기화하는 작업을 한 번에 할 수 있습니다. 별도의 k_timer_init() 호출이 필요하지 않습니다
# 2. Timer의 주요 API
API 설명
K_TIMER_DEFINE() Timer 정적 선언 및 초기화
k_timer_init() Timer 초기화
k_timer_start() Timer 시작 또는 재시작
k_timer_stop() Timer 정지
k_timer_status_get() 만료 횟수 확인
k_timer_status_sync() Timer 만료까지 Thread 대기
k_timer_remaining_get() 다음 만료까지 남은 시간(ms)

##  k_timer_init()
k_timer_init()은 Zephyr에서 Timer 객체를 초기화하는 API입니다.

K_TIMER_DEFINE()와 달리, 런타임에 Timer를 초기화하거나 구조체로 선언한 Timer를 초기화할 때 사용합니다.

1. API 형식
```
void k_timer_init(struct k_timer *timer,   // 초기화할 Timer 객체의 주소
                  k_timer_expiry_t expiry_fn,  // Timer 만료 시 호출되는 Callback
                  k_timer_stop_t stop_fn);   // Timer가 Stop될 때 호출되는 Callback
```
Callback 함수 형식:
```
void expiry_fn(struct k_timer *timer);
void stop_fn(struct k_timer *timer);
```
두 Callback 모두 void를 반환하고, Timer 포인터를 인자로 받습니다.
2. 사용예제
```

#include <zephyr/kernel.h>
#include <zephyr/sys/printk.h>

static struct k_timer my_timer;

static void timer_expiry(struct k_timer *timer)
{
    printk("Timer expired\n");
}

static void timer_stop(struct k_timer *timer)
{
    printk("Timer stopped\n");
}

int main(void)
{
    /* 1. Timer 초기화 */
    k_timer_init(&my_timer,
                 timer_expiry,
                 timer_stop);

    /* 2. Timer 시작 */
    k_timer_start(&my_timer,
                  K_SECONDS(1),
                  K_SECONDS(1));

    while (1) {
        k_sleep(K_SECONDS(5));
    }

    return 0;
}
```
차이점은 초기화 시점입니다.
- K_TIMER_DEFINE() : 컴파일 시 정적으로 선언하고 초기화
- k_timer_init() : 코드 실행 중 직접 초기화
따라서 일반적인 전역 Timer는 K_TIMER_DEFINE()를 사용하면 편리하고, 구조체나 동적으로 관리하는 객체 내부에 Timer를 포함할 경우 k_timer_init()이 유용합니다.
# Timer를 구조체 안에 포함하는 예
zephyr에서 객체별 Timer를 관리할 때 자주 사용하는 패턴입니다.
```
struct sensor_device {
    struct k_timer timer;
    int sensor_id;
};

static struct sensor_device sensor1;

static void sensor_timer_expiry(struct k_timer *timer)
{
    struct sensor_device *dev =
        CONTAINER_OF(timer,
                     struct sensor_device,
                     timer);

    printk("Sensor ID: %d\n", dev->sensor_id);
}

void sensor_init(void)
{
    sensor1.sensor_id = 1;

    k_timer_init(&sensor1.timer,
                 sensor_timer_expiry,
                 NULL);

    k_timer_start(&sensor1.timer,
                  K_MSEC(100),
                  K_MSEC(100));
}
```
여기서 CONTAINER_OF()는 Timer 포인터를 이용해 Timer를 포함하고 있는 상위 구조체의 주소를 가져옵니다.

이 패턴은 여러 센서, 여러 연결 객체, 여러 DSP 인스턴스마다 각각 Timer를 관리할 때 유용합니다.

주의: 이미 초기화된 Timer를 다시 k_timer_init()으로 초기화하기 전에 반드시 기존 Timer가 정지 상태인지 확인해야 합니다. Timer가 실행 중인 상태에서 재초기화하면 안 됩니다.


# Timer 시작
```
k_timer_start(&my_timer,
              K_MSEC(100),
              K_MSEC(500));
```
두 번째 인자는 최초 만료 시간이고, 세 번째 인자는 반복 주기입니다.
```
Timer 동작 예시
Duration = 100ms, Period = 500ms
Start(0ms) --> Expire(100ms) --> Expire(600ms)
이후 1100ms, 1600ms ... 에 만료됩니다.
```
# One-shot Timer
한 번만 실행하고 싶다면 period를 K_NO_WAIT으로 설정합니다.
```
k_timer_start(&my_timer,
              K_SECONDS(3),
              K_NO_WAIT);
```

3초 후 한 번 만료되고 Timer는 정지 상태가 됩니다.
# Timer 정지
```
k_timer_stop(&my_timer);
```

이미 정지된 Timer에 호출해도 안전합니다.

## 3. 가장 중요한 부분: Timer Callback은 ISR Context
Zephyr에서 k_timer의 expiry callback은 System Clock Interrupt Handler 문맥에서 실행됩니다.

따라서 callback 안에서 다음 작업을 직접 수행하면 안 됩니다.
- k_sleep() 호출
- Semaphore를 기다리는 Blocking 작업
- 오래 걸리는 DSP 알고리즘 실행
- 긴 Loop 또는 복잡한 처리
Callback은 짧게 실행하고, 실제 작업은 Thread에서 수행하는 것이 좋습니다.

# Timer + Work Queue
예를 들어 10ms마다 DSP 처리를 해야 한다면 다음과 같이 구현할 수 있습니다.
```

#include <zephyr/kernel.h>

void dsp_work_handler(struct k_work *work)
{
    /* Thread context */
    /* DSP processing */
}

K_WORK_DEFINE(dsp_work, dsp_work_handler);

void timer_expiry(struct k_timer *timer)
{
    /* ISR context */
    k_work_submit(&dsp_work);
}

K_TIMER_DEFINE(dsp_timer, timer_expiry, NULL);

void start_dsp_timer(void)
{
    k_timer_start(&dsp_timer,
                  K_MSEC(10),
                  K_MSEC(10));
}
```
동작 구조는 다음과 같습니다.
```
System Clock(10ms Timer Expiration) --> Timer Callback (ISR) k_work_submit() --> Work Queue Thread ,dsp_work_handler()
```
주의할 점은 `k_work_submit()`은 Work를 Queue에 넣는 것이지, 반드시 즉시 실행한다는 의미는 아닙니다. Work Queue Thread의 우선순위와 현재 처리 중인 작업에 따라 실행 시점이 달라집니다.

또한 10ms마다 Work를 제출하더라도 이전 Work가 끝나지 않았다면 동일한 Work item이 중복으로 Queue에 쌓이지 않을 수 있습니다.

## 5. Zephyr에서 기억할 핵심
Zephyr Timer를 사용할 때 가장 중요한 것은 다음 세 가지입니다.
1. duration은 최초 만료 시간
2. period는 반복 주기
3. Expiry callback은 ISR context## Zephyr Timer API
Zephyr에서 타이머를 사용하려면 주로 `k_timer` API를 사용합니다.

`k_timer`는 특정 시간 후에 함수를 실행하거나, 일정한 주기로 반복 실행할 때 사용하는 Kernel Timer입니다.

예를 들어 다음과 같은 기능을 구현할 수 있습니다.
- 1초 후에 LED 끄기
- 100ms마다 센서 상태 확인
- 5초 동안 이벤트가 없으면 Timeout 발생
- 주기적으로 Semaphore를 발생시켜 Thread를 깨우기
Zephyr Timer는 하드웨어 타이머를 직접 제어하는 API가 아니라, Zephyr Kernel이 관리하는 소프트웨어 타이머입니다.

# 1. 기본 Timer 사용법
```

#include <zephyr/kernel.h>
#include <zephyr/sys/printk.h>

void timer_expiry(struct k_timer *timer)
{
    printk("Timer expired!\n");
}

K_TIMER_DEFINE(my_timer, timer_expiry, NULL);

int main(void)
{
    /* 첫 만료: 1초 후
     * 이후 만료: 매 1초
     */
    k_timer_start(&my_timer,
                  K_SECONDS(1),
                  K_SECONDS(1));

    while (1) {
        k_sleep(K_SECONDS(10));
    }

    return 0;
}
```

'K_TIMER_DEFINE()'를 사용하면 Timer를 선언하고 초기화하는 작업을 한 번에 할 수 있습니다. 별도의 k_timer_init() 호출이 필요하지 않습니다
# 2. Timer의 주요 API
API 설명
K_TIMER_DEFINE() Timer 정적 선언 및 초기화
k_timer_init() Timer 초기화
k_timer_start() Timer 시작 또는 재시작
k_timer_stop() Timer 정지
k_timer_status_get() 만료 횟수 확인
k_timer_status_sync() Timer 만료까지 Thread 대기
k_timer_remaining_get() 다음 만료까지 남은 시간(ms)

##  k_timer_init()
k_timer_init()은 Zephyr에서 Timer 객체를 초기화하는 API입니다.

K_TIMER_DEFINE()와 달리, 런타임에 Timer를 초기화하거나 구조체로 선언한 Timer를 초기화할 때 사용합니다.

1. API 형식
```
void k_timer_init(struct k_timer *timer,   // 초기화할 Timer 객체의 주소
                  k_timer_expiry_t expiry_fn,  // Timer 만료 시 호출되는 Callback
                  k_timer_stop_t stop_fn);   // Timer가 Stop될 때 호출되는 Callback
```
Callback 함수 형식:
```
void expiry_fn(struct k_timer *timer);
void stop_fn(struct k_timer *timer);
```
두 Callback 모두 void를 반환하고, Timer 포인터를 인자로 받습니다.
2. 사용예제
```

#include <zephyr/kernel.h>
#include <zephyr/sys/printk.h>

static struct k_timer my_timer;

static void timer_expiry(struct k_timer *timer)
{
    printk("Timer expired\n");
}

static void timer_stop(struct k_timer *timer)
{
    printk("Timer stopped\n");
}

int main(void)
{
    /* 1. Timer 초기화 */
    k_timer_init(&my_timer,
                 timer_expiry,
                 timer_stop);

    /* 2. Timer 시작 */
    k_timer_start(&my_timer,
                  K_SECONDS(1),
                  K_SECONDS(1));

    while (1) {
        k_sleep(K_SECONDS(5));
    }

    return 0;
}
```
차이점은 초기화 시점입니다.
- K_TIMER_DEFINE() : 컴파일 시 정적으로 선언하고 초기화
- k_timer_init() : 코드 실행 중 직접 초기화
따라서 일반적인 전역 Timer는 K_TIMER_DEFINE()를 사용하면 편리하고, 구조체나 동적으로 관리하는 객체 내부에 Timer를 포함할 경우 k_timer_init()이 유용합니다.
# Timer를 구조체 안에 포함하는 예
zephyr에서 객체별 Timer를 관리할 때 자주 사용하는 패턴입니다.
```
struct sensor_device {
    struct k_timer timer;
    int sensor_id;
};

static struct sensor_device sensor1;

static void sensor_timer_expiry(struct k_timer *timer)
{
    struct sensor_device *dev =
        CONTAINER_OF(timer,
                     struct sensor_device,
                     timer);

    printk("Sensor ID: %d\n", dev->sensor_id);
}

void sensor_init(void)
{
    sensor1.sensor_id = 1;

    k_timer_init(&sensor1.timer,
                 sensor_timer_expiry,
                 NULL);

    k_timer_start(&sensor1.timer,
                  K_MSEC(100),
                  K_MSEC(100));
}
```
여기서 CONTAINER_OF()는 Timer 포인터를 이용해 Timer를 포함하고 있는 상위 구조체의 주소를 가져옵니다.

이 패턴은 여러 센서, 여러 연결 객체, 여러 DSP 인스턴스마다 각각 Timer를 관리할 때 유용합니다.

주의: 이미 초기화된 Timer를 다시 k_timer_init()으로 초기화하기 전에 반드시 기존 Timer가 정지 상태인지 확인해야 합니다. Timer가 실행 중인 상태에서 재초기화하면 안 됩니다.


# Timer 시작
```
k_timer_start(&my_timer,
              K_MSEC(100),
              K_MSEC(500));
```
두 번째 인자는 최초 만료 시간이고, 세 번째 인자는 반복 주기입니다.
```
Timer 동작 예시
Duration = 100ms, Period = 500ms
Start(0ms) --> Expire(100ms) --> Expire(600ms)
이후 1100ms, 1600ms ... 에 만료됩니다.
```
# One-shot Timer
한 번만 실행하고 싶다면 period를 K_NO_WAIT으로 설정합니다.
```
k_timer_start(&my_timer,
              K_SECONDS(3),
              K_NO_WAIT);
```

3초 후 한 번 만료되고 Timer는 정지 상태가 됩니다.
# Timer 정지
```
k_timer_stop(&my_timer);
```

이미 정지된 Timer에 호출해도 안전합니다.

## 3. 가장 중요한 부분: Timer Callback은 ISR Context
Zephyr에서 k_timer의 expiry callback은 System Clock Interrupt Handler 문맥에서 실행됩니다.

따라서 callback 안에서 다음 작업을 직접 수행하면 안 됩니다.
- k_sleep() 호출
- Semaphore를 기다리는 Blocking 작업
- 오래 걸리는 DSP 알고리즘 실행
- 긴 Loop 또는 복잡한 처리
Callback은 짧게 실행하고, 실제 작업은 Thread에서 수행하는 것이 좋습니다.

# Timer + Work Queue
예를 들어 10ms마다 DSP 처리를 해야 한다면 다음과 같이 구현할 수 있습니다.
```

#include <zephyr/kernel.h>

void dsp_work_handler(struct k_work *work)
{
    /* Thread context */
    /* DSP processing */
}

K_WORK_DEFINE(dsp_work, dsp_work_handler);

void timer_expiry(struct k_timer *timer)
{
    /* ISR context */
    k_work_submit(&dsp_work);
}

K_TIMER_DEFINE(dsp_timer, timer_expiry, NULL);

void start_dsp_timer(void)
{
    k_timer_start(&dsp_timer,
                  K_MSEC(10),
                  K_MSEC(10));
}
```
동작 구조는 다음과 같습니다.
```
System Clock(10ms Timer Expiration) --> Timer Callback (ISR) k_work_submit() --> Work Queue Thread ,dsp_work_handler()
```
주의할 점은 `k_work_submit()`은 Work를 Queue에 넣는 것이지, 반드시 즉시 실행한다는 의미는 아닙니다. Work Queue Thread의 우선순위와 현재 처리 중인 작업에 따라 실행 시점이 달라집니다.

또한 10ms마다 Work를 제출하더라도 이전 Work가 끝나지 않았다면 동일한 Work item이 중복으로 Queue에 쌓이지 않을 수 있습니다.

## 5. Zephyr에서 기억할 핵심
Zephyr Timer를 사용할 때 가장 중요한 것은 다음 세 가지입니다.
1. duration은 최초 만료 시간
2. period는 반복 주기
3. Expiry callback은 ISR context