### refer
- https://www.java.com/en/download/faq/java_webstart.xml (javaws)
- https://blog.csdn.net/topwqp/article/details/8595936 (java，Javaw，javaws)


### java，javaw 和 javaws的关系
- java: java程序，从窗口中运行，如果运行的是GUI的程序，则需要等窗口关闭之后才能继续下一个命令，因为它会占用窗口
- javaw:  不从窗口中运行java程序; 可以直接运行GUI的程序，而不会阻塞住窗口，即窗口还可以继续执行其他的命令; 比如 Eclipse/IntelliJ 中启动java程序，就是javaw; 直接双击jar包也是 javaw进程

- javaws: 启动web的java程序
