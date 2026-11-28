Zephyr의 semaphore(세마포어)는 스레드 사이에서 신호를 전달하거나 공유 자원의 사용 횟수를 관리하는 객체입니다.

쉽게 말하면:
- `k_sem_take()` : 세마포어를 가져감
- `k_sem_give()` : 세마포어를 돌려주거나 신호를 보냄

# 1. 세마포어 선언
```
#include <zephyr/kernel.h>

K_SEM_DEFINE(my_sem, 0, 1);
```
형식은 다음과 같습니다.
```
K_SEM_DEFINE(이름, 초기_개수, 최대_개수);
```
위 코드의 의미는:
- 초기 개수: 0
- 최대 개수: 1(현개 semaphore token의 갯수 1이면 binary semaphore를 나타냄)
따라서 처음에는 세마포어가 없는 상태입니다.
# 2. 세마포어 받기
```
k_sem_take(&my_sem, K_FOREVER);
```
세마포어 개수가 0이면 현재 스레드는 대기합니다.

세마포어가 들어오면 다음 코드가 실행됩니다.
```
printk("Semaphore received\n");
```
# 3. 세마포어 주기
```
k_sem_give(&my_sem);
```
세마포어 개수를 1 증가시킵니다.

대기 중인 스레드가 있으면 그 스레드를 깨웁니다.
## 전체 예제
```
#include <zephyr/kernel.h>

K_SEM_DEFINE(my_sem, 0, 1);

void worker_thread(void *p1, void *p2, void *p3)
{
    while (1) {
        printk("Waiting for semaphore...\n");

        k_sem_take(&my_sem, K_FOREVER);

        printk("Semaphore received!\n");
    }
}

K_THREAD_DEFINE(worker_tid,
                1024,
                worker_thread,
                NULL,
                NULL,
                NULL,
                5,
                0,
                0);

int main(void)
{
    k_sleep(K_SECONDS(2));

    printk("Giving semaphore\n");
    k_sem_give(&my_sem);

    return 0;
}
```
실행 흐름은 다음과 같습니다.
1. `worker_thread` 가 `k_sem_take()`에서 대기
2. `main()` 이 2초 대기
3. `main()` 이 `k_sem_give()` 실행
4. `worker_thread` 가 깨어남
5. `"Semaphore received!"` 출력

## 대기 시간 지정
# 무한히 기다리기
```
k_sem_take(&my_sem, K_FOREVER);
```
# 기다리지 않고 즉시 확인하기
```
int ret = k_sem_take(&my_sem, K_NO_WAIT);

if (ret == 0) {
    printk("Semaphore acquired\n");
} else {
    printk("Semaphore not available\n");
}
```
# 1초 동안만 기다리기
```
int ret = k_sem_take(&my_sem, K_SECONDS(1));
```
1초 안에 세마포어를 받지 못하면 실패합니다.
## 초기 개수가 1인 경우
```
K_SEM_DEFINE(my_sem, 1, 1);
```
처음부터 세마포어가 하나 있으므로 첫 번째 k_sem_take()은 바로 성공합니다.

이런 형태는 바이너리 세마포어처럼 사용할 수 있습니다.
## 세마포어와 뮤텍스 차이
| 구분 | 세마포어 | 뮤텍스 |
|---|---|---|
| 목적 | 신호 전달, 자원 개수 관리 | 하나의 공유 자원 보호 |
| 소유권 | 없음 | 획득한 스레드가 소유 |
| 주요 함수 | `k_sem_take()`, `k_sem_give()` | `k_mutex_lock()`, `k_mutex_unlock()` |
| ISR에서 사용 | ISR에서 `give` 용도로 자주 사용 | 일반적으로 ISR에서 사용하지 않음 |

예를 들어 버튼 인터럽트가 발생했을 때 스레드에 알리려면 다음과 같이 사용할 수 있습니다.
```
void button_isr(const struct device *dev,
                struct gpio_callback *cb,
                uint32_t pins)
{
    k_sem_give(&my_sem);
}
```
그리고 스레드는 다음처럼 기다립니다.
```
void worker_thread(void *p1, void *p2, void *p3)
{
    while (1) {
        k_sem_take(&my_sem, K_FOREVER);

        // 버튼 이벤트 처리
    }
}
```
핵심은 다음입니다.
```
k_sem_take(&my_sem, K_FOREVER); // 신호를 받을 때까지 대기
k_sem_give(&my_sem);            // 신호를 보냄
```