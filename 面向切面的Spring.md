# 内容
1. [通过切点来选择连接点](#user-content-通过切点来选择连接点)
    1. [编写切点](#user-content-编写切点)
        1. [AspectJ指示器描述](#user-content-aspectj指示器描述)
        1. [指示器使用说明](#user-content-指示器使用说明)
    1. [使用注解创建切面](#user-content-使用注解创建切面)

# 通过切点来选择连接点
## 编写切点
###AspectJ指示器描述
AspectJ指示器|描述
----|----
arg()|限制连接点匹配参数为指定类型的执行方法
@args()|限制连接点匹配参数由指定注解标注的执行方法
execution()|用于匹配是连接点的执行方法
this()|限制连接点匹配AOP代理的bean引用为指定类型的类
target()|限制连接点匹配目标对象为指定类型的类
@target()|限制连接点匹配特定的执行对象，这些对象对应的类要具有指定类型的注解
within()|限制连接点匹配指定的类型
@within()|限制连接点匹配指定注解所标注的类型（当使用Spring AOP时，方法定义在由指定的注解所标注的类里）
@annotation()|限定匹配带有指定注解的连接点

> 使用上述指示器外的指示器时，Spring会抛出 __IllegalArgumentException__ 异常

除了上述指示器外，Spring还引入了 **bean()&nbsp;指示器**
###指示器使用说明
- **execution()&nbsp;指示器**
    - 格式: execution(类型 包名.类名.方法名(参数列表))
    - 示例: execution(* concert.Performance.perform(..))
    - 说明: 表示在切点方法执行时触发，首个*表示不关心返回类型，然后指定了全限定类名和方法名，方法中的**表示不关心参数为什么，即对concert包下的Performance类中的所有perform方法运行时触发切点。
- **within()&nbsp;指示器**
    - 格式: within(表达式)
    - 示例: within(concert.*)
    - 说明: 表示其包下所有方法调用时都会触发切点
- **bean()&nbsp;指示器**
    - 格式: bean(bean的id)
    - 示例: bean('woodstock')
    - 说明: 表示只有在id为woodstock的bean执行方法时才触发切点
- **&&&nbsp;连接符** 或 **||&nbsp;连接符**
    - 说明: 在两个指示器之间使用表示并且/或者的关系
    
## 使用注解创建切面
### 定义切面
```JAVA
package concert;

public interface Performance{
    void perform();
}
```
上例是一个能够代表任何表演的接口。<br>
```JAVA
@Aspect
public class Audience{
    @Before("execution(* concert.Performance.perform(..))")
    public void silenceCellPhone(){
        System.out.println("Silencing cell phones");
    }
    @Before("execution(* concert.Performance.perform(..))")
    public void takeSeats(){
        System.out.println("Taking Seats");
    }
    @AfterReturning("execution(* concert.Performance.perform(..))")
    public void applause(){
        System.out.println("CLAP CLAP CLAP!!!");
    }
    @AfterThrowing("execution(* concert.Performance.perform(..))")
    public void demandRefund(){
        System.out.println("Demanding a refund");
    }
}
```