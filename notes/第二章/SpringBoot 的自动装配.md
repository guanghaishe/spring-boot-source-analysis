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



#### 2.4.1 @ComponentScan

==重要：==用于扫描主启动类包及其子包下的所有组件，所以启动类必须要放到所有类所在包的最外层。

```java
@ComponentScan(
    excludeFilters = { 
        @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
		@Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class) 
    }
)
```

这段代码的含义并不是在“排除 `TypeExcludeFilter` 和 `AutoConfigurationExcludeFilter` 这两个类本身”。

而是**用这两个类（`TypeExcludeFilter`、`AutoConfigurationExcludeFilter`）作为“自定义排除规则”，去排除其它不该被扫描的类。**

简单理解：

- `FilterType.CUSTOM` 表示：这是一个“自定义规则”的过滤器，不是直接指定哪个类不加载。
- `classes = TypeExcludeFilter.class` 表示：使用 `TypeExcludeFilter` 这个类来决定哪些类要排除。
- `classes = AutoConfigurationExcludeFilter.class` 表示：使用 `AutoConfigurationExcludeFilter` 这个类来排除某些自动配置相关的 Bean。



#### 2.4.2 @EnableAutoConfiguration

`@EnableAutoConfiguration` 包含了两个注解

```java
@AutoConfigurationPackage
@Import(AutoConfigurationImportSelector.class)
```



##### 2.4.2.1 @AutoConfigurationPackage

```java
@Import(AutoConfigurationPackages.Registrar.class)
public @interface AutoConfigurationPackage {
    
}
```

`AutoConfigurationPackage`注解本身组合了一个 @Import 注解，导入了 `AutoConfigurationPackages.Registrar`。

```java
static class Registrar implements ImportBeanDefinitionRegistrar, DeterminableImports {

    @Override
    public void registerBeanDefinitions(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
        register(registry, new PackageImports(metadata).getPackageNames().toArray(new String[0]));
    }

    @Override
    public Set<Object> determineImports(AnnotationMetadata metadata) {
        return Collections.singleton(new PackageImports(metadata));
    }

}
```

`Registrar`本身要注册的对象，实际上是默认主启动类所在的包路径，也就是 `@AutoConfigurationPackage` 所在的包路径。

`metadata` 可以理解为 `@AutoConfigurationPackage` 本身，而 `PackageImports` 的构造函数，提取出了`@AutoConfigurationPackage `所在的包路径。

```java
PackageImports(AnnotationMetadata metadata) {
    AnnotationAttributes attributes = AnnotationAttributes
        .fromMap(metadata.getAnnotationAttributes(AutoConfigurationPackage.class.getName(), false));
    List<String> packageNames = new ArrayList<>();
    // 先提取两个属性
    for (String basePackage : attributes.getStringArray("basePackages")) {
        packageNames.add(basePackage);
    }
    for (Class<?> basePackageClass : attributes.getClassArray("basePackageClasses")) {
        packageNames.add(basePackageClass.getPackage().getName());
    }
    // 如果没有提取到，则提取被注解标注的类的所在包，即 SpringBoot 的主启动类所在包
    if (packageNames.isEmpty()) {
        packageNames.add(ClassUtils.getPackageName(metadata.getClassName()));
    }
    this.packageNames = Collections.unmodifiableList(packageNames);
}
```

提取出来后，调用 register 方法。

```java
public static void register(BeanDefinitionRegistry registry, String... packageNames) {
    if (registry.containsBeanDefinition(BEAN)) {
        BeanDefinition beanDefinition = registry.getBeanDefinition(BEAN);
        ConstructorArgumentValues constructorArguments = beanDefinition.getConstructorArgumentValues();
        constructorArguments.addIndexedArgumentValue(0, addBasePackages(constructorArguments, packageNames));
    }
    else {
        GenericBeanDefinition beanDefinition = new GenericBeanDefinition();
        beanDefinition.setBeanClass(BasePackages.class);
        // 只取第一个包名
        beanDefinition.getConstructorArgumentValues().addIndexedArgumentValue(0, packageNames);
        beanDefinition.setRole(BeanDefinition.ROLE_INFRASTRUCTURE);
        registry.registerBeanDefinition(BEAN, beanDefinition);
    }
}
```

