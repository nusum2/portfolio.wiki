## 🛠 Product  

### 1. 상품 목록
- 상품 카테고리를 클릭하면 해당 카테고리에 포함된 상품들의 목록을 보여줌
- 구매하기 버튼을 누르면 바로 구매 페이지로 이동
- 장바구니 버튼을 누르면 수량을 정할 수 있는 모달창을 띄움
- 구매하기 버튼을 누르면 입력한 수량 데이터와 함께 구매 페이지로 이동
- 장바구니 버튼을 누르면 입력한 수량을 장바구니에 등록 후 장바구니 페이지로 이동할 것인지 물어보는 알림창 띄움
- 상품 이름이나 사진을 클릭하면 상품 상세 페이지로 이동
- 구매, 장바구니는 로그인 시 사용 가능

### 💻 Code
<details><summary>ProductController.java
</summary>

```java
@Slf4j
@RequestMapping("/product/*")
@RequiredArgsConstructor
@Controller
public class ProductController {
	
	private final ProductService productService;
	
	//상품이미지 업로드 경로
	@Value("${file.product.image.dir}")
	private String uploadPath;
	
	
	//CKeditor 파일업로드 경로
	@Value("${file.ckdir}")
	private String uploadCKPath;

        @GetMapping("/pro_list")
	public void pro_list(@ModelAttribute("cate_code") int cate_code, @ModelAttribute("cate_name") String cate_name, Criteria cri, Model model) throws Exception {
		
		cri.setAmount(5);
		
		log.info("2차 카테고리 코드" + cate_code);
		log.info("2차 카테고리 이름" + cate_name);
		
		List<ProductVO> pro_list = productService.pro_list(cate_code, cri);
		//슬래시 변환
		pro_list.forEach(vo -> {
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
		});
		
		int totalCount = productService.getCountProductByCategory(cate_code);
		//페이징
		model.addAttribute("pro_list", pro_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
	}

        //상품정보
	@GetMapping("pro_info_2")
	public void pro_info_2(int pro_num, Model model) throws Exception {
		
		log.info("상품코드 : " + pro_num);
		
		//db연동
		ProductVO vo = productService.pro_info(pro_num);
		vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
		
		model.addAttribute("product", vo);
		
	}
}
```
</details>
<details><summary>ProductMapper.java
</summary>

```java
public interface ProductMapper {

        //상품 목록
	List<ProductVO> pro_list(@Param("cate_code") int cate_code, @Param("cri") Criteria cri);
	//카운트+카테고리
	int getCountProductByCategory(int cate_code);
	//상품정보
	ProductVO pro_info(int pro_num);
	//상품 상세정보
	ProductVO pro_detail(int pro_num);
}
```
</details>
<details><summary>ProductService.java
</summary>

```java
@RequiredArgsConstructor
@Slf4j
@Service
public class ProductService {

        private final ProductMapper productMapper;
	
	public List<ProductVO> pro_list(int cate_code, Criteria cri) {
		
		return productMapper.pro_list(cate_code, cri);
	}
	
	public int getCountProductByCategory(int cate_code) {
		
		return productMapper.getCountProductByCategory(cate_code);
	}
	
	public ProductVO pro_info(int pro_num) {
		
		return productMapper.pro_info(pro_num);
	}
}
```
</details>

<details><summary>ProductMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.product.ProductMapper">
<select id="pro_list" parameterType="map" resultType="ProductVO">
select pro_num, cate_code, pro_name, pro_price, pro_discount, pro_disprice, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate
from(
select
@rownum:=@rownum + 1 as rn, pro_num, cate_code, pro_name, pro_price, pro_discount, pro_disprice, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate
from product_t, (select @rownum:=0) r order by pro_num desc) list
where cate_code = #{cate_code}
limit #{cri.amount} offset #{cri.startList}		    
</select>

<select id="getCountProductByCategory" parameterType="int" resultType="int">
select count(*)
from product_t
where cate_code = #{cate_code}
</select>

<select id="pro_info" parameterType="int" resultType="ProductVO">
select pro_num, cate_code, pro_name, pro_price, pro_discount, pro_disprice, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate
from product_t
where pro_num = #{pro_num}
</select>
</mapper>
```
</details>
<details><summary>pro_list.html script
</summary>

```js
<script src="https://code.jquery.com/ui/1.13.3/jquery-ui.js"></script>
	<script th:inline="javascript">
			var loginStatus = /*[[${session.login_status}]]*/;
			var kakaoStatus = /*[[${session.kakao_status}]]*/;
			var naverStatus = /*[[${session.naver_status}]]*/;
		$(document).ready(function(){
			let actionForm = $("#actionForm");

      //페이지 번호 클릭시 이전 1 2 3 4 5 다음 actionForm을 사용
	  $(".movepage").on("click", function(e){
		e.preventDefault(); //a태그의 href기능 제거
		//주소변경
		actionForm.attr("action", "/product/pro_list");
		//1)클릭한 페이지번호 작업
		actionForm.find("input[name='pageNum']").val($(this).attr("href"));

		actionForm.submit();
	  });

		//modal 2
		$("button[name='btn_cart_add']").on("click", function() {

			if(loginStatus == null && kakaoStatus == null && naverStatus == null) {
				alert("로그인 후 이용해주세요.");
				return false;
			}else{
				$('#order_process_popup_2').modal('show');

				let pro_num = $(this).data("pro_num");

				console.log("상품코드", pro_num);

				$("#popup_info").load("/product/pro_info_2?pro_num=" + pro_num);
			}
		});
		
		//구매하기
		$("button[name='btn_direct_order']").on("click", function(){

			if(loginStatus == null && kakaoStatus == null && naverStatus == null) {
				alert("로그인 후 이용해주세요.");
				return false;
			}else{
				let pro_num = $(this).data("pro_num");
				let cart_amount = $("#btn_direct_amount").val();
				let url = `/order/orderinfo?pro_num=${pro_num}&cart_amount=${cart_amount}`;
				
				location.href = url;
			}			
		});

		//modal 구매하기
		$("#order_process_popup_2").on("click", "button#btn_direct_buy", function(){

			if(loginStatus == null && kakaoStatus == null && naverStatus == null) {
				alert("로그인 후 이용해주세요.");
				return false;
			}else{
				let pro_num = $(this).data("pro_num");
				let cart_amount = $("#btn_cart_amount").val();
				let url = `/order/orderinfo?pro_num=${pro_num}&cart_amount=${cart_amount}`;
				
				location.href = url;
			}				
		});

		//장바구니 추가 modal2 pro_info_2.html id="btn_cart_add"
		$("#order_process_popup_2").on("click", "button#btn_cart_add" ,function() {
			
			if(loginStatus == null && kakaoStatus == null && naverStatus == null) {
				alert("로그인 후 이용해주세요.");
				return false;
			}else{
				let pro_num = $(this).data("pro_num");
				let cart_amount = $("#btn_cart_amount").val();

				$.ajax({
				url : '/cart/cart_add',
				type : 'get',
				data : {pro_num : pro_num, cart_amount : cart_amount}, //변수 : 값
				dataType : "text",
				success : function(result) {
					if(result == 'success') {
						alert("장바구니에 등록되었습니다.");
						if(confirm("장바구니로 이동하시겠습니까?")) {
							location.href = "/cart/cart_list";
						}
						$('#order_process_popup_2').modal('hide');
					}
				},
				beforeSend : function(xhr) {
					xhr.setRequestHeader("AJAX", "true");
				},
				error : function(xhr, status, error) {
					console.log(xhr);
					location.href = "/user/login";
				}
			});
			}			
		});
			
});

	</script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/51dc6ba5-4528-423f-a201-c058cd1de848" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/dc4369c7-0df3-48db-96a9-ccd604ee5794" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/3500357a-4a58-4043-ad9f-d84db62bd875" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/3ad38e6e-6811-4755-bdd7-78dafd8a3e4c" width="70%" height="60%"></p>
</details>
