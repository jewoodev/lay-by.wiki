## 💥 문제 원인
MSA 개발 경험의 부재때문에 모든 엔티티에 연관관계를 맺어놓아서, 도메인을 분리하는데서 문제가 생겼다. 

```java
@Getter
@AllArgsConstructor
@NoArgsConstructor
@Table(name = "item")
@Entity(name = "item")
public class Item extends BaseTimeEntity {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "item_id")
    private Long itemId;

    @Column(name = "item_name")
    private String itemName;

    @Column(name = "price")
    private int price;

    @Column(name = "details")
    private String details;

    @Column(name = "stock_quantity")
    private int stockQuantity;
    
   // 중략...
}
```

## 🛠 해결

JPA로 관리하는 모든 연관관계와 Auditing을 벗겨내서 도메인간의 coupling을 줄였다. 

```java
@Getter @Builder
@AllArgsConstructor
@NoArgsConstructor
@Table(name = "item")
@Entity(name = "item")
public class Item {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "item_id")
    private Long itemId;

    @Column(name = "item_name")
    private String itemName;

    @Column(name = "price")
    private int price;

    @Column(name = "details")
    private String details;

    @Column(name = "stock_quantity")
    private int stockQuantity;

    @Column(name = "created_date")
    private LocalDateTime createdDate;

    @Column(name = "modified_date")
    private LocalDateTime modifiedDate;
  
    // 중략...

}
```

## 🧐 배운 점

이번에 만나게 된 트러블에서 내가 JPA에 깊게 의존하는 개발 방식을 사용하고 있음을 알게 되었고 이러한 방식의 단점과 ORM을 어떤 식으로 활용하는 것이 Best practice인지 생각해볼 수 있었다. 