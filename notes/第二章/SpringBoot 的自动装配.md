# SpringBoot 源码分析与解读



## 2. SpringBoot 装配机制



### 2.1 模块装配

`@import`可以导入以下类

+ 普通的 `class` 类
+ `@Configuration` 配置类 + `@Bean`
+ `ImportSelector` 的实现类
+ `ImportBeanDefinitionRegistrar` 的实现类



### 2.2 条件装配

+ `@Profile`
+ `@Conditional`
+ `@ConditionalOnClass` & `@ConditionalOnMissingClass`
+ `@ConditionalOnBean` & `@ConditionalOnMissingBean`



### 2.3 SPI机制

Spring中的SPI：所有定义的 `SPI` 文件都必须放在项目的 **`META-INF/services`** 目录下，且 文件名必须为 **`spring.factories`** 。

规则：被检索的类/接口/注解的全限定名作为 properties 的 key，具体要检索的类的全限定类名作为 value。

```properties
com.bamao.springboot.d_spi.bean.DemoDao = \
   com.bamao.springboot.d_spi.bean.impl.MysqlDao,\
   com.bamao.springboot.d_spi.bean.impl.OracleDao
```

负责加载 SPI 文件的是 **`SpringFactoryiesLoader`** 。



### 2.4 自动装配

SpringBoot的自动装配 = **模块装配** + **条件装配** + **SPI机制**

`@EnableAutoConfiguration` 包含了两个注解

```java
@AutoConfigurationPackage
@Import(AutoConfigurationImportSelector.class)
```

`@AutoConfigurationPackage`的作用是将主启动类的包记录下来，注册到 AutoConfigurationPackages 中。

`AutoConfigurationImportSelector` 所做的事情是利用**SPI机制加载所有配置了 @EnableAutoConfiguration 的自动配置类。**