可以看到，包路径最后被维护到了 `BasePackages.class` 中

```java
static final class BasePackages {

    private final List<String> packages;

    private boolean loggedBasePackageInfo;

    BasePackages(String... names) {
        List<String> packages = new ArrayList<>();
        for (String name : names) {
            if (StringUtils.hasText(name)) {
                packages.add(name);
            }
        }
        this.packages = packages;
    }
}
```

==注意：==此处所维护的路径，并不是用于扫描主启动类包及其子包下的所有组件，是为了后续更方便的整合第三方技术。



##### 2.4.2.2 AutoConfigurationImportSelector

`AutoConfigurationImportSelector` 所做的事情是利用**SPI机制加载所有配置了 @EnableAutoConfiguration 的自动配置类。**

核心代码 ：

```java
protected AutoConfigurationEntry getAutoConfigurationEntry(AnnotationMetadata annotationMetadata) {
    if (!isEnabled(annotationMetadata)) {
        return EMPTY_ENTRY;
    }
    // 加载注解属性配置
    AnnotationAttributes attributes = getAttributes(annotationMetadata);
    // 真正加载自动配置类的动作
    List<String> configurations = getCandidateConfigurations(annotationMetadata, attributes);
    // 去重
    configurations = removeDuplicates(configurations);
    // 获取显式配置了要移除的自动配置类
    Set<String> exclusions = getExclusions(annotationMetadata, attributes);
    checkExcludedClasses(configurations, exclusions);
    // 移除
    configurations.removeAll(exclusions);
    configurations = getConfigurationClassFilter().filter(configurations);
    // 广播 AutoConfigurationImportEvents 事件
    fireAutoConfigurationImportEvents(configurations, exclusions);
    return new AutoConfigurationEntry(configurations, exclusions);
}
```

其中利用 SPI 机制加载所有自动配置类的代码如下：

```java
protected List<String> getCandidateConfigurations(AnnotationMetadata metadata, AnnotationAttributes attributes) {
    List<String> configurations = SpringFactoriesLoader.loadFactoryNames(getSpringFactoriesLoaderFactoryClass(),getBeanClassLoader());
    // 断言
    return configurations;
}

protected Class<?> getSpringFactoriesLoaderFactoryClass() {
    return EnableAutoConfiguration.class;
}
```





### 2.5 总结

+ `@SpringBootApplication` 包含 `@ComponentScan` 注解，可以默认扫描当前包及子包下的所有组件
+ `@EnableAutoConfiguration` 中包含 `@AutoConfigurationPackage` 注解，可以记录下最外层根包的位置，以便第三方框架整合使用
+ `@EnableAutoConfiguration` 中导入的 `AutoConfigurationImportSelector`，利用 SPI 的机制加载了所有自动配置类













## 附录

### 1. 空间换时间

```java
@Override
public boolean match(MetadataReader metadataReader, MetadataReaderFactory metadataReaderFactory)
    throws IOException {
    if (this.beanFactory instanceof ListableBeanFactory && getClass() == TypeExcludeFilter.class) {
        for (TypeExcludeFilter delegate : getDelegates()) {
            if (delegate.match(metadataReader, metadataReaderFactory)) {
                return true;
            }
        }
    }
    return false;
}

private Collection<TypeExcludeFilter> getDelegates() {
    Collection<TypeExcludeFilter> delegates = this.delegates;
    if (delegates == null) {
        delegates = ((ListableBeanFactory) this.beanFactory).getBeansOfType(TypeExcludeFilter.class).values();
        this.delegates = delegates;
    }
    return delegates;
}
```

在存储的过程中，不一定要存在 Map 中，也可以作为变量存在。

相似的例子在 SpringBoot 源码中大量存在：

```java
private boolean isAutoConfiguration(MetadataReader metadataReader) {
    return getAutoConfigurations().contains(metadataReader.getClassMetadata().getClassName());
}

protected List<String> getAutoConfigurations() {
    if (this.autoConfigurations == null) {
        this.autoConfigurations = SpringFactoriesLoader.loadFactoryNames(EnableAutoConfiguration.class,this.beanClassLoader);
    }
    return this.autoConfigurations;
}
```





