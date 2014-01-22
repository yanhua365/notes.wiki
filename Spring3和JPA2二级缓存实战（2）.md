本节配置查询缓存。

# 启用查询缓存

```
<entry key="hibernate.cache.use_query_cache" value="true"/>
```

# 查询缓存的原理和关键步骤

为查询设置缓存关键是在query语句里指定：
```
public List<UpdateTemplate> findAll() {
        TypedQuery<UpdateTemplate> query = em.createQuery("select t from UpdateTemplate t order by t.id desc", UpdateTemplate.class);
        query.setHint("org.hibernate.cacheable", Boolean.TRUE);
        return query.getResultList();
    }
```
如果对应的表有改动，查询缓存会失效。
另外，查询缓存值缓存对象的id，所以前提是一定集合里的对象一定要先设置好对象缓存哦。

# 扩展Repository对象
由于使用了Spring Data JPA，Repository的查询方法都是有框架生成的，下面说一下如何给它增加自己的方法。我们以要扩展UpdateTemplateRepository这个对象为例。

## 新建自定义接口UpdateTemplateRepositoryCustom 

```
public interface UpdateTemplateRepositoryCustom {
    List<UpdateTemplate> findAll();
}
```

## 定义一个实现类
```
public class UpdateTemplateRepositoryImpl  implements UpdateTemplateRepositoryCustom {

    @PersistenceContext
    private EntityManager em;

    @Override
    public List<UpdateTemplate> findAll() {
        TypedQuery<UpdateTemplate> query = em.createQuery("select t from UpdateTemplate t order by t.id desc", UpdateTemplate.class);
        query.setHint("org.hibernate.cacheable", Boolean.TRUE);
        return query.getResultList();
    }
}
```

> 注意类名的约定，是原来的类名加上"Impl"后缀。默认是这样的，后缀可以在Spring的配置文件里指定。

## 扩展上面的接口

```
public interface UpdateTemplateRepository extends JpaRepository<UpdateTemplate, Long> ,UpdateTemplateRepositoryCustom{

}
```


## 其他方案

有人用下面的方案更简单实现了查询缓存：

```
public interface ServiceRepository extends CrudRepository<Service, Long>, JpaSpecificationExecutor<Service> {
    @Cacheable("merchantServices")
    @Query("select s from Service s JOIN s.statusList sas where s.status=?1 and s.priviligedUser.priviligedUserType IN (2,4) and (s.id IN (select st.id from Service st inner join st.tags tag where tag IN (?3)) or s.serviceType IN (?2)) and sas.active=true and sas.transactorType=?4 ORDER BY s.name")
    List<Service> getAllMerchantServicesByStatusTypeAndTags(ServiceStatus status, List<ServiceType> type, List<String> tags, TransactorType transactor);
}
```

http://stackoverflow.com/questions/18872643/spring-data-hibernate-query-caching-not-working

但是这种缓存的失效需要自己来管理，比如看Spring Data JPA Example里的代码：
```
public interface CachingUserRepository extends CrudRepository<User, Long> {

        @Override
        @CacheEvict("byUsername")
        <S extends User> S save(S entity);

        @Cacheable("byUsername")
        User findByUsername(String username);
}
```
https://github.com/spring-projects/spring-data-jpa-examples/blob/master/spring-data-jpa-example/src/main/java/org/springframework/data/jpa/example/repository/caching/CachingUserRepository.java