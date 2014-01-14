本小节记录集合缓存的配置。

开始尝试了双向一对多的集合配置，以失败告终。经过分析，领域对象更接近聚合关系，所以使用ElementCollection来描述。

# 值对象

```
@Embeddable
@org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class UpdateFile implements Serializable{

    private static final long serialVersionUID = -6680366496469190838L;

    @Column(nullable = false,length = 255)
    @NotEmpty
    @Length(max = 255)
    private String url;
}
```

> 注意，值对象没有id字段

# 聚合

在主对象里：

···
@ElementCollection
@CollectionTable(name = "T_ESS_UPDATE_CONFIG_FILE", joinColumns = @JoinColumn(name = "CONFIG_ID"))
@OrderColumn
@org.hibernate.annotations.Cache(usage=CacheConcurrencyStrategy.READ_WRITE)
private List<UpdateFile> files = new ArrayList<UpdateFile>();
···

# 缓存
可以看到上面已经配置了集合缓存，但实际上还是每次要通过sql去查T_ESS_UPDATE_CONFIG_FILE这个表。