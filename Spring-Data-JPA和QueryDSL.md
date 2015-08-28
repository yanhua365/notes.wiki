## 先用QueryDSL封装条件表达式 

```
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
 Predicate shouldRecieveGiftToday = hasBirthday().and(isLongTermCustomer());
 List<Customer > customers = customerRepository.findAll(shouldRecieveGiftToday));
```