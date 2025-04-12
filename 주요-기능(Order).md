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
			String naver_id = ((NaverResponse) session.getAttribute("naver_status")).getResponse().getName();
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
			String naver_id = ((NaverResponse) session.getAttribute("naver_status")).getResponse().getName();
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
<details><summary>KakaopayController.java
</summary>

```java
@RequiredArgsConstructor
@Slf4j
@RequestMapping("/kakao/*")
@Controller
public class KakaopayController {

	private final KakaopayService kakaopayService;
	private final CartService cartService;
	private final OrderService orderService;
	
	private OrderVO vo;
	private String u_id;
	private String kakao_id;
	private String naver_id;
	
	@GetMapping("/kakaoPayRequest")
	public void kakaoPayRequest() {

	}
	
	
	@ResponseBody
	@GetMapping(value =  "/kakaoPay")
	public ReadyResponse kakaoPay(OrderVO vo, HttpSession session) {
		
		//1)결제준비요청(ready)
		/*
		String partnerOrderId, String partnerUserId, String itemName, int quantity, 
    		int totalAmount, int taxFreeAmount, int vatAmount
		*/
		
		//일반회원 로그인시
		if(session.getAttribute("login_status") != null) {
			String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
			this.u_id = u_id;
			List<CartProductVO> cart_list = cartService.cart_list(u_id);
			
			String itemName = "";
			int quantity = 0;
			int totalAmount = 0;
			int taxFreeAmount = 0;
			int vatAmount = 0;
			
			for(int i=0; i<cart_list.size(); i++) {
				itemName += cart_list.get(i).getPro_name() + "/";
				quantity += cart_list.get(i).getCart_amount();
				totalAmount += cart_list.get(i).getPro_disprice() * cart_list.get(i).getCart_amount();
			}
			
			String partnerOrderId = u_id;
			String partnerUserId = u_id;
			
			
			ReadyResponse readyResponse = kakaopayService.ready(partnerOrderId, partnerUserId, itemName, quantity, 
					totalAmount, taxFreeAmount, vatAmount);
			
			log.info("응답데이터: " + readyResponse);
			this.vo = vo;
			
			return readyResponse;
		//카카오 로그인시	
		}else if(session.getAttribute("kakao_status") != null) {
			String kakao_id = ((KakaoUserInfo) session.getAttribute("kakao_status")).getNickname();
			this.u_id = kakao_id;
			List<CartProductVO> cart_list = cartService.cart_list_kakao(kakao_id);
			
			String itemName = "";
			int quantity = 0;
			int totalAmount = 0;
			int taxFreeAmount = 0;
			int vatAmount = 0;
			
			for(int i=0; i<cart_list.size(); i++) {
				itemName += cart_list.get(i).getPro_name() + "/";
				quantity += cart_list.get(i).getCart_amount();
				totalAmount += cart_list.get(i).getPro_disprice() * cart_list.get(i).getCart_amount();
			}
			
			String partnerOrderId = kakao_id;
			String partnerUserId = kakao_id;
			
			
			ReadyResponse readyResponse = kakaopayService.ready(partnerOrderId, partnerUserId, itemName, quantity, 
					totalAmount, taxFreeAmount, vatAmount);
			
			log.info("응답데이터: " + readyResponse);
			this.vo = vo;
			
			return readyResponse;
		//네이버 로그인시	
		}else if(session.getAttribute("naver_status") != null) {
			String naver_id = ((Response) session.getAttribute("naver_status")).getName();
			this.u_id = naver_id;
			List<CartProductVO> cart_list = cartService.cart_list_naver(naver_id);
			
			String itemName = "";
			int quantity = 0;
			int totalAmount = 0;
			int taxFreeAmount = 0;
			int vatAmount = 0;
			
			for(int i=0; i<cart_list.size(); i++) {
				itemName += cart_list.get(i).getPro_name() + "/";
				quantity += cart_list.get(i).getCart_amount();
				totalAmount += cart_list.get(i).getPro_disprice() * cart_list.get(i).getCart_amount();
			}
			
			String partnerOrderId = naver_id;
			String partnerUserId = naver_id;
			
			
			ReadyResponse readyResponse = kakaopayService.ready(partnerOrderId, partnerUserId, itemName, quantity, 
					totalAmount, taxFreeAmount, vatAmount);
			
			log.info("응답데이터: " + readyResponse);
			this.vo = vo;
			
			return readyResponse;
		}
		
		return null;
		
	}
	
	//성공
	@GetMapping("/approval")
	public void approval(String pg_token, HttpSession session) {
		log.info("pg_token: " + pg_token);
		
		if(session.getAttribute("login_status") != null) {
			//2)결제승인요청
			String approveResponse = kakaopayService.approve(pg_token);
			
			//주문정보저장
			
			log.info("최종결과: " + approveResponse);
			//aid값이 존재하면
			
			//트랜잭션으로 처리 : 주문테이블, 주문상세테이블, 결제테이블, 장바구니 비우기
			if(approveResponse.contains("aid")) {
				orderService.order_process(vo, u_id, "kakaopay", "완료", "kakaopay");
			}
		}else if(session.getAttribute("kakao_status") != null) {
			//2)결제승인요청
			String approveResponse = kakaopayService.approve(pg_token);
			
			//주문정보저장
			
			log.info("최종결과: " + approveResponse);
			//aid값이 존재하면
			
			//트랜잭션으로 처리 : 주문테이블, 주문상세테이블, 결제테이블, 장바구니 비우기
			if(approveResponse.contains("aid")) {
				orderService.order_process_kakao(vo, kakao_id, "kakaopay", "완료", "kakaopay");
			}
		}else if(session.getAttribute("naver_status") != null) {
			//2)결제승인요청
			String approveResponse = kakaopayService.approve(pg_token);
			
			//주문정보저장
			
			log.info("최종결과: " + approveResponse);
			//aid값이 존재하면
			
			//트랜잭션으로 처리 : 주문테이블, 주문상세테이블, 결제테이블, 장바구니 비우기
			if(approveResponse.contains("aid")) {
				orderService.order_process_kakao(vo, naver_id, "kakaopay", "완료", "kakaopay");
			}
		}
				
	}
	
	//취소
	@GetMapping("/cancel")
	public void cancel() {
		
		
	}
	
	//실패
	@GetMapping("/fail")
	public void fail() {
		
		
	}
}
```
</details>
<details><summary>KakaopayService.java
</summary>

```java
@Slf4j
@Service
public class KakaopayService {
    @Value("${kakaopay.api.secret.key}")
    private String kakaopaySecretKey;

    @Value("${cid}")
    private String cid;

    @Value("${approval}")
    private String approval;
    
    @Value("${cancel}")
    private String cancel;
    
    @Value("${fail}")
    private String fail;

    private String tid;
    
    private String partnerOrderId;
    
    private String partnerUserId;
    
    //1)결제준비요청(ready)
    public ReadyResponse ready(String partnerOrderId, String partnerUserId, String itemName, int quantity, 
    		int totalAmount, int taxFreeAmount, int vatAmount) {
    	
    	// Request header
        HttpHeaders headers = new HttpHeaders();
        headers.set("Authorization", "SECRET_KEY " + kakaopaySecretKey);
		headers.set("Content-type", "application/json;charset=utf-8");

        // Request param 빌더 패턴
        ReadyRequest readyRequest = ReadyRequest.builder()
                .cid(cid)
                .partnerOrderId(partnerOrderId)
                .partnerUserId(partnerUserId)
                .itemName(itemName)
                .quantity(quantity)
                .totalAmount(totalAmount)
                .taxFreeAmount(taxFreeAmount)
                .vatAmount(vatAmount)
                .approvalUrl(approval) //성공 카카오 서버에서 이 주소를 찾아옴
                .cancelUrl(cancel) //취소
                .failUrl(fail) //실패
                .build();

        // Send reqeust
        HttpEntity<ReadyRequest> entityMap = new HttpEntity<>(readyRequest, headers);
        ResponseEntity<ReadyResponse> response = new RestTemplate().postForEntity(
                "https://open-api.kakaopay.com/online/v1/payment/ready",
                entityMap,
                ReadyResponse.class
        );
        ReadyResponse readyResponse = response.getBody();
        
        log.info("응답데이터: " + readyResponse);

        // 주문번호와 TID를 매핑해서 저장해놓는다.
        // Mapping TID with partner_order_id then save it to use for approval request.
        this.tid = readyResponse.getTid(); //전역변수로 작업
        
        this.partnerOrderId = partnerOrderId;
        this.partnerUserId = partnerUserId;
        
        return readyResponse;
    }
    
    //결제승인요청
    public String approve(String pgToken) {
        // ready할 때 저장해놓은 TID로 승인 요청
        // Call “Execute approved payment” API by pg_token, TID mapping to the current payment transaction and other parameters.
        HttpHeaders headers = new HttpHeaders();
        headers.add("Authorization", "SECRET_KEY " + kakaopaySecretKey);
        headers.setContentType(MediaType.APPLICATION_JSON);

        // Request param
        ApproveRequest approveRequest = ApproveRequest.builder()
                .cid(cid)
                .tid(tid)
                .partnerOrderId(partnerOrderId)
                .partnerUserId(partnerUserId)
                .pgToken(pgToken)
                .build();

        // Send Request
        HttpEntity<ApproveRequest> entityMap = new HttpEntity<>(approveRequest, headers);
        try {
            ResponseEntity<String> response = new RestTemplate().postForEntity(
                    "https://open-api.kakaopay.com/online/v1/payment/approve",
                    entityMap,
                    String.class
            );

            // 승인 결과를 저장한다.
            // save the result of approval
            String approveResponse = response.getBody();
            return approveResponse;
        } catch (HttpStatusCodeException ex) {
            return ex.getResponseBodyAsString();
        }
    }
}
```
</details>

### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/0075ac26-03ac-418f-b962-60d9864b3862" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/8a992e86-c536-428e-b486-168b825d16ae" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/bb1f5912-2e9c-4c5a-8442-1bfb48f2c306" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/401b05b4-196d-4a00-89be-a354eb802dc3" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/66fc64a7-86ff-4340-8881-a5b810c78871" width="70%" height="60%"></p>
</details>

### 3. 주문완료 페이지
- 결제 완료시 해당 페이지로 이동
- 주문내역, 장바구니 버튼 클릭시 해당 페이지들로 이동
- 쇼핑 계속하기 버튼 클릭시 메인 페이지로 이동 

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
        
        //주문완료
	@GetMapping("/ordercomplete")
	public void ordercomplete() throws Exception {
		
	}
}
```
</details>
<details><summary>ordercomplete.html script
</summary>

```js
<script>
	$(document).ready(function(){
      //주문내역
      $("button#btn_order_history").on("click", function(){
        location.href = "/order/order_history";
      });
      
      //장바구니로
      $("button#btn_cart_page").on("click", function(){
        location.href = "/cart/cart_list";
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

<p><img src="https://github.com/user-attachments/assets/88a7ee84-5daa-4a43-b382-1d5110b2d9b8" width="70%" height="60%"></p>
</details>

### 4. 주문내역 페이지
- 현재 로그인한 아이디의 주문내역을 보여준다.
- 자세히 버튼 클릭시 주문 상세 정보와 결제 정보가 담긴 모달을 띄워준다.
- 쇼핑 계속하기 버튼 클릭시 메인페이지로 이동한다. 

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
        
        //주문내역
	@GetMapping("/order_history")
	public void order_history(HttpSession session, Model model) throws Exception {
		
		//일반회원 로그인시
		if(session.getAttribute("login_status") != null) {
			String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
			List<OrderHistoryVO> order_history = orderService.order_history(u_id);
			order_history.forEach(vo -> vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/")));
			//페이징
			model.addAttribute("order_history", order_history);
			
			log.info("리스트 : " + order_history);
		//카카오 로그인시
		}else if(session.getAttribute("kakao_status") != null) { 
			String kakao_id = ((KakaoUserInfo) session.getAttribute("kakao_status")).getNickname();
			List<OrderHistoryVO> order_history = orderService.order_history_kakao(kakao_id);
			order_history.forEach(vo -> vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/")));
			//페이징
			model.addAttribute("order_history", order_history);
			
			log.info("리스트 : " + order_history);
		//네이버 로그인시	
		}else if(session.getAttribute("naver_status") != null) {
			String naver_id = ((NaverResponse) session.getAttribute("naver_status")).getResponse().getName();
			List<OrderHistoryVO> order_history = orderService.order_history_naver(naver_id);
			order_history.forEach(vo -> vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/")));
			//페이징
			model.addAttribute("order_history", order_history);
			
			log.info("리스트 : " + order_history);
			
		}
				
	}
	
	//주문내역상세
	@GetMapping("/order_history_detail")
	public ResponseEntity<Map<String, Object>> order_history_detail(Long ord_code) throws Exception {
		ResponseEntity<Map<String, Object>> entity = null;
		
		Map<String, Object> map = new HashMap<>();
		
		//주문자정보
		OrderHistoryVO vo = orderService.order_info(ord_code);
		map.put("ord_basic", vo);
		
		//주문상품정보
		List<OrderHistoryVO> ord_product_list = orderService.order_history_detail(ord_code);
		
		// 클라이언트에 \를 /로 변환하여, model작업전에 처리함.  2024\07\01 -> 2024/07/01
		ord_product_list.forEach(ord_pro -> {
			ord_pro.setPro_up_folder(ord_pro.getPro_up_folder().replace("\\", "/"));
		});
		
		map.put("ord_pro_list", ord_product_list);
		
		//결제정보
		PayInfoVO p_vo = payInfoService.ord_pay_info(ord_code);
		map.put("payinfo", p_vo);
				
		entity = new ResponseEntity<Map<String,Object>>(map, HttpStatus.OK);
		
		return entity;
	}
}
```
</details>
<details><summary>OrderMapper.java
</summary>

```java
public interface OrderMapper {        

        //주문내역
	List<OrderHistoryVO> order_history(String u_id);
	
	//카카오 주문내역
	List<OrderHistoryVO> order_history_kakao(String kakao_id);
	
	//네이버 주문내역
	List<OrderHistoryVO> order_history_naver(String naver_id);
	
	//주문자정보
	OrderHistoryVO order_info(Long ord_code);
	
	//주문내역상세
	List<OrderHistoryVO> order_history_detail(Long ord_code);
	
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
        
        public List<OrderHistoryVO> order_history(String u_id) {
		
		return orderMapper.order_history(u_id);
	}
	
	public List<OrderHistoryVO> order_history_kakao(String kakao_id) {
		
		return orderMapper.order_history(kakao_id);
	}

	public List<OrderHistoryVO> order_history_naver(String naver_id) {
	
		return orderMapper.order_history(naver_id);
	}
	
	public OrderHistoryVO order_info(Long ord_code) {
		
		return orderMapper.order_info(ord_code);
	}
	
	public List<OrderHistoryVO> order_history_detail(Long ord_code) {
		
		return orderMapper.order_history_detail(ord_code);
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
<select id="order_history_detail" parameterType="Long" resultType="com.food.basic.order.OrderHistoryVO">
select ot.ord_code, ot.pro_num, ot.dt_amount, ot.dt_price, p.pro_name, p.pro_up_folder, p.pro_img
from ordt_t ot 
inner join product_t p
on ot.pro_num = p.pro_num
where ot.ord_code = #{ord_code}
</select>

<select id="order_history" parameterType="String" resultType="com.food.basic.order.OrderHistoryVO">
select o.ord_code, o.u_id, o.ord_name, o.ord_zip_code, o.ord_addr, o.ord_deaddr, o.ord_phone, o.ord_price, o.ord_desc, o.ord_regdate,
ot.pro_num, ot.dt_amount, ot.dt_price,
p.pro_name, p.pro_up_folder, p.pro_img, p.pro_disprice
from order_t o 
inner join ordt_t ot
on o.ord_code = ot.ord_code
inner join product_t p
on ot.pro_num = p.pro_num
where o.u_id = #{u_id}
order by o.ord_code desc
</select>

<select id="order_history_kakao" parameterType="String" resultType="com.food.basic.order.OrderHistoryVO">
select o.ord_code, o.kakao_id, o.ord_name, o.ord_zip_code, o.ord_addr, o.ord_deaddr, o.ord_phone, o.ord_price, o.ord_desc, o.ord_regdate,
ot.pro_num, ot.dt_amount, ot.dt_price,
p.pro_name, p.pro_up_folder, p.pro_img, p.pro_disprice
from order_t o 
inner join ordt_t ot
on o.ord_code = ot.ord_code
inner join product_t p
on ot.pro_num = p.pro_num
where o.kakao_id = #{kakao_id}
order by o.ord_code desc
</select>

<select id="order_history_naver" parameterType="String" resultType="com.food.basic.order.OrderHistoryVO">
select o.ord_code, o.naver_id, o.ord_name, o.ord_zip_code, o.ord_addr, o.ord_deaddr, o.ord_phone, o.ord_price, o.ord_desc, o.ord_regdate,
ot.pro_num, ot.dt_amount, ot.dt_price,
p.pro_name, p.pro_up_folder, p.pro_img, p.pro_disprice
from order_t o 
inner join ordt_t ot
on o.ord_code = ot.ord_code
inner join product_t p
on ot.pro_num = p.pro_num
where o.naver_id = #{naver_id}
order by o.ord_code desc
</select>
</mapper>
```
</details>
<details><summary>PayInfoMapper.java
</summary>

```java
public interface PayInfoMapper {        

	//결제내용
	PayInfoVO ord_pay_info(Long ord_code);	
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
<select id="ord_pay_info" parameterType="Long" resultType="PayInfoVO">
select p_id, ord_code, u_id, paymethod, p_disprice, p_status, payinfo, p_date
from payinfo
where ord_code = #{ord_code}
</select>
</mapper>
```
</details>
<details><summary>order_history.html script
</summary>

```js
<script src="https://code.jquery.com/ui/1.13.3/jquery-ui.js"></script>
<script th:inline="javascript">
  
	$(document).ready(function(){

    var loginStatus = /*[[${session.login_status}]]*/;
    var kakaoStatus = /*[[${session.kakao_status}]]*/;
    var naverStatus = /*[[${session.naver_status}]]*/;
      
      //쇼핑 계속하기
      $("button#btn_shopping_continue").on("click", function(){
        location.href = "/";
      });



      //주문내역 버튼 클릭시 name="btn_order_info"
	  $("button[name='btn_order_info']").on("click", function(){
      ord_code = $(this).data("ord_code");
      
      order_detail_info();
      });
      
      function order_detail_info() {
        //주문상세정보 id="order_history_detail_info_popup"
      $("#order_history_detail_info_popup").modal('show');
      //$("popup_info").load("/admin/order/order_detail_info?ord_code=" + ord_code);
      if(loginStatus != null) {
        $.ajax({
          url : '/order/order_history_detail',
          type : 'get',
          data : {ord_code : ord_code},
          dataType : 'json',
          success : function(result) {
            console.log(result);
    
            // 주문자(수령인) 
            $("#ord_name").val(result.ord_basic.ord_name);
            $("#ord_phone").val(result.ord_basic.ord_phone);
            $("#sample2_postcode").val(result.ord_basic.ord_zip_code);
            $("#sample2_address").val(result.ord_basic.ord_addr);
            $("#sample2_detailAddress").val(result.ord_basic.ord_deaddr);
            $("#ord_desc").val(result.ord_basic.ord_desc);
            
            
            // 주문상품정보
            print_order_product_info(result.ord_pro_list, $("#order_product_info"), $("#order-product-template"));
      
            console.log(result.payinfo.paymethod);
        
            // 결제정보
            $("#paymethod").val(result.payinfo.paymethod);
            $("#p_disprice").val(result.payinfo.p_disprice);
            $("#u_id").val(result.payinfo.u_id);
            $("#payinfo").val(result.payinfo.payinfo);
            $("#p_status").val(result.payinfo.p_status);
          },
          error : function() {
    
          }
        });
      }else if(kakaoStatus != null) {
        $.ajax({
          url : '/order/order_history_detail',
          type : 'get',
          data : {ord_code : ord_code},
          dataType : 'json',
          success : function(result) {
            console.log(result);
    
            // 주문자(수령인) 
            $("#ord_name").val(result.ord_basic.kakao_id);
            $("#ord_phone").val(result.ord_basic.ord_phone);
            $("#sample2_postcode").val(result.ord_basic.ord_zip_code);
            $("#sample2_address").val(result.ord_basic.ord_addr);
            $("#sample2_detailAddress").val(result.ord_basic.ord_deaddr);
            $("#ord_desc").val(result.ord_basic.ord_desc);
            
            
            // 주문상품정보
            print_order_product_info(result.ord_pro_list, $("#order_product_info"), $("#order-product-template"));
      
            console.log(result.payinfo.paymethod);
        
            // 결제정보
            $("#paymethod").val(result.payinfo.paymethod);
            $("#p_disprice").val(result.payinfo.p_disprice);
            $("#u_id").val(result.payinfo.kakao_id);
            $("#payinfo").val(result.payinfo.payinfo);
            $("#p_status").val(result.payinfo.p_status);
          },
          error : function() {
    
          }
        });
      }else if(naverStatus != null) {
        $.ajax({
          url : '/order/order_history_detail',
          type : 'get',
          data : {ord_code : ord_code},
          dataType : 'json',
          success : function(result) {
            console.log(result);
    
            // 주문자(수령인) 
            $("#ord_name").val(result.ord_basic.naver_id);
            $("#ord_phone").val(result.ord_basic.ord_phone);
            $("#sample2_postcode").val(result.ord_basic.ord_zip_code);
            $("#sample2_address").val(result.ord_basic.ord_addr);
            $("#sample2_detailAddress").val(result.ord_basic.ord_deaddr);
            $("#ord_desc").val(result.ord_basic.ord_desc);
            
            
            // 주문상품정보
            print_order_product_info(result.ord_pro_list, $("#order_product_info"), $("#order-product-template"));
      
            console.log(result.payinfo.paymethod);
        
            // 결제정보
            $("#paymethod").val(result.payinfo.paymethod);
            $("#p_disprice").val(result.payinfo.p_disprice);
            $("#u_id").val(result.payinfo.naver_id);
            $("#payinfo").val(result.payinfo.payinfo);
            $("#p_status").val(result.payinfo.p_status);
          },
          error : function() {
    
          }
        });
      }
      
      }
    //Handlebar 작업 함수
	  let print_order_product_info = function(order_product_data, target, template) {
		let templateObj = Handlebars.compile(template.html()); // 템플릿 문법검사및 참조
		let order_product_html = templateObj(order_product_data);
		target.children().remove();
		target.append(order_product_html);
}

	// 주문금액(가격 * 수량)
	Handlebars.registerHelper("unit_order_tot_price", function(dt_price, dt_amount) {
	
	return dt_price * dt_amount;
});
});
</script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/b48f65ca-2b88-456d-96f9-ac9640f2f04b" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/e7b283d5-d631-4b39-b715-b53ce3ceceb4" width="70%" height="60%"></p>
</details>
