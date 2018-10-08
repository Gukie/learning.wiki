## refer
- https://blog.csdn.net/kimylrong/article/details/50353161
- http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html

### 依赖传递性
当 dependency A在项目avatar中，然后其依赖其他当dependency，顺序为：
```
A->B->C->D

```
那么，假设A的自身scope是第一列，D的自身scope是第一行，那么D在项目avatar中的scope为他们两个的交集，如下：

| -| compile |provided | runtime | test|
| ------------- | ------------- | ------------- | ------------- |
| compile| compile|- | runtime  |-|
| provided|provided  | -|provided  |-|
| runtime|runtime  | -|runtime  |-|
| test| test| -  |test  |-|


