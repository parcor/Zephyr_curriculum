# 01. Thread 생성 기초 — K_THREAD_DEFINE / k_thread_create

## 이 실습에서 배우는 것

Zephyr에서 실행 단위는 **Thread**입니다. Zephyr는 **컴파일 시점에 정적으로 스레드를 정의하는 `K_THREAD_DEFINE`**을 매우 관용적으로 씁니다. 이건 Zephyr의 설계 철학(정적 구성을 선호)을 잘 보여주는 지점입니다 — 실행 전에 필요한 자원(스레드, 스택 등)을 최대한 예측 가능하게 만들어두는 방식입니다.

## 핵심 개념

| 방식 | 설명 |
|---|---|
| `K_THREAD_DEFINE(id, 스택크기, 함수, p1, p2, p3, 우선순위, 옵션, 시작지연)` | 컴파일 시점에 스레드 정의 — `main()` 시작 전부터 스케줄링 대상 |
| `k_thread_create(&data, stack, 스택크기, 함수, p1, p2, p3, 우선순위, 옵션, 시작지연)` | 런타임에 동적으로 스레드 생성 |
| 스택 크기 단위 | **바이트** 단위입니다 |

## k_thread_create
```
k_thread_create()는 Zephyr에서 새로운 스레드를 생성하고 실행하는 함수입니다.

k_tid_t k_thread_create(
    struct k_thread   *new_thread,
    k_thread_stack_t  *stack,
    size_t            stack_size,
    k_thread_entry_t  entry,
    void              *p1,
    void              *p2,
    void              *p3,
    int               prio,
    uint32_t          options,
    k_timeout_t       delay
);
```

각 인자의 의미는 다음과 같습니다.
| 인자 | 의미 |
|---|---|
| `new_thread` | 스레드 정보를 저장할 `struct k_thread` 주소 |
| `stack` | 스레드가 사용할 스택 주소 |
| `stack_size` | 스택 크기 |
| `entry` | 스레드가 실행할 함수 |
| `p1` | 스레드 함수의 첫 번째 인자 |
| `p2` | 두 번째 인자 |
| `p3` | 세 번째 인자 |
| `prio` | 스레드 우선순위 |
| `options` | 스레드 옵션 |
| `delay` | 스레드 시작 지연 시간 |

## K_THREAD_DEFINE
K_THREAD_DEFINE는 스레드를 정적으로 생성하는 매크로입니다.
k_thread_create()보다 코드가 간단합니다.

```
K_THREAD_DEFINE(
    name,
    stack_size,
    entry,
    p1,
    p2,
    p3,
    priority,
    options,
    delay    // ms unit
);

k_thread_create()의 지연 인자와 달리 K_THREAD_DEFINE()에서는 보통 숫자 형태의 밀리초를 사용합니다.

```
이 매크로 하나가 내부적으로 다음 작업을 대신합니다.
- 스레드 스택 생성
- struct k_thread 생성
- k_thread_create() 호출
- 스레드 실행 시작
따라서 다음을 직접 작성하지 않아도 됩니다.

```
K_THREAD_STACK_DEFINE(my_stack, STACK_SIZE);
struct k_thread my_thread_data;
```

## k_thread_create()와 비교
| 구분 | `K_THREAD_DEFINE` | `k_thread_create()` |
|---|---|---|
| 생성 방식 | 정적 생성 | 함수로 생성 |
| 스택 선언 | 자동 처리 | 직접 선언 |
| `struct k_thread` | 자동 처리 | 직접 선언 |
| 코드 길이 | 짧음 | 김 |
| 실행 중 동적 생성 | 부적합 | 적합 |
| 일반적인 사용 | 프로그램 시작 시 고정 스레드 | 필요할 때 스레드 생성 |

즉, 프로그램 시작부터 계속 사용할 스레드는 보통 다음처럼 작성합니다.
```
K_THREAD_DEFINE(my_thread, 1024, my_thread_entry,
                NULL, NULL, NULL, 5, 0, 0);
```
## 코드

```c
#include <zephyr/kernel.h>

#define STACK_SIZE 1024

void thread_a_entry(void *p1, void *p2, void *p3) {
    while (1) {
        printk("ThreadA running\n");
        k_sleep(K_MSEC(1000));
    }
}

void thread_b_entry(void *p1, void *p2, void *p3) {
    while (1) {
        printk("ThreadB running\n");
        k_sleep(K_MSEC(700));
    }
}

// Static, compile-time thread definitions
K_THREAD_DEFINE(thread_a_id, STACK_SIZE, thread_a_entry, NULL, NULL, NULL, 5, 0, 0);
K_THREAD_DEFINE(thread_b_id, STACK_SIZE, thread_b_entry, NULL, NULL, NULL, 5, 0, 0);

int main(void) {
    printk("main: started, threads are already running\n");
    return 0;
}
```

## 실행 & 확인

- `west build -b esp32s3_devkitc/esp32s3/procpu` → `west flash` → `west espressif monitor`
- `ThreadA`(1초 간격)와 `ThreadB`(0.7초 간격)가 각자 독립적으로 출력되는지 확인
- **관찰 포인트**: `main: started...` 로그가 `ThreadA`/`ThreadB`의 첫 출력보다 늦게 나올 수도 있습니다 — `K_THREAD_DEFINE`으로 만든 스레드는 `main()`이 실행되기 전부터 이미 스케줄링 대상이기 때문입니다

## 관찰 포인트

- 마지막 인자(시작 지연, delay)를 `0` 대신 `2000`으로 바꿔보세요 — 해당 스레드가 2초 뒤에야 스케줄링 대상이 되는지 확인할 수 있습니다
- `K_THREAD_DEFINE`은 스레드 개수가 코드 작성 시점에 고정되어 있을 때(가장 흔한 경우) 적합합니다. 실행 중 개수가 변하는 상황(작업 큐 워커 등)이라면 03번 실습에서 다루는 `k_thread_create`가 필요합니다

## 다음

02번 파일(`02_THREAD_PRIORITY_LAB.md`)에서 Zephyr의 우선순위 체계와 협조적/선점형 스레드 구분을 다룹니다.
