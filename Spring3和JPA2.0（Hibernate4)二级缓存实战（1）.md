# 背景

项目使用了：
- Spring Data JPA
- JPA2.0，使用Hibernate4作为实现
- Ehcache

# 依赖
下面是build.gradle中的依赖设置：

```
dependencies {
    compile 'org.springframework:spring-core:3.2.3.RELEASE'
    compile 'org.springframework:spring-webmvc:3.2.3.RELEASE'
    compile 'org.springframework:spring-context-support:3.2.3.RELEASE'
    compile 'org.springframework:spring-orm:3.2.3.RELEASE'
    compile 'org.springframework.data:spring-data-jpa:1.3.2.RELEASE'
    compile 'org.hibernate:hibernate-entitymanager:4.2.1.Final'
    
    compile 'org.hibernate:hibernate-validator:5.0.0.Final'
    compile 'commons-dbcp:commons-dbcp:1.4'
    compile 'com.h2database:h2:1.3.172'
    compile 'org.slf4j:slf4j-api:1.7.5'

    runtime 'org.slf4j:slf4j-log4j12:1.7.5'
    runtime 'log4j:log4j:1.2.17'
    runtime 'net.sf.ehcache:ehcache-core:2.6.6'
    runtime 'org.hibernate:hibernate-ehcache:4.2.1.Final'
}
```

# 配置

## Spring的配置

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jpa="http://www.springframework.org/schema/data/jpa" xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
      http://www.springframework.org/schema/data/jpa http://www.springframework.org/schema/data/jpa/spring-jpa.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx.xsd">

    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <property name="driverClassName" value="org.h2.Driver" />
        <!--<property name="url" value="jdbc:h2:~/databases/person" />-->
        <property name="url" value="jdbc:h2:file://D:\h2\wpsessdb;AUTO_SERVER=TRUE;USER=SA;" />
    </bean>


    <bean id="emf" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
        <property name="dataSource" ref="dataSource" />
        <property name="packagesToScan" value="com.kingsoft.wpsess.**.domain" />
        <property name="persistenceProvider">
            <bean class="org.hibernate.ejb.HibernatePersistence" />
        </property>
        <property name="jpaProperties">
            <map>
                <entry key="hibernate.dialect" value="org.hibernate.dialect.H2Dialect" />
                <entry key="hibernate.hbm2ddl.auto" value="update" />
                <entry key="hibernate.show_sql" value="true"/>
                <entry key="hibernate.cache.use_second_level_cache" value="true"/>
                <entry key="hibernate.cache.region.factory_class" value="org.hibernate.cache.EhCacheRegionFactory"/>
            </map>
        </property>
    </bean>

    <bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
        <property name="entityManagerFactory" ref="emf" />
    </bean>
    <tx:annotation-driven />


    <jpa:repositories base-package="com.github.yanhua365.myprj.*.repository"/>

</beans>
```

# Entity的配置

```
@Entity
@Table(name = "T_ESS_UPDATE_CONFIG")
@org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class UpdateConfig implements Serializable{
}
```
>使用JPA的@Cacheable标注没有起作用，使用了org.hibernate.annotations.Cache就可以了。后续需研究为什么JPA的@Cacheable不可以？

# Ehcache配置
Ehcache的配置是可选的，没有进行配置也是可以使用的。



