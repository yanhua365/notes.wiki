最近项目里用到Spring-Data-JPA，JPA的实现用的是Hibernate，有一个场景特别适合用二级缓存。背景如下：

```
@Entity
@Table(name = "T_A")
@Cacheable
class A{

}

@Entity
@Table(name = "T_B")
@Cacheable
class B{
    @ManyToOne
    @JoinColumn(name = "a_id", nullable = false)
    private A a;

    @org.hibernate.annotations.Cache(usage=CacheConcurrencyStrategy.NONSTRICT_READ_WRITE)
    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER, mappedBy = "updateConfig",   orphanRemoval=true)
    private List<C> cs = new ArrayList<C>();
}


@Entity
@Table(name = "T_C")
@Cacheable
class C{
    @ManyToOne
    @JoinColumn(name = "b_id", nullable = false)
    private B b;
}
```

这三个对象都是全局的配置对象，很少修改，适合缓存，其中B比较关键，它和A，C都有管理，和A是单向的多对一管理，和C是双向一对多关联，C是一个值对象，只有通过B才能访问到它。

有一下几个问题需要回答：

# Spring JPA Data里如何使用查询缓存


# JPA里如何用集合缓存


# 单向一对多在关联访问时会使用缓存吗