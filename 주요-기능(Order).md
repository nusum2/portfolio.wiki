## 🛠 Order  

### 1. 구매(주문정보) 페이지
- 장바구니 목록에 있던 상품들을 전부 불러와서 보여줌
- 주문정보 입력란에 입력한 정보들은 주문정보 테이블에 저장
- 주문정보 입력란에 주소찾기 API 적용
- 주문자와 동일 부분 체크시 특이사항란을 제외한 칸에 현재 로그인한 사용자의 정보들을 불러옴(sns 로그인 유저는 사용불가)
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
        
        //주문정보
	@GetMapping("/orderinfo")
	public String orderinfo(@RequestParam(value = "type", defaultValue = "direct") String type, CartVO vo, Model model, HttpSession session) throws Exception {
		
		if(!type.equals("cartorder")) {
			//장바구니 저장
			cartService.cart_add(vo);
		}
		//일반회원 로그인시
		if(session.getAttribute("login_status") != null) {
		//로그인
		String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
		vo.setU_id(u_id);
		//주문내역
		List<CartProductVO> cart_list = cartService.cart_list(u_id);
		//장바구니 주문가격 총합계
		int total_price = 0;
		cart_list.forEach(d_vo -> {
			d_vo.setPro_up_folder(d_vo.getPro_up_folder().replace("\\", "/"));
			//total_price += (d_vo.getCart_amount() * d_vo.getPro_price());
		});
		for(int i=0; i<cart_list.size(); i++) {
			total_price += (cart_list.get(i).getPro_disprice() * cart_list.get(i).getCart_amount());
		}
		
		model.addAttribute("cart_list", cart_list);
		model.addAttribute("total_price", total_price);
		
		//카카오 로그인시
		}else if(session.getAttribute("kakao_status") != null) {
			//카카오 로그인
			String kakao_id = ((KakaoUserInfo) session.getAttribute("kakao_status")).getNickname();
			vo.setKakao_id(kakao_id);
			//주문내역
			List<CartProductVO> cart_list = cartService.cart_list_kakao(kakao_id);
			//장바구니 주문가격 총합계
			int total_price = 0;
			cart_list.forEach(d_vo -> {
				d_vo.setPro_up_folder(d_vo.getPro_up_folder().replace("\\", "/"));
				//total_price += (d_vo.getCart_amount() * d_vo.getPro_price());
			});
			for(int i=0; i<cart_list.size(); i++) {
				total_price += (cart_list.get(i).getPro_disprice() * cart_list.get(i).getCart_amount());
			}
			
			model.addAttribute("cart_list", cart_list);
			model.addAttribute("total_price", total_price);
		
		//네이버 로그인시
		}else if(session.getAttribute("naver_status") != null) {
			//네이버 로그인
			String naver_id = ((Response) session.getAttribute("naver_status")).getName();
			vo.setNaver_id(naver_id);
			//주문내역
			List<CartProductVO> cart_list = cartService.cart_list_naver(naver_id);
			//장바구니 주문가격 총합계
			int total_price = 0;
			cart_list.forEach(d_vo -> {
				d_vo.setPro_up_folder(d_vo.getPro_up_folder().replace("\\", "/"));
				//total_price += (d_vo.getCart_amount() * d_vo.getPro_price());
			});
			for(int i=0; i<cart_list.size(); i++) {
				total_price += (cart_list.get(i).getPro_disprice() * cart_list.get(i).getCart_amount());
			}
			
			model.addAttribute("cart_list", cart_list);
			model.addAttribute("total_price", total_price);
		}
			
		return "order/orderinfo";
	}

        //주문자와 동일
	@GetMapping("/ordersame")
	public ResponseEntity<UserVO> ordersame(HttpSession session) throws Exception {
		ResponseEntity<UserVO> entity = null;
		
		String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
		
		//회원정보 받아오기
		entity = new ResponseEntity<UserVO>(userService.login(u_id), HttpStatus.OK);
			
		return entity;
	}

        //무통장입금
	@PostMapping("/ordersave")
	public String ordersave(OrderVO vo, String pay_nobank, String pay_nobank_user, HttpSession session) throws Exception {
		
		//무통장 입금 로그
		log.info("주문정보: " + vo);
		log.info("입금은행: " + pay_nobank);
		log.info(("예금주:" + pay_nobank_user));

		//일반회원 로그인시
		if(session.getAttribute("login_status") != null) {
			String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
			vo.setU_id(u_id);
			//결제정보
			String payinfo = pay_nobank + "/" + pay_nobank_user;
			orderService.order_process(vo, u_id, "무통장입금", "미납", payinfo);
		//카카오 로그인시	
		}else if(session.getAttribute("kakao_status") != null) {
			String kakao_id = ((KakaoUserInfo) session.getAttribute("kakao_status")).getNickname();
			vo.setKakao_id(kakao_id);
			//결제정보
			String payinfo = pay_nobank + "/" + pay_nobank_user;
			orderService.order_process_kakao(vo, kakao_id, "무통장입금", "미납", payinfo);
		//네이버 로그인시
		}else if(session.getAttribute("naver_status") != null) {
			String naver_id = ((Response) session.getAttribute("naver_status")).getName();
			vo.setNaver_id(naver_id);
			//결제정보
			String payinfo = pay_nobank + "/" + pay_nobank_user;
			orderService.order_process_naver(vo, naver_id, "무통장입금", "미납", payinfo);
		}
		
		
		return "redirect:/order/ordercomplete";
	}
}
```
</details>
<details><summary>OrderMapper.java
</summary>

```java
public interface OrderMapper {        

        //주문내역에 저장
	void order_insert(OrderVO vo);
	
	//장바구니 테이블을 기반으로 주문상세 테이블에 데이터를 저장
	void orderDetail_insert(@Param("ord_code") Long ord_code, @Param("u_id") String u_id);
	
	//카카오 유저 주문상세 테이블
	void orderDetail_insert_kakao(@Param("ord_code") Long ord_code, @Param("kakao_id") String kakao_id);
	
	//네이버 유저 주문상세 테이블
	void orderDetail_insert_naver(@Param("ord_code") Long ord_code, @Param("naver_id") String naver_id);

        //주문자정보
	OrderHistoryVO order_info(Long ord_code);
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
        
        @Transactional
	public void order_process(OrderVO vo, String u_id, String paymethod, String p_status, String payinfo) {
		
		//주문테이블 insert
		vo.setU_id(u_id);
		orderMapper.order_insert(vo);
		//주문상세테이블 insert
		orderMapper.orderDetail_insert(vo.getOrd_code(), u_id);
		//결제테이블 insert
		PayInfoVO p_vo = PayInfoVO.builder()
				.ord_code(vo.getOrd_code())
				.u_id(u_id)
				.paymethod(paymethod)
				.p_disprice(vo.getOrd_price())
				.p_status(p_status)
				.payinfo(payinfo)
				.build();
		
		payInfoMapper.payInfo_insert(p_vo);
		//장바구니테이블 delete
		cartMapper.cart_empty(u_id);
		
		
	}
	
	@Transactional
	public void order_process_kakao(OrderVO vo, String kakao_id, String paymethod, String p_status, String payinfo) {
		
		//주문테이블 insert
		vo.setU_id(kakao_id);
		orderMapper.order_insert(vo);
		//주문상세테이블 insert
		orderMapper.orderDetail_insert_kakao(vo.getOrd_code(), kakao_id);
		//결제테이블 insert
		PayInfoVO p_vo = PayInfoVO.builder()
				.ord_code(vo.getOrd_code())
				.u_id(kakao_id)
				.paymethod(paymethod)
				.p_disprice(vo.getOrd_price())
				.p_status(p_status)
				.payinfo(payinfo)
				.build();
		
		payInfoMapper.payInfo_insert_kakao(p_vo);
		//장바구니테이블 delete
		cartMapper.cart_empty(kakao_id);
		
	}
	
	@Transactional
	public void order_process_naver(OrderVO vo, String naver_id, String paymethod, String p_status, String payinfo) {
		
		//주문테이블 insert
		vo.setU_id(naver_id);
		orderMapper.order_insert(vo);
		//주문상세테이블 insert
		orderMapper.orderDetail_insert_naver(vo.getOrd_code(), naver_id);
		//결제테이블 insert
		PayInfoVO p_vo = PayInfoVO.builder()
				.ord_code(vo.getOrd_code())
				.u_id(naver_id)
				.paymethod(paymethod)
				.p_disprice(vo.getOrd_price())
				.p_status(p_status)
				.payinfo(payinfo)
				.build();
		
		payInfoMapper.payInfo_insert_naver(p_vo);
		//장바구니테이블 delete
		cartMapper.cart_empty(naver_id);
		
	}
}
```
</details>
<details><summary>OrderMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.order.OrderMapper">
<insert id="order_insert" parameterType="OrderVO">
insert into order_t (ord_code, u_id, kakao_id, naver_id, ord_name, ord_zip_code, ord_addr, ord_deaddr, ord_phone, ord_price, ord_desc)
values(#{ord_code}, #{u_id}, #{kakao_id}, #{naver_id}, #{ord_name}, #{ord_zip_code}, #{ord_addr}, #{ord_deaddr}, #{ord_phone}, #{ord_price}, #{ord_desc})
<selectKey keyProperty="ord_code" resultType="Long" order="AFTER">
select last_insert_id()
</selectKey>
</insert>

<insert id="orderDetail_insert" parameterType="map">
insert into ordt_t(ord_code, pro_num, dt_amount, dt_price)
select #{ord_code}, p.pro_num, c.cart_amount, p.pro_disprice
from cart_t c
inner join product_t p
on c.pro_num = p.pro_num
where c.u_id = #{u_id}
</insert>

<insert id="orderDetail_insert_kakao" parameterType="map">
insert into ordt_t(ord_code, pro_num, dt_amount, dt_price)
select #{ord_code}, p.pro_num, c.cart_amount, p.pro_disprice
from cart_t c
inner join product_t p
on c.pro_num = p.pro_num
where c.kakao_id = #{kakao_id}
</insert>

<insert id="orderDetail_insert_naver" parameterType="map">
insert into ordt_t(ord_code, pro_num, dt_amount, dt_price)
select #{ord_code}, p.pro_num, c.cart_amount, p.pro_disprice
from cart_t c
inner join product_t p
on c.pro_num = p.pro_num
where c.naver_id = #{naver_id}
</insert>

<select id="order_info" parameterType="Long" resultType="OrderHistoryVO">
select ord_code, u_id, kakao_id, naver_id, ord_name, ord_zip_code, ord_addr, ord_deaddr, ord_phone, ord_price, ord_regdate, ord_desc
from order_t
where ord_code = #{ord_code}
</select>
</mapper>
```
</details>
<details><summary>PayInfoMapper.java
</summary>

```java
public interface PayInfoMapper {        

        //결제내용 저장
	void payInfo_insert(PayInfoVO vo);
	//카카오 로그인 결제내용 저장
	void payInfo_insert_kakao(PayInfoVO vo);
	//네이버 로그인 결제내용 저장
	void payInfo_insert_naver(PayInfoVO vo);
	//결제내용
	PayInfoVO ord_pay_info(Long ord_code);	
	//결제테이블 총금액변경
	void pay_tot_price_change(Long ord_code);
}
```
</details>
<details><summary>PayInfoService.java
</summary>

```java
@Slf4j
@RequiredArgsConstructor
@Service
public class PayInfoService {
	
	private final PayInfoMapper payInfoMapper;
	
	public PayInfoVO ord_pay_info(Long ord_code) {
		
		return payInfoMapper.ord_pay_info(ord_code);
		
	}
        
        
}
```
</details>
<details><summary>PayInfoMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.payinfo.PayInfoMapper">
<insert id="payInfo_insert" parameterType="PayInfoVO">
insert into payinfo(p_id, ord_code, u_id, paymethod, payinfo, p_disprice, p_status)
values(null, #{ord_code}, #{u_id}, #{paymethod}, #{payinfo}, #{p_disprice}, #{p_status})
</insert>

<insert id="payInfo_insert_kakao" parameterType="PayInfoVO">
insert into payinfo(p_id, ord_code, kakao_id, paymethod, payinfo, p_disprice, p_status)
values(null, #{ord_code}, #{kakao_id}, #{paymethod}, #{payinfo}, #{p_disprice}, #{p_status})
</insert>

<insert id="payInfo_insert_naver" parameterType="PayInfoVO">
insert into payinfo(p_id, ord_code, naver_id, paymethod, payinfo, p_disprice, p_status)
values(null, #{ord_code}, #{naver_id}, #{paymethod}, #{payinfo}, #{p_disprice}, #{p_status})
</insert>

<select id="ord_pay_info" parameterType="Long" resultType="PayInfoVO">
select p_id, ord_code, u_id, paymethod, p_disprice, p_status, payinfo, p_date
from payinfo
where ord_code = #{ord_code}
</select>

<update id="pay_tot_price_change" parameterType="Long">
update payinfo
set p_price = (
				select sum(dt_amount * dt_price) from ordt_t where ord_code = #{ord_code}
                )
where ord_code = #{ord_code}
</update>

</mapper>
```
</details>

<details><summary>orderinfo.html script
</summary>

```js
<script>
$(document).ready(function(){

    //결제방법선택
    $("input[name='paymethod']").on("click", function(){
        let paymethod = $("input[name='paymethod']:checked").val();

        if(paymethod == "nobank") {
            $("#nobank_info").show();
        }else if(paymethod == "kakaopay"){
            $("#nobank_info").hide();
        }
    });

    //주문자와 동일
    $("input#ordersame").on("click", function(){
        if($("input#ordersame").is(":checked")) {

            $.ajax({
                url : '/order/ordersame',
                type : 'get',
                dataType : 'json',
                success : function(result) {
                    $("input#ord_name").val(result.u_name);
                    $("input#ord_phone").val(result.u_phone);
                    $("input#sample2_postcode").val(result.u_zipcode);
                    $("input#sample2_address").val(result.u_addr);
                    $("input#sample2_detailAddress").val(result.u_deaddr);
                }
            });
            
        }else{
            $("input#ord_name").val("");
            $("input#ord_phone").val("");
            $("input#sample2_postcode").val("");
            $("input#sample2_address").val("");
            $("input#sample2_detailAddress").val("");
        }
    });

    //주문결제하기
    $("button#btn_order_payment").on("click", function(){

        let paymethod = $("input[name='paymethod']:checked").val();
        console.log("paymethod", paymethod);
        
        //무통장입금
        if(paymethod == "nobank") {
            let orderForm = $("#orderForm");
            orderForm.submit();

        //카카오페이
        }else if(paymethod == "kakaopay") {
            $.ajax({
            url : '/kakao/kakaoPay',
            type : 'get',
            data : {ord_name : $("#ord_name").val(), ord_zip_code : $("#sample2_postcode").val(), ord_addr : $("#sample2_address").val(), ord_deaddr : $("#sample2_detailAddress").val(), ord_phone : $("#ord_phone").val(), ord_price : $("#ord_price").val(), ord_desc : $("#ord_desc").val()},
            dataType : 'json',
            success : function(response) {
                console.log("응답: " + response);

                alert(response.next_redirect_pc_url);
                location.href = response.next_redirect_pc_url; //결제QR코드 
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

<p><img src="https://github.com/user-attachments/assets/5814af93-6068-4666-b02f-9d26c04a702f" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/64cb7d1b-0557-4643-b0bb-6e625f348921" width="70%" height="60%"></p>
</details>

### 2. 카카오페이 결제
- 주문정보 페이지에서 카카오페이 체크후 결제버튼 클릭시 진행
- 결제 확인, 취소, 실패시 화면에 출력
- 결제 확인시 주문완료 페이지로 이동, 취소, 실패시 장바구니 목록으로 이동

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

