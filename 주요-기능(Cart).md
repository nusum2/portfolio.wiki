## 🛠 Cart  

### 1. 장바구니 목록
- 상품 페이지에서 장바구니에 저장한 상품들의 목록을 보여줌
- 수량 탭의 숫자를 조절하고 수량 변경 버튼을 클릭하면 장바구니에 저장한 상품의 수량을 변경함
- 장바구니 비우기 버튼을 클릭하면 장바구니 목록에 있는 모든 상품을 삭제함
- 쇼핑 계속하기 버튼을 클릭하면 메인 페이지로 이동함
- 주문하기 버튼을 클릭하면 구매 페이지로 이동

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
        
        //장바구니 추가
	@GetMapping("/cart_add")
	public ResponseEntity<String> cart_add(CartVO vo, HttpSession session) throws Exception {
		
		if(session.getAttribute("login_status") != null) {
			String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
			vo.setU_id(u_id);	
		}else if(session.getAttribute("kakao_status") != null) {
			String kakao_id = ((KakaoUserInfo) session.getAttribute("kakao_status")).getNickname();
			vo.setKakao_id(kakao_id);
		}else if(session.getAttribute("naver_status") != null) {
			String naver_id = ((NaverResponse) session.getAttribute("naver_status")).getResponse().getName();
			vo.setNaver_id(naver_id);
		}
		
		ResponseEntity<String> entity = null;
		cartService.cart_add(vo);
		
		entity = new ResponseEntity<String>("success", HttpStatus.OK);
		
		return entity;
	}
	
	//장바구니 목록
	@GetMapping("/cart_list")
	public void cart_list(HttpSession session, Model model) throws Exception {
		
		if(session.getAttribute("login_status") != null) {
			String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
			
			List<CartProductVO> cart_list = cartService.cart_list(u_id);
			cart_list.forEach(vo -> vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/")));
			
			model.addAttribute("cart_list", cart_list);
		}else if(session.getAttribute("kakao_status") != null) {
			String kakao_id = ((KakaoUserInfo) session.getAttribute("kakao_status")).getNickname();
			log.info("카카오 아이디 : " + kakao_id);
			
			List<CartProductVO> cart_list = cartService.cart_list_kakao(kakao_id);
			cart_list.forEach(vo -> vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/")));
			
			model.addAttribute("cart_list", cart_list);
		}else if(session.getAttribute("naver_status") != null) {
			String naver_id = ((NaverResponse) session.getAttribute("naver_status")).getResponse().getName();
			log.info("네이버 아이디 : " + naver_id);
			
			List<CartProductVO> cart_list = cartService.cart_list_naver(naver_id);
			cart_list.forEach(vo -> vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/")));
			
			model.addAttribute("cart_list", cart_list);
		}
	}
	
	@GetMapping("/image_display")
	public ResponseEntity<byte[]> image_display(String dateFolderName, String fileName) throws Exception {
		
		return FileManagerUtils.getFile(uploadPath + dateFolderName, fileName);
	}
	
	//장바구니 삭제
	@GetMapping("/cart_del")
	public String cart_del(Long cart_code) throws Exception {
		
		cartService.cart_del(cart_code);
		
		return "redirect:/cart/cart_list";
	}
	
	//장바구니 수량변경
	@GetMapping("/cart_change")
	public String cart_change(@Param("cart_code") Long cart_code,@Param("cart_amount") int cart_amount) throws Exception {
		
		log.info("장바구니 코드 : " + cart_code);
		log.info("장바구니 수량 : " + cart_amount);
		
		cartService.cart_change(cart_code, cart_amount);
		
		return "redirect:/cart/cart_list";
	}
	
	//장바구니 비우기
	@GetMapping("/cart_empty")
	public String cart_empty(HttpSession session) throws Exception {
		
		//일반회원 로그인시
		if(session.getAttribute("login_status") != null) {
			String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
			cartService.cart_empty(u_id);
		//카카오 로그인시	
		}else if(session.getAttribute("kakao_status") != null) {
			String kakao_id = ((KakaoUserInfo) session.getAttribute("kakao_status")).getNickname();
			cartService.cart_empty_kakao(kakao_id);
		//네이버 로그인시	
		}else if(session.getAttribute("naver_status") != null) {
			String naver_id = ((NaverResponse) session.getAttribute("naver_status")).getResponse().getName();
			cartService.cart_empty_naver(naver_id);
		}
		
		
		return "redirect:/cart/cart_list";
	}
}
```
</details>
<details><summary>CartMapper.java
</summary>

```java
public interface CartMapper {

        void cart_add(CartVO vo);
	
	List<CartProductVO> cart_list(String u_id);
	
	void cart_del(Long cart_code);
	
	void cart_change(@Param("cart_code") Long cart_code,@Param("cart_amount") int cart_amount);
	
	void cart_empty(String u_id);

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
        
        public void cart_add(CartVO vo) {
		cartMapper.cart_add(vo);
	}
	
	public void cart_del(Long cart_code) {
		cartMapper.cart_del(cart_code);
	}
	
	public void cart_change(@Param("cart_code") Long cart_code,@Param("cart_amount") int cart_amount) {
		cartMapper.cart_change(cart_code, cart_amount);
	}
	
	public List<CartProductVO> cart_list(String u_id) {
		return cartMapper.cart_list(u_id);
	}
	
	public void cart_empty(String u_id) {
		cartMapper.cart_empty(u_id);
	}
        
}
```
</details>
<details><summary>CartMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.cart.CartMapper">
<insert id="cart_add" parameterType="CartVO">
insert into cart_t (cart_code, pro_num, u_id, cart_amount)
values (null, #{pro_num}, #{u_id}, #{cart_amount})
ON DUPLICATE KEY UPDATE
pro_num = #{pro_num}, u_id = #{u_id}, cart_amount = #{cart_amount}
</insert>

<select id="cart_list" parameterType="String" resultType="CartProductVO">
select c.u_id, p.pro_up_folder, p.pro_img, p.pro_disprice, p.pro_name, c.cart_code, p.pro_num, c.cart_amount
from cart_t c
inner join product_t p
on c.pro_num = p.pro_num
where c.u_id = #{u_id}
</select>


<delete id="cart_del" parameterType="Long">
delete from cart_t
where cart_code = #{cart_code}
</delete>

<update id="cart_change" parameterType="map">
update cart_t
set cart_amount = #{cart_amount}
where cart_code = #{cart_code}
</update>

<delete id="cart_empty" parameterType="String">
delete from cart_t
where u_id = #{u_id}
</delete>
</mapper>
```
</details>
<details><summary>cart_list.html script
</summary>

```js
<script>
	$(document).ready(function(){
			//장바구니 삭제 name="btn_cart_code"
      $("button[name='btn_cart_code']").on("click", function(){
        if(!confirm("삭제하시겠습니까?")) return;

        location.href = "/cart/cart_del?cart_code=" + $(this).data("cart_code");
      });
      //장바구니 수량변경 name="btn_cart_amount_change"
      $("button[name='btn_cart_amount_change']").on("click", function(){
        let cart_code = $(this).data("cart_code");
        let cart_amount = $(this).parent().find("input[name='cart_amount']").val();

        location.href = `/cart/cart_change?cart_code=${cart_code}&cart_amount=${cart_amount}`;
      });

      //장바구니 비우기
      $("button#btn_cart_empty").click(function(){
        
        if(!confirm("장바구니를 비우시겠습니까?"))return;
        
        location.href = "/cart/cart_empty";

      });

      //주문하기
      $("button#btn_order").on("click", function(){
        location.href = "/order/orderinfo?type=cartorder";
      });

      //쇼핑 계속하기
      $("button#btn_shopping_continue").on("click", function(){
        location.href = "/";
      });
});
</script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/ea712edb-971f-40b2-91e6-7983312477a1" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/0cf664e2-a7f7-4610-bfd0-bdd2648cd4e5" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/97e2adbf-34b9-497e-8384-1d6f1a2e30b2" width="70%" height="60%"></p>
</details>