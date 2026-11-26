## k_sleep()
'k_sleep()' 은 현재 실행 중인 Zephyr 스레드를 일정 시간 동안 대기 상태로 만드는 함수입니다.

```
k_sleep(K_MSEC(1000));
```
위 코드는 현재 스레드를 1초 동안 멈춥니다.

##기본 사용법
```
#include <zephyr/kernel.h>

void my_thread(void *p1, void *p2, void *p3)
{
    while (1) {
        printk("Hello\n");

        k_sleep(K_SECONDS(1));
    }
}
```
## 시간 표현 방법
```
k_sleep(K_MSEC(500));  // 500밀리초
k_sleep(K_SECONDS(2)); // 2초
k_sleep(K_MINUTES(1)); // 1분
```
마이크로초 단위는 다음처럼 사용할 수 있습니다.
```
k_sleep(K_USEC(100));
```
다만 실제 대기 시간은 시스템 tick 설정과 하드웨어에 따라 정확하지 않을 수 있습니다.

## k_msleep()과 비교
다음 두 코드는 거의 같은 의미입니다.
```
k_sleep(K_MSEC(1000));
```
```
k_msleep(1000);
```
즉, 밀리초 단위로 간단히 쓰려면 k_msleep()을 사용할 수 있습니다.

## k_sleep()의 특징
k_sleep()은 CPU를 계속 점유하는 지연이 아닙니다.
```
k_sleep(K_SECONDS(1));
```
이 실행되면 현재 스레드는 잠시 대기하고, 그동안 다른 스레드가 CPU를 사용할 수 있습니다.

따라서 다음과 같은 반복문보다 좋습니다.
```
while (1) {
    do_work();
    k_sleep(K_MSEC(100));
}
```
다음처럼 빈 반복문으로 기다리는 방식은 피해야 합니다.
```
while (count < 1000000) {
    count++;
}
```
이 방식은 CPU를 계속 점유하는 바쁜 대기 방식입니다.

## K_NO_WAIT

전혀 기다리지 않으려면 다음과 같이 사용할 수 있습니다.
```
k_sleep(K_NO_WAIT);
```
하지만 일반적으로 단순히 아무 작업도 하지 않는 것과 비슷하므로 자주 사용할 필요는 없습니다.
## 주의할 점
k_sleep()은 현재 스레드만 잠재웁니다. 다른 스레드나 시스템 전체를 멈추는 함수가 아닙니다.
```
void thread_a(void *p1, void *p2, void *p3)
{
    k_sleep(K_SECONDS(1));
}
```
이 경우 thread_a만 1초 동안 대기하고, 다른 스레드는 계속 실행될 수 있습니다.

정리하면:
```
k_sleep(K_MSEC(1000));
```
은 현재 스레드를 1초 동안 재우는 코드이며, Zephyr에서 주기적인 작업을 만들 때 매우 자주 사용합니다.

## k_busy_wait()
k_busy_wait()은 지정한 시간만큼 CPU를 계속 사용하면서 기다리는 함수입니다.
```
#include <zephyr/kernel.h>

k_busy_wait(1000);   // 1000마이크로초 = 1밀리초
```
단위
`k_busy_wait()` 의 단위는 **마이크로초(μs)**입니다.
```
k_busy_wait(10);     // 10 μs
k_busy_wait(1000);   // 1 ms
k_busy_wait(1000000); // 1초
```

## k_sleep()과 차이
| 함수 | CPU 사용 | 단위 | 용도 |
|---|---:|---:|---|
| `k_sleep()` | CPU를 다른 스레드에 양보 | `k_timeout_t` | 긴 시간 대기 |
| `k_busy_wait()` | CPU를 계속 점유 | 마이크로초 | 아주 짧고 정밀한 지연 |


예를 들어:
```
k_sleep(K_MSEC(1));
```
은 현재 스레드가 잠들고 다른 스레드가 실행될 수 있습니다.

반면,
```
k_busy_wait(1000);
```
은 현재 코드가 CPU를 계속 점유하며 약 1ms 동안 기다립니다. Zephyr 공식 문서에서도 k_busy_wait()를 “non-sleeping delay”, 즉 잠들지 않는 지연으로 설명합니다. 
## 사용 예
센서나 GPIO 장치의 하드웨어 타이밍을 맞출 때 사용할 수 있습니다.
```
gpio_pin_set_dt(&led, 1);

k_busy_wait(10);  // 10 μs 동안 유지

gpio_pin_set_dt(&led, 0);
```
## 주의할 점
다음과 같이 긴 시간 동안 사용하는 것은 피하는 것이 좋습니다.
```
k_busy_wait(1000000); // 1초 동안 CPU 점유
```
이럴 때는 다음처럼 사용해야 합니다.
```
k_sleep(K_SECONDS(1));
```

정리하면:
```
k_busy_wait(10);       // 아주 짧은 하드웨어 지연
k_sleep(K_MSEC(10));   // 스레드를 재우는 일반적인 지연
```
'k_busy_wait()' 는 짧은 시간에 사용하고, 일반적인 스레드 지연에는 k_sleep()을 사용하는 것이 좋습니다.


네. 일반적인 스레드에서는 k_busy_wait()를 사용하지 마세요.

대신 이렇게 사용하세요.
```
k_sleep(K_MSEC(1000));
```
또는:
```
k_msleep(1000);
```
'k_busy_wait()' 는 짧은 하드웨어 타이밍이 꼭 필요할 때만 사용하면 됩니다.