## refer
- https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html (Build lifecycle)
- https://maven.apache.org/guides/mini/guide-configuring-plugins.html#Help_Goal (Plugins)
- https://maven.apache.org/plugins/index.html

## maven，本质就是一个插件执行的框架

>Maven is - at its heart - a plugin execution framework; all work is done by plugins. Looking for a specific goal to execute? This page lists the core plugins and others. There are the build and the reporting plugins:

>- **Build plugins** will be executed during the build and they should be configured in the <build/> element from the POM.
>- **Reporting plugins** will be executed during the site generation and they should be configured in the <reporting/> element from the POM. Because the result of a Reporting plugin is part of the generated site, Reporting plugins should be both internationalized and localized. You can read more about the localization of our plugins and how you can help


## plugin
Plugin，就是MOJO； Maven plain Old Java Object，就像POJO是 Plain Old Java Object一样


MOjo的定义
```java
/**
 * @goal query
 */
public class MyQueryMojo
    extends AbstractMojo
{
    /**
     * @parameter expression="${query.url}"
     */
    private String url;
 
    /**
     * @parameter default-value="60"
     */
    private int timeout;
 
    /**
     * @parameter
     */
    private String[] options;
 
    public void execute()
        throws MojoExecutionException
    {
        ...
    }
}
```

plugin的参数需要在configuration中使用
```xml
<project>
  ...
  <build>
    <plugins>
      <plugin>
        <artifactId>maven-myquery-plugin</artifactId>
        <version>1.0</version>
        <configuration>
          <url>http://www.foobar.com/query</url>
          <timeout>10</timeout>
          <options>
            <option>one</option>
            <option>two</option>
            <option>three</option>
          </options>
        </configuration>
      </plugin>
    </plugins>
  </build>
  ...
</project>
```

## lifecycle
生命周期的一些命令，本质是执行对应的plugin+goal



| command  | plugin:goal|
| ------------- | ------------- |
|clean	|clean:clean|
|process-resources|	resources:resources|
|compile	|compiler:compile|
|process-test-resources	|resources:testResources|
|test-compile	|compiler:testCompile|
|test	|surefire:test|
|install	|install:install|
|deploy	|deploy:deploy|