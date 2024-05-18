## 💥 문제 원인
MSA 개발 경험의 부재때문에 모든 엔티티에 연관관계를 맺어놓아서, 도메인을 분리하는데서 문제가 생겼다. 

```java
@Getter @Builder
@AllArgsConstructor
@NoArgsConstructor
@Table(name = "order_item")
@Entity(name = "order_item")
public class OrderItem extends BaseTimeEntity {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "order_item_id")
    private Long orderItemId;

    @Column(name = "order_price")
    private int orderPrice;

    @Column(name = "count")
    private int count;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "item_id")
    private Item item;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;
    
   // 중략...
}
```

## 🛠 해결

모든 연관관계를 ORM과 Auditing을 벗겨내서 도메인간의 coupling을 줄였다.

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
