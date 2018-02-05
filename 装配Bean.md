# 内容
1. [自动化装配bean](#user-content-自动化装配bean)
    1. [创建可被发现的bean](#user-content-创建可被发现的bean)
    1. [显式配置启用组件扫描](#user-content-显式配置启用组件扫描)
        1. [通过Java配置](#user-content-通过Java配置)
        1. [通过XML配置](#user-content-通过XML配置)
    1. [为组件扫描的bean命名](#user-content-为组件扫描的bean命名)
        1. [通过@Component注解的属性定义bean的id](#user-content-通过@Component注解的属性定义bean的id)
        1. [通过@Named注解定义bean的id](#user-content-通过@Named注解定义bean的id)
    1. [自动装配bean](#user-content-自动装配bean)
1. [通过Java代码装配bean](#user-content-通过Java代码装配bean)
    1. [创建配置类](#user-content-创建配置类)
    1. [声名bean](#user-content-声名bean)
    1. [借助JavaConfig实现注入](#user-content-借助JavaConfig实现注入)
1. [通过XML代码装配bean](#user-content-通过XML代码装配bean)
    1. [创建XML配置规范](#user-content-创建XML配置规范)
    1. [声名bean](#user-content-声名bean)
    1. [借助构造器注入初始化bean](#user-content-借助构造器注入初始化bean)
        1. [使用&lt;constructor-arg&gt;元素](#user-content-使用&lt;constructor-arg&gt;元素)
        1. [使用Spring3.0所引入的c-命名空间](#user-content-使用Spring30所引入的c-命名空间)
    1. [借助属性注入初始化bean](#user-content-借助属性注入初始化bean)
        1. [使用&lt;property&gt;元素](#user-content-使用&lt;property&gt;元素)
        1. [使用Spring 3.0所引入的p-命名空间](#user-content-使用Sprin30所引入的p-命名空间)
    1. [关于util命名空间](#user-content-关于util命名空间)
1. [导入和混合配置](#user-content-导入和混合配置)
    1. [在JavaConfig中引用其他配置](#user-content-在JavaConfig中引用其他配置)
        1. [导入Java配置](#user-content-导入Java配置)
        1. [导入XML配置](#user-content-导入XML配置)
    1. [在XML中引用其他配置](#user-content-在XML中引用其他配置)
        1. [导入XML配置](#user-content-导入XML配置)
        1. [导入Java配置](#user-content-导入Java配置)

# 自动化装配bean
* 组件扫描: Spring会自动发现应用上下文中创建的bean
* 自动装配: Spring自动满足bean之间依赖

## 创建可被发现的bean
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
## 显式配置启用组件扫描
如果没有其他配置，则 **@ComponentScan** 会默认扫描与配置类相同的包
### 通过Java配置
**添加带有@Configuration注解的配置类CDPlayerConfig并使用@ComponentScan启用组件扫描**
```Java
@Configuration
@ComponentScan()
public class CDPlayerConfig {
}
```
要指定扫描的包，可以使用默认的 **value** 属性，或使用 **basePackages** 属性<br>注意basePackages是可以复数的，而且类型为String，即不是类型安全的<br>spring也提供了 **basePackageClasses** 属性，可以用来指定包下的某个类或接口
### 通过XML配置
**在beans中添加Spring context的<context:component-scan>元素**
```XML
<context:component-scan base-packge="soundsystem">
```
## 为组件扫描的bean命名
Spring应用上下文中所有的bean都会给定一个id。默认给定的id就是将类名第一个字母变为小写
### 通过@Component注解的属性定义bean的id
```Java
@Component("lonelyHeartsClub")
public class SgtPeppers implements CompactDisc {
  ...
}
```
### 通过@Named注解定义bean的id
**Named** 不是spring的注解，而是java依赖注入规范
```Java
@Named("lonelyHeartsClub")
public class SgtPeppers implements CompactDisc {
  ...
}
```
## 自动装配bean
借助Spring的 **@AutoWired** 注解可以实现让Spring自动装配bean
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
当你将其设为false时，如果你的代码中没有进行null检查时这个未装配的属性可能会抛出异常。<br>
值得注意的是，若有一个以上的类实现了接口，注入时Spring会抛出异常，关于这一点会在后续章节进行处理。

# 通过Java代码装配bean
## 创建配置类
要通过Java代码装配bean，首先需要创建一个JavaConfig类，其关键在于需要为该类添加 **@Configuration** 注解。
```Java
@Configuration
public class CDPlayerConfig {
}
```
现在我们 **未启用** 组件扫描，因此这时运行测试用例，会失败并抛出 **BeanCreationException** 错误。
## 声名bean
这时要想通过测试，我们需要在配置类里声名bean。
例如在配置类中加入以下代码：
```Java
@Bean
public CompactDisc sgtPeppers() {
  return new SgtPeppers();
}
```
**@Bean** 注解会告诉Spring这个方法返回的对象需要注册为Spring应用上下文中的bean。<br>
bean的id默认与@Bean注解的方法名一致，若要指定id，可以使用 **name** 属性
```Java
@Bean(name="lonelyHeartsClubBand")
public CompactDisc sgtPeppers() {
  return new SgtPeppers();
}
```
## 借助JavaConfig实现注入
* 通过引用创建bean的方法
```Java
@Bean
public CDPlayer cdPlayer() {
  return new cdPlayer(sgtPeppers());
}
```
但是像如下两个cdPlayer则会拿到 **相同的SgtPeppers实例** 。
```Java
@Bean
public CDPlayer cdPlayer() {
  return new cdPlayer(sgtPeppers());
}
@Bean
public CDPlayer anotherCdPlayer() {
  return new cdPlayer(sgtPeppers());
}
```
* 通过传入参数方式（更好理解）
```Java
@Bean
public CDPlayer cdPlayer(CompactDisc cd) {
  return new cdPlayer(cd);
}
```

# 通过XML代码装配bean
## 创建XML配置规范
**最为简单的Spring XML配置如下所示**
```XML
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans-4.0.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context-4.0.xsd">
        <!-- configuration details go here -->
</beans>
```
## 声名bean
在xml中声名bean，需要在&lt;beans&gt;元素下插入&lt;bean&gt;元素
```XML
<bean class="soundsystem.SgtPeppers" />
```
因为没有明确给定ID，所以这个bean将会根据全限定雷蒙进行命名，即soundsystem.SgtPeppers#0<br>
可以为这个bean设置 **id属性** 以自定义命名
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc" />
```
## 借助构造器注入初始化bean
### 使用&lt;constructor-arg&gt;元素
* 对象形式
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc" />
<bean class="soundsystem.CDPlayer" id="cdPlayer">
  <constructor-arg ref="compactDisc" />
</bean>
```
* 字面量形式
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc">
  <constructor-arg value="Sgt. Pepper's Lonely Hearts Club Band" name="title" />
  <constructor-arg value="The Beatles" index="1" />
</bean>
```
* 集合形式
list表示这是一个java.util.List实例而set则是java.util.Set<br>
value元素直接指定每个元素的值，而ref元素则是引用另外的bean
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc">
  <constructor-arg index="0" >
    <list>
      <value>Sgt. Pepper's Lonely Hearts Club Band</value>
      <value>Getting Better</value>
    </list>
  </constructor-arg>
</bean>
<bean class="soundsystem.CDPlayer" id="cdPlayer">
  <constructor-arg name="cd">
    <set>
      <ref bean="compactDisc">
    </set>
  </constructor-arg>
</bean>
```
### 使用Spring3.0所引入的c-命名空间
* 对象形式
参数结构为 **c:参数名-ref="参数值"** 或 **c:_参数位置-ref="参数值"**
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc" />
<bean class="soundsystem.CDPlayer" id="cdPlayer" c:cd-ref="compactDisc" />
```
* 字面量形式
参数结构为 **c:参数名="参数值"** 或 **c:_参数位置="参数值"**
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc" />
<bean class="soundsystem.CDPlayer" id="cdPlayer" c:title="Sgt. Pepper's Lonely Hearts Club Band" c:_1="The Beatles">
</bean>
```
## 借助属性注入初始化bean
借助属性还是借助构造器注入只是有他们是弱依赖还是强依赖决定
### 使用&lt;property&gt;元素
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc">
  <property value="Sgt. Pepper's Lonely Hearts Club Band" name="title" />
  <property value="The Beatles" name="artist" />
</bean>
<bean class="soundsystem.CDPlayer" id="cdPlayer">
  <property name="compactDisc" ref="compactDisc" />
</bean>
```
### 使用Spring3.0所引入的p-命名空间
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc" p:title="Sgt. Pepper's Lonely Hearts Club Band" p:artist="The Beatles"/>
<bean class="soundsystem.CDPlayer" id="cdPlayer" p:compactDisc-ref="compactDisc" />
```
## 关于util命名空间
元素|描述
----|----
&lt;util:constant&gt;|引用public static域，并暴露为bean
&lt;util:property-path&gt;|引用一个bean的属性（或内嵌属性），并暴露为bean
&lt;util:properties&gt;|创建类型为java.util.Properties的bean
&lt;util:list&gt;|创建类型为java.util.List的bean
&lt;util:set&gt;|创建类型为java.util.Set的bean
&lt;util:map&gt;|创建类型为java.util.Map的bean

# 导入和混合配置
## 在JavaConfig中引用其他配置
### 导入Java配置
要导入Java配置，需要在JavaConfig类上使用 **@Import** 注解
```JAVA
// AppConfig
@Configuration
@Import(CDPlayerConfig.class,CDConfig.class)
public class AppConfig {}
// CDPlayerConfig
@Configuration
public class CDPlayerConfig{
  @Bean
  public CDPlayer cdPlayer(CompactDisc cd){
    return new cdPlayer(cd);
  }
}
// CDConfig
@Configuration
public class CDConfig{
  @Bean
  public CompactDisc blankDisc(){
    return new BlankDisc();
  }
}
```
### 导入XML配置
要导入XML配置，需要在JavaConfig类上使用 **@ImportResource** 注解
```JAVA
// AppConfig
@Configuration
@Import(CDPlayerConfig.class)
@ImportResource("classpath:cd-config.xml")
public class AppConfig {}
// CDPlayerConfig
@Configuration
public class CDPlayerConfig{
  @Bean
  public CDPlayer cdPlayer(CompactDisc cd){
    return new cdPlayer(cd);
  }
}
```
```XML
<bean class="soundsystem.SgtPeppers" id="compactDisc" c:_0="Sgt. Pepper's Lonely Hearts Club Band" c:_1="The Beatles">
  <constructor-arg index="2" >
    <list>
      <value>Sgt. Pepper's Lonely Hearts Club Band</value>
      <value>Getting Better</value>
    </list>
  </constructor-arg>
</bean>
```

## 在XML中引用其他配置
### 导入XML配置
```XML
<!-- app-config.xml -->
<beans ...>
  <import resource="cd-config.xml">
  <import resource="cd-player-config.xml">
</beans>
<!-- cd-config.xml -->
<beans ...>
  <bean class="soundsystem.SgtPeppers" id="compactDisc" c:_0="Sgt. Pepper's Lonely Hearts Club Band" c:_1="The Beatles">
    <constructor-arg index="2" >
      <list>
        <value>Sgt. Pepper's Lonely Hearts Club Band</value>
        <value>Getting Better</value>
      </list>
    </constructor-arg>
  </bean>
</beans>
<!-- cd-player-config.xml -->
<beans ...>
  <bean class="soundsystem.CDPlayer" id="cdPlayer" c:_0-ref="compactDisc" />
</beans>
```
### 导入Java配置
```XML
<!-- app-config.xml -->
<beans ...>
  <bean class="soundsystem.CDCOnfig">
  <import resource="cd-player-config.xml">
</beans>
<!-- cd-player-config.xml -->
<beans ...>
  <bean class="soundsystem.CDPlayer" id="cdPlayer" c:_0-ref="compactDisc" />
</beans>
```
```JAVA
@Configuration
public class CDConfig{
  @Bean
  public CompactDisc blankDisc(){
    return new BlankDisc();
  }
}
```
