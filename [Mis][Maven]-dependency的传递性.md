## refer
- https://blog.csdn.net/kimylrong/article/details/50353161
- http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html
- https://blog.csdn.net/mn960mn/article/details/50894022(import scope的作用，可以用来解决多继承的问题，同时让dependency更清晰)

### 依赖传递性
当 dependency A在项目avatar中，然后其依赖其他当dependency，顺序为：
```
A->B->C->D

```
那么，假设A的自身scope是第一列，D的自身scope是第一行，那么D在项目avatar中的scope为他们两个的交集，如下：

| | compile |provided | runtime | test|
| ------------- |-------------|-------------|-------------|-----|
| compile| compile|- | runtime  |-|
| provided|provided  | -|provided  |-|
| runtime|runtime  | -|runtime  |-|
| test| test| -  |test  |-|


### Import的作用
- maven是单继承的，不能继承多个
- import scope可以在dependencyManagement中使用，然后再 dependencyManagement 外面，只引入项目需要的dependency即可

```xml
    <parent>
        <groupId>com.lokia.parent</groupId>
        <artifactId>lokia-parent</artifactId>
        <version>1.5.6.RELEASE</version>
    </parent>

<dependencyManagement>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-dependencies</artifactId>
			<version>1.3.3.RELEASE</version>
			<type>pom</type>
			<scope>import</scope>
		</dependency>
	</dependencies>
</dependencyManagement>
 
<dependencies>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-web</artifactId>
	</dependency>

<dependencies>
```

