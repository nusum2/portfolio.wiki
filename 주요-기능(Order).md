## 🛠 Order  

### 1. 구매(주문정보) 페이지
- 장바구니 목록에 있던 상품들을 전부 불러와서 보여줌
- 주문정보 입력란에 입력한 정보들은 주문정보 테이블에 저장
- 주문정보 입력란에 주소찾기 API 적용
- 주문자와 동일 부분 체크시 특이사항란을 제외한 칸에 현재 로그인한 사용자의 정보들을 불러옴
- 결제방법에서 선택한 내용은 결제정보 테이블에 저장
- 무통장 입금 선택시 은행명과 예금주 입력 가능
- 카카오페이 선택시 카카오페이로 결제 진행

### 💻 Code
<details><summary>OrderController.java
</summary>

```java
@RequestMapping("/order/*")
@RequiredArgsConstructor
@Slf4j
@Controller
public class OrderController {
	
	private final OrderService orderService;
	private final CartService cartService;
	private final UserService userService;
	private final PayInfoService payInfoService;
	
	//1.pro_list.html 구매하기 2.pro_detail.html 구매하기 3.장바구니 구매하기
	//1,2번은 cartvo 사용 3번은 미사용, 사용시 에러 발생
	
	//상품이미지 업로드 경로
	@Value("${file.product.image.dir}")
	private String uploadPath;	
        
        
}
```
</details>
<details><summary>OrderMapper.java
</summary>

```java
public interface OrderMapper {        

        
}
```
</details>
<details><summary>OrderService.java
</summary>

```java
@Slf4j
@RequiredArgsConstructor
@Service
public class OrderService {
	
	private final OrderMapper orderMapper;
	private final PayInfoMapper payInfoMapper;
	private final CartMapper cartMapper;
        
        
}
```
</details>
<details><summary>OrderMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.order.OrderMapper">

</mapper>
```
</details>
<details><summary>.html script
</summary>

```js

```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="" width="70%" height="60%"></p>
</details>
