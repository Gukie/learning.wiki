关于UncaughtException， 一般的，都是在运行体的run中发生异常，会被 UnCaughtExceptionHandler捕捉到，并进行响应的处理

但是对于 ExecutorService则需要分情况

ExecutorService.execute(Runnable) - 发生了异常，可以被UnCaughtExceptionHandler 捕捉到
ExecutorService.submit(Runnable) - 即使发生了异常也不会被UnCaughtExceptionHandler 捕捉到

---
ExecutorService.submit(Runnable) 的异常不会被捕捉到的原因是：在执行之前， runnable对象被包了一层，以至于在执行的时候被调包了

```java
ExecutorService.submit(Runnable) 执行的时候，会真正执行 AbstractExecutorService.submit(Runnable)
 public Future<?> submit(Runnable task) {
        if (task == null) throw new NullPointerException();
        RunnableFuture<Void> ftask = newTaskFor(task, null); // 1. 先对Runnable进行包装
        execute(ftask);// 2. 然后在对包装好的 runnable类执行execute;这样在真正执行的时候，就会调用新的runnable包装类的run方法
        return ftask;
    }
```

其中 RunnableFuture的常见的实现类是： FutureTask， 它的run方法如下：
```java 
  public void run() {
        if (state != NEW ||
            !RUNNER.compareAndSet(this, null, Thread.currentThread()))
            return;
        try {
            Callable<V> c = callable;
            if (c != null && state == NEW) {
                V result;
                boolean ran;
                try {
                    result = c.call();
                    ran = true;
// 以下对exception进行了catch，并进行封装， 所以即使有异常也被抹掉了，故线程感知不到，从而就没有UncaughtExceptionHandler什么事了
                } catch (Throwable ex) { 
                    result = null;
                    ran = false;
                    setException(ex);
                }
                if (ran)
                    set(result);
            }
        } finally {
            // runner must be non-null until state is settled to
            // prevent concurrent calls to run()
            runner = null;
            // state must be re-read after nulling runner to prevent
            // leaked interrupts
            int s = state;
            if (s >= INTERRUPTING)
                handlePossibleCancellationInterrupt(s);
        }
    }
```

最后，要获取执行的异常信息，只有在futureTask.get()的时候能获取到
```java
 public V get() throws InterruptedException, ExecutionException {
        int s = state;
        if (s <= COMPLETING)
            s = awaitDone(false, 0L);
        return report(s);
    }

 private V report(int s) throws ExecutionException {
        Object x = outcome;
        if (s == NORMAL)
            return (V)x;
        if (s >= CANCELLED)
            throw new CancellationException();
        throw new ExecutionException((Throwable)x);
    }
```