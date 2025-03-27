## 🛠 Cart  

### 1. 제목
- 내용1
- 내용2

### 💻 Code
<details><summary>CartController.java
</summary>

```java
@RequestMapping("/cart/*")
@RequiredArgsConstructor
@Slf4j
@Controller
public class CartController {
	
	private final CartService cartService;
	
	//상품이미지 업로드 경로
	@Value("${file.product.image.dir}")
	private String uploadPath;	
        
        
}
```
</details>
<details><summary>CartMapper.java
</summary>

```java
public interface CartMapper {
        

}
```
</details>
<details><summary>CartService.java
</summary>

```java
@Slf4j
@RequiredArgsConstructor
@Service
public class CartService {
	
	private final CartMapper cartMapper;
        
        
}
```
</details>
<details><summary>CartMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.cart.CartMapper">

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