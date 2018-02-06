# 内容
1. [通过切点来选择连接点](#user-content-通过切点来选择连接点)
    1. [编写切点](#user-content-编写切点)
    1. [在切点中选择bean](#user-content-在切点中选择bean)

# 通过切点来选择连接点
AspectJ指示器|描述
---|---
arg()|限制
@args()|
execution()|
this()|
target()|
@target()|
within()|
@within()|
@annotation()|
## 编写切点
```JAVA
package concert;

public interface Performance{
    void perform();
}
```
上里是一个能够代表任何表演的接口。<br>

**切点定义**
1. execution( * concert.Performance.perform(..))<br>
    - 其中 **execution()&nbsp;指示器** 表示在切点方法执行时触发，首个*表示不关心返回类型，然后指定了全限定类名和方法名，方法中的**表示不关心参数为什么，即对concert包下的Performance类中的所有perform方法运行时触发切点。
1. execution( * concert.Performance.perform(..))&&within(concert.*)<br>
    - 其中使用了 **&&&nbsp;连接符** 表示需要满足所有条件才会触发切点。
    - 其中 **within()&nbsp;指示器** 表示其包下所有方法调用时都会触发切点

## 在切点中选择bean

