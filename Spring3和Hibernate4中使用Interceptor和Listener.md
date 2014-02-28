项目使用了Spring3.2.6和Hibernate4.1，没有使用JPA。想在Model的基类里统一处理创建时间和最后更新时间。

在实体类上使用JPA的@PrePersist等Annotation（失败）
=========================================================
想使用Hibernate的拦截器或监听器来处理所有model的创建时间和最后更新时间自动更新的功能。
最找使用了JPA的注解。

```
import java.util.Date;

import javax.persistence.Column;
import javax.persistence.MappedSuperclass;
import javax.persistence.PrePersist;
import javax.persistence.PreUpdate;
import javax.persistence.Temporal;
import javax.persistence.TemporalType;

@MappedSuperclass
public abstract class AbstractTimestampEntity {

    @Temporal(TemporalType.TIMESTAMP)
    @Column(name = "created", nullable = false)
    private Date created;

    @Temporal(TemporalType.TIMESTAMP)
    @Column(name = "updated", nullable = false)
    private Date updated;

    @PrePersist
    protected void onCreate() {
    updated = created = new Date();
    }

    @PreUpdate
    protected void onUpdate() {
    updated = new Date();
    }
}
```

由于项目中使用的是Hibernate而没有用JPA接口，所以@PreUpdate这些方法并没有被调用到。之前的项目使用了JPA，用这种方法是可以的。


在实体类上使用JPA的@PrePersist等Annotation（失败）
=========================================================




CreatedDate