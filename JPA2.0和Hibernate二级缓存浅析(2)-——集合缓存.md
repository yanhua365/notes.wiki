JPA标准里没有集合缓存相关的注解，根据[这篇文章](http://stackoverflow.com/questions/14365297/can-we-use-jpa2-annotations-to-cache-associations)的描述，可以使用Hibernate的注解来实现：

```
@org.hibernate.annotations.Cache(usage=CacheConcurrencyStrategy.NONSTRICT_READ_WRITE)
private Set<Student> supervisionGroup;
```

> 有个疑问：如果集合的lazy属性是false的时候，需要集合缓存吗？集合缓存会器作用吗？

文章里也解释里一对多，多对一关联时命中缓存的原理：


***

I think after some research I'm able to answer my own question. The key is that Hibernate dehydrates objects in the 2LC and this will influence whether you need to explicitly cache the associations.

Please add more details if I've missed anything or got any detail wrong.

Here's a simplified class structure:
```
@Entity
@Cacheable
public class Tutor
{
   @OneToMany(mappedBy="tutor")
   private Set<Student> students;
}

@Entity
@Cacheable
public class Student
{
   @ManyToOne(fetch=FetchType.LAZY)
   @JoinColumn(name="TUTOR_FK")
   private Tutor tutor;
}
```
For Hibernate

The Second Level Cache (2LC) stores entities in a dehydrated form, eg:
```
{1=CacheEntry(Tutor)[1, Jack Daw]}
{1=CacheEntry(Student)[1, Jane Smith, 1]}    
```
The final 1 in the Student data is the foreign key to tutor.

So if you have a reference to Student id 1 and follow the reference to the tutor, we get a cache hit because the foreign key is in the cache. No extra select is needed.

However, if you go the other way, calling getStudents() on the Tutor, there is no foreign key in the 2LC so a select is needed. (once the select completes, hibernate has the ids and can start hitting the 2LC).

To avoid this, you will need to add the old org.hibernate.annotations.Cache annotation to the @OneToMany relationship.

For EclipseLink

I don't have an EclipseLink installation to hand so I can't test this but I understand that EclipseLink stores the 2LC data in the form of the original object graph, so the above isn't relevant. As per Chris' answer, the entity is cached with its references so further annotating isn't needed.