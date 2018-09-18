## refer
- https://help.aliyun.com/document_detail/52158.html?spm=a2c4g.11186623.6.728.33eb2429Tg81Ff
- https://xu3352.github.io/mysql/2017/07/08/msyql-show-full-processlist
- https://blog.csdn.net/juan083/article/details/54889893

## 连接数过高
当“连接数过高”发生，或者CPU过高时，可以通过 show processList，查看那些线程的一些状态，从而看看是否有一些SQL或者程序写的有问题

### 满查询发生
当一个SQL执行了过长时间时，可以使用Explain进行SQL的分析