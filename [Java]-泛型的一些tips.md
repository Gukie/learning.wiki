### refer
- https://blog.csdn.net/briblue/article/details/76736356

### tips

1.  类型擦除
在编译的时候，是强类型，必须类型匹配；
在运行时，类型却是被擦除调的； 具体类型会通过 类型转译 还原回来

```java
        List<String> strList = new ArrayList<>();
        strList.add("hello");
        
        List<Integer> integerList = new ArrayList<>();
        integerList.add(100);
        System.out.println("List<String>.getClass() == List<Integer>.getClass(): "+ (strList.getClass() == integerList.getClass()));
```
结果是：
true


```java
public class GenericsBean<T> {

    private T obj;
}


// following is testing code
GenericsBean<String> genericsBean = new GenericsBean<>();
System.out.println(genericsBean.getClass().getName());
//        Field[] fields = genericsBean.getClass().getFields();
        Field[] fields = genericsBean.getClass().getDeclaredFields();
        if(fields !=null && fields.length>0){
            for (Field field : fields) {
                System.out.println(field.getName()+":"+field.getType().getName());

            }
        }        
```
输出结果是：
```
com.lokia.basic.generics.GenericsBean
obj:java.lang.Object
```


```java
public class GenericsExtendBean<T extends Number> {

    private T obj;

}


// following is testing code
GenericsExtendBean<Long> genericsExtendBean = new GenericsExtendBean<>();
System.out.println(genericsBean.getClass().getName());
//        Field[] fields = genericsBean.getClass().getFields();
        Field[] fields = genericsBean.getClass().getDeclaredFields();
        if(fields !=null && fields.length>0){
            for (Field field : fields) {
                System.out.println(field.getName()+":"+field.getType().getName());

            }
        }  
```
输出结果是：
```
com.lokia.basic.generics.GenericsExtendBean
obj:java.lang.Number
```



#### 泛型的限制

泛型在编译的时候，会进行类型检查，但是在运行时却不会进行类型检查。。这就造成一个漏洞：
可以在运行时通过反射，添加不同类型的数据
```java
private static void doBadThingViaGenerics() {
        List<Double> doubleList = new ArrayList<>();
        try {
            Method method = doubleList.getClass().getMethod("add", Object.class);
            method.invoke(doubleList,"C10K");
            method.invoke(doubleList,100);
            method.invoke(doubleList,new GenericsBean<>());
//            doubleList.forEach(item->{ //这种方式，item是一个Double类型，会有类型转换的问题
//                System.out.println(item);
//            });
            for (Object obj : doubleList) {
                System.out.println(obj);

            }
        } catch (NoSuchMethodException | IllegalAccessException | InvocationTargetException e) {
            e.printStackTrace();
        }
    }
```