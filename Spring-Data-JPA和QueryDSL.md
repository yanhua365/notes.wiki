## 先用QueryDSL封装条件表达式 

```java
 public static BooleanExpression hasBirthday() {
    LocalDate today = new LocalDate();
    return QCustomer.customer.birthday.eq(today);
 }
 public static BooleanExpression isLongTermCustomer() {
    LocalDate today = new LocalDate();
    return QCustomer.customer.createdAt.lt(today.minusYears(2));
 }
```


## 用Spring Data JPA来查询

```java
 Predicate shouldRecieveGiftToday = hasBirthday()
                                    .and(isLongTermCustomer());

 List<Customer > customers = customerRepository
                                .findAll(shouldRecieveGiftToday));
```

> Repository需要实现QueryDslPredicateExecutor 接口即可。

## 封装到基类里更好读

```java
public class CustomerRepositoryImpl
 extends QueryDslRepositorySupport
 implements CustomerRepositoryCustom {

 public Iterable<Customer> findAllLongtermCustomersWithBirthday() {
  QCustomer customer = QCustomer.customer;
  return from(customer)
   .where(hasBirthday().and(isLongTermCustomer()))
   .list(customer);
 }
}
```

参考： https://blog.42.nl/articles/spring-data-jpa-with-querydsl-repositories-made-easy/