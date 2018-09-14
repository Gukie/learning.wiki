### refer
- http://www.infoq.com/cn/news/2015/12/linux-performance(性能分析的一些命令，有一些在mac中么有)

OOM发生时，可以通过以下步骤进行分析

### 1. 通过一下命令，查看系统的负载已经IO情况
- top，uptime，iostat 都可以查看系统的负载
- iostat可以查看系统的 IO情况

命令类似
```
iostat -w 3
uptime
top
```


### 2. 通过 jstat查看 JVM内存的变化情况
```
jstat -gc* PID interval countTimes
```
### 3. 通过 jstack查看 线程栈的情况，这时候可以使用 grep命令配合一起使用，过滤一些需要的数据，比如running，waiting，block的线程信息
```
jstack -l PID | grep -i -C 10 'WAITING'
```

### 4. 最后可以通过jmap将堆信息下载下来，通过MAT工具进行分析
