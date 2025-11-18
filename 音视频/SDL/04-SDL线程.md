# SDL多线程

- SDL线程创建：**SDL_CreateThread**
- SDL线程等待：**SDL_WaitThead**
- SDL互斥锁：**SDL_CreateMutex/SDL_DestroyMutex**
- SDL锁定互斥：**SDL_LockMutex/SDL_UnlockMutex**
- SDL条件变量(信号量)：**SDL_CreateCond/SDL_DestoryCond**
- SDL条件变量(信号量)等待/通知：**SDL_CondWait/SDL_CondSingal**


# 实现流程

主要是为了测试并练习`SDL`多线程相关的`API`

## 准备一个线程函数

**线程函数的流程如下**
- 进入线程函数后，使用`SDL_LockMutex`上锁
- 休眠`10s`后调用`SDL_CondWait`，立刻释放锁，并且线程陷入休眠，直到收到信号
- 收到信号后，如果锁没有被占用则立即索取锁，反之，则继续休眠
- 唤醒后执行相关程序后将锁释放

```c
int thread_work()
{
    SDL_LockMutex(s_lock);
    printf("                <============thread_work sleep\n");
    sleep(10);      // 用来测试获取锁
    printf("                <============thread_work wait\n");
    // 释放s_lock资源，并等待signal。之所以释放s_lock是让别的线程能够获取到s_lock
    SDL_CondWait(s_cond, s_lock); //另一个线程(1)发送signal和(2)释放lock后，这个函数退出

    printf("                <===========thread_work receive signal, continue to do ~_~!!!\n");
    printf("                <===========thread_work end\n");
    SDL_UnlockMutex(s_lock);
    return 0;
}
```


## 主函数中的主线程

**主线程的流程如下**

- 创建互斥锁、条件变量
- 创建一个线程，执行线程函数`thread_work`
- 主线程休眠，模拟任务的进行AQawaaaaaqwaaaaaaqAQ
- 尝试对互斥锁上锁，但此时子线程仍然在获取锁，因此阻塞在此
- 获取锁后，发送信号唤醒子线程的条件变量，由于锁仍然在主线程，因此子线程不会被唤醒，再次休眠
- 休眠`1s`后才释放锁，这是子线程才能真正被唤醒并获取锁
- 等待子线程结束，阻塞在此
- 子线程结束，将互斥锁和条件变量销毁

```c
int main()
{
    s_lock = SDL_CreateMutex();
    s_cond = SDL_CreateCond();
    SDL_Thread * t = SDL_CreateThread(thread_work,"thread_work",NULL);
    if(!t)
    {
        printf("  %s",SDL_GetError);
        return -1;
    }

    for(int i = 0;i< 2;i++)
    {
        sleep(2);
        printf("main execute =====>\n");
    }
    printf("main SDL_LockMutex(s_lock) before ====================>\n");
    SDL_LockMutex(s_lock);  // 获取锁，但是子线程还拿着锁
    printf("main ready send signal====================>\n");
    printf("main SDL_CondSignal(s_cond) before ====================>\n");
    SDL_CondSignal(s_cond); // 发送信号，唤醒等待的线程
    printf("main SDL_CondSignal(s_cond) after ====================>\n");
    sleep(1);
    SDL_UnlockMutex(s_lock);// 释放锁，让其他线程可以拿到锁
    printf("main SDL_UnlockMutex(s_lock) after ====================>\n");

    SDL_WaitThread(t, NULL);
    SDL_DestroyMutex(s_lock);
    SDL_DestroyCond(s_cond);

    return 0;
}
```



## 最终效果

最终效果如下：

![[Pasted image 20250329113504.png|600]]

# 整体代码

`main.c`
```c
#include <SDL.h>
#include <stdio.h>
#include <unistd.h>

SDL_mutex *s_lock = NULL;
SDL_cond *s_cond = NULL;

int thread_work()
{
    SDL_LockMutex(s_lock);
    printf("                <============thread_work sleep\n");
    sleep(10);      // 用来测试获取锁
    printf("                <============thread_work wait\n");
    // 释放s_lock资源，并等待signal。之所以释放s_lock是让别的线程能够获取到s_lock
    SDL_CondWait(s_cond, s_lock); //另一个线程(1)发送signal和(2)释放lock后，这个函数退出

    printf("                <===========thread_work receive signal, continue to do ~_~!!!\n");
    printf("                <===========thread_work end\n");
    SDL_UnlockMutex(s_lock);
    return 0;
}

#undef main
int main()
{
    s_lock = SDL_CreateMutex();
    s_cond = SDL_CreateCond();
    SDL_Thread * t = SDL_CreateThread(thread_work,"thread_work",NULL);
    if(!t)
    {
        printf("  %s",SDL_GetError);
        return -1;
    }

    for(int i = 0;i< 2;i++)
    {
        sleep(2);
        printf("main execute =====>\n");
    }
    printf("main SDL_LockMutex(s_lock) before ====================>\n");
    SDL_LockMutex(s_lock);  // 获取锁，但是子线程还拿着锁
    printf("main ready send signal====================>\n");
    printf("main SDL_CondSignal(s_cond) before ====================>\n");
    SDL_CondSignal(s_cond); // 发送信号，唤醒等待的线程
    printf("main SDL_CondSignal(s_cond) after ====================>\n");
    sleep(1);
    SDL_UnlockMutex(s_lock);// 释放锁，让其他线程可以拿到锁
    printf("main SDL_UnlockMutex(s_lock) after ====================>\n");

    SDL_WaitThread(t, NULL);
    SDL_DestroyMutex(s_lock);
    SDL_DestroyCond(s_cond);

    return 0;
}
```
