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