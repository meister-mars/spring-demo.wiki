# 内容
* 声明bean
* 构造器注入/Setter方法注入
* 装配bean
* 控制bean的创建及销毁

# Spring配置方案
* 隐式bean发现机制和自动装配
* JAVA显式配置
* XML显式配置

## 1. 自动化装配bean
* 组件扫描: Spring会自动发现应用上下文中创建的bean
* 自动装配: Spring自动满足bean之间依赖

### 1.1 创建可被发现的bean
**利用CompactDisc接口再Java中定义CD概念**
```Java
public interface CompactDisc {
  void play();
}
```
**使用@Component注解CompactDisc接口的实现类SgtPeppers**
```Java
@Component
public class SgtPeppers implements CompactDisc {
  private String title = "Sgt. Pepper's Lonely Hearts Club Band";
  private String artist = "The Beatles";
  public void play(){
    System.out.println("Playing " + title + " by " + artist);
  }
}
```
* 注解了 **@Component** 的类会由spring来处理，不需要进行显式配置
* Spring默认 **不启用** 组件扫描，所以需要**显式配置**以启用组件扫描功能

### 1.2 显式配置启用组件扫描
> 如果没有其他配置，则 **@ComponentScan** 会默认扫描与配置类相同的包

###### 1.2.1 通过Java配置
**添加带有@Configuration注解的配置类CDPlayerConfig并使用@ComponentScan启用组件扫描**
```Java
@Configuration
@ComponentScan()
public class CDPlayerConfig {
}
```
> 要指定扫描的包，可以使用默认的 **value** 属性，或使用 **basePackages** 属性<br>注意basePackages是可以复数的，而且类型为String，即不是类型安全的<br>spring也提供了 **basePackageClasses** 属性，可以用来指定包下的某个类或接口

###### 1.2.2 通过XML配置
**在beans中添加Spring context的<context:component-scan>元素**
```XML
<context:component-scan base-packge="soundsystem">
```
### 1.3 为组件扫描的bean命名
> Spring应用上下文中所有的bean都会给定一个id。默认给定的id就是将类名第一个字母变为小写

###### 1.3.1 通过 **@Component** 注解的属性定义bean的id
```Java
@Component("lonelyHeartsClub")
public class SgtPeppers implements CompactDisc {
  ...
}
```
###### 1.3.2 通过 **@Named** 注解定义bean的id
> **Named** 不是spring的注解，而是java依赖注入规范

```Java
@Named("lonelyHeartsClub")
public class SgtPeppers implements CompactDisc {
  ...
}
```
### 1.4 自动装配bean
> 借助Spring的 **@AutoWired** 注解可以实现让Spring自动装配bean

**通过自动装配，将一个CompactDisc注入到CDPlayer中**
```Java
@Component
public class CDPlayer implements MediaPlayer {
  private CompactDisc cd;

  @AutoWired
  public CDPlayer(CompactDisc cd){
    this.cd = cd;
  }

  public void play() {
    cd.play();
  }
}
```
除了构造函数可以自动装配，setter方法也可以装配
```Java
@AutoWired
public void setCompactDisc(CompactDisc cd){
  this.cd = cd;
}
```
甚至可以在任意方法上注解以达到装配的作用
```Java
@AutoWired
public void insertDisc(CompactDisc cd){
  this.cd = cd;
}
```
当Spring没有匹配到bean的时候会再应用上下文创建的时候抛出异常，为了避免这种情况，你可以将@AutoWired的 **required** 属性设置为 **false**
> 当你将其设为false时，如果你的代码中没有进行null检查时这个未装配的属性可能会抛出异常。
