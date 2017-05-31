### 创建分支的原因
前段时间想通过BTrace计算代码中HashMap的实际大小。一番查找发现BTraceUtils中自带的sizeOf无法计算HashMap的大小，每次计算出的值都是不变的，无论加多少元素进去。查看源码发现sizeOf直接调用的是java.lang.instrument.Instrumentation的getObjectSize。

后来又发现了MemoryMeasurer这个项目，地址是：https://github.com/DimitrisAndreou/memory-measurer
其中MemoryMeasurer.measureBytes方法可以检测对象的真实大小，包括HashMap。

问题又来了，memory-measurer虽然好，但是检测线上对象不方便，而且没有办法使用BTrace提供的工具。
一个想法诞生了：融合他们！
     

### 加了什么东西？
现在主要是在BTraceUtils方法中加入了measureBytes方法可以像使用sizeof那样使用它，返回的是对象的真实大小。我贴一下例子：
 <pre>
import com.sun.btrace.annotations.*;
import static com.sun.btrace.BTraceUtils.*;

@BTrace public class Sizeof {
    @OnMethod(
        clazz="com.test.SomeClass",
        method = "search", location = @Location(Kind.RETURN)
    ) 
    public static void onnew(@Return Object obj) {
        println(Strings.concat("object of: ", Reflective.name(Reflective.classOf(obj))));
        println(Strings.concat(" size: ", Strings.str(sizeof(obj))));
        println(Strings.concat(" measureBytes: ", Strings.str(measureBytes(obj))));
    }
}
<code>
上面代码是检测目标JVM进程中com.test.SomeClass类执行search方法返回对象的大小。