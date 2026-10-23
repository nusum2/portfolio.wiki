## 🛠 Product  

### 1. 제목
- 내용1
- 내용2

### 💻 Code
<details><summary>AdminProductController.java
</summary>

```java
@RequestMapping("/admin/Product/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class AdminProductController {
	
	private final AdminProductService adminProductService;
	private final AdminCategoryService adminCategoryService;
	
        //상품 이미지 업로드
	@Value("${file.product.image.dir}")
	private String uploadPath;

	//ckeditor 업로드 경로
	@Value("${file.ckdir}")
	private String uploadCKPath;

        	
}
```
</details>
<details><summary>AdminProductMapper.java
</summary>

```java
public interface AdminProductMapper {
	
	
}
```
</details>
<details><summary>AdminProductService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AdminProductService {
	
	private final AdminProductMapper adminProductMapper;
	
	
}
```
</details>
<details><summary>AdminProductMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.product.AdminProductMapper">
<!--  테이블의 컬럼명과 VO, DTO 클래스의 필드명이 다를때 사용한다. 현재는 컬럼명과필드명이 같은상태입니다. -->
<resultMap type="ProductVO" id="productMap">
<id property="pro_num" column="pro_num"/>
	<result property="cate_code" column="cate_code"/>
	<result property="pro_name" column="pro_name"/>
	<result property="pro_price" column="pro_price"/>
	<result property="pro_discount" column="pro_discount"/>
	<result property="pro_publisher" column="pro_publisher"/>
	<result property="pro_content" column="pro_content"/>
	<result property="pro_up_folder" column="pro_up_folder"/>
	<result property="pro_img" column="pro_img"/>
	<result property="pro_amount" column="pro_amount"/>
	<result property="pro_buy" column="pro_buy"/>
	<result property="pro_date" column="pro_date"/>
	<result property="pro_updatedate" column="pro_updatedate"/>
	<result property="pro_publtell" column="pro_publtell"/>
	<result property="pro_publemail" column="pro_publemail"/>
</resultMap>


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

<p><img src="" width="80%" height="80%"></p>
</details>
