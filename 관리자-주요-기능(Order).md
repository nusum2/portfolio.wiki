## 🛠 ORDER  

### 1. 주문 목록
- 사용자들의 주문 목록과 주문 상세 보기를 할 수 있고 목록에서 삭제 할 수 있다.
- 주문 상세 보기 (모달 페이지) 에서는 일부 사항들을 수정할 수 있다.

### 💻 Code
<details><summary>AdminOrderController.java
</summary>

```java
@RequestMapping("/admin/order/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class AdminOrderController {
	
	private final AdminOrderService adminOrderService;
	private final PayInfoService payInfoService;
	
	//상품 이미지 업로드
	@Value("${file.product.image.dir}")
	private String uploadPath;
        
        //주문내역
	@GetMapping("/order_list")
	public void order_list(@ModelAttribute("start_date") String start_date, 
							@ModelAttribute("end_date") String end_date, Criteria cri, Model model) throws Exception {
		
		cri.setAmount(Constants.ADMIN_ORDER_LIST_AMOUNT);
		
		log.info("Criteria : " + cri);
		
		List<OrderVO> order_list = adminOrderService.order_list(cri, start_date, end_date);
		
		
		int totalCount = adminOrderService.getTotalCount(cri, start_date, end_date);
		
		//페이징
		log.info("카운트:" + new PageDTO(cri, totalCount));
		model.addAttribute("order_list", order_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		
		log.info("리스트 : " + order_list);
	}
	
	//주문목록 hashmap사용
	@GetMapping("/order_list2")
	public String order_list2(Model model) throws Exception {
		
		
		List<Map<String, Object>> order_list2 = adminOrderService.order_list2();
		
		//페이징
		model.addAttribute("order_list2", order_list2);
		
		log.info("리스트 : " + order_list2.get(0));
		
		return "admin/order/order_list_map";
	}
	
	//주문상세정보 http://www.manual.oneware.co.kr/official.php/home/info/2037 참고
	@GetMapping("/order_detail_info")
	public ResponseEntity<Map<String, Object>> order_detail_info(Long ord_code) throws Exception {
		ResponseEntity<Map<String, Object>> entity = null;
		
		Map<String, Object> map = new HashMap<>();
		
		//주문자(수령인)정보
		OrderVO vo = adminOrderService.order_info(ord_code);
		map.put("ord_basic", vo);
		
		//주문상품정보
		List<OrderDetailInfoVO> ord_product_list = adminOrderService.order_detail_info(ord_code);
		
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
	
	// 주문상세정보에서 주문상품 이미지보여주기. 1)<img src="매핑주소"> 2) <img src="test.gif">
	@GetMapping("/image_display")
		public ResponseEntity<byte[]> image_display(String dateFolderName, String fileName) throws Exception {
		
		return FileManagerUtils.getFile(uploadPath + dateFolderName, fileName);
	}
	
	//상품주문 개별삭제
	@GetMapping("/order_product_delete")
	public ResponseEntity<String> order_product_delete(Long ord_code, int pro_num) throws Exception {
		ResponseEntity<String> entity = null;
		
		//db연동
		adminOrderService.order_product_delete(ord_code, pro_num);
		
		entity = new ResponseEntity<String>("success", HttpStatus.OK);
		return entity;
	}
	
	//상품주문 정보수정
	@GetMapping("/order_basic_update")
	public ResponseEntity<String> order_basic_update(OrderVO vo) throws Exception {
		log.info("주문기본정보 : " + vo);
		
		ResponseEntity<String> entity = null;
		
		//db 연동
		adminOrderService.order_basic_update(vo);
		
		entity = new ResponseEntity<String>("success", HttpStatus.OK);
		return entity;
	}
}
```
</details>
<details><summary>AdminOrderMapper.java
</summary>

```java
public interface AdminOrderMapper {
	
	List<OrderVO> order_list(@Param("cri")Criteria cri, @Param("start_date")String start_date, @Param("end_date")String end_date);
	
	List<Map<String, Object>> order_list2(); //key(String)가 컬럼명이 되고, value(Object)는 컬럼명의 데이터
	
	int getTotalCount(@Param("cri")Criteria cri, @Param("start_date")String start_date, @Param("end_date")String end_date);
	
	//주문자정보
	OrderVO order_info(Long ord_code);
	
	//주문상품정보
	List<OrderDetailInfoVO> order_detail_info(Long ord_code);
	
	//주문상품 개별삭제
	void order_product_delete(@Param("ord_code")Long ord_code, @Param("pro_num")int pro_num);
	
	//주문기본정보 수정
	void order_basic_update(OrderVO vo);
	
	//주문테이블 총금액변경
	void order_tot_price_change(Long ord_code);
}
```
</details>
<details><summary>AdminOrderService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AdminOrderService {
	
	private final AdminOrderMapper adminOrderMapper;
	private final PayInfoMapper payInfoMapper;
	
	public List<OrderVO> order_list(Criteria cri, String start_date, String end_date) {
		
		return adminOrderMapper.order_list(cri, start_date, end_date);
	}
	
	public List<Map<String, Object>> order_list2() {
		
		return adminOrderMapper.order_list2();
	}
	
	public int getTotalCount(Criteria cri, String start_date, String end_date) {
		
		return adminOrderMapper.getTotalCount(cri, start_date, end_date);
	}
	
	public OrderVO order_info(Long ord_code) {
		
		return adminOrderMapper.order_info(ord_code);
	}
	
	public List<OrderDetailInfoVO> order_detail_info(Long ord_code) {
		
		return adminOrderMapper.order_detail_info(ord_code);
	}
	@Transactional
	public void order_product_delete(Long ord_code, int pro_num) {
		//주문상품 개별삭제
		adminOrderMapper.order_product_delete(ord_code, pro_num);
		//주문테이블 금액변경
		adminOrderMapper.order_tot_price_change(ord_code);
		//결제테이블 금액변경
		payInfoMapper.pay_tot_price_change(ord_code);
	}
	
	public void order_basic_update(OrderVO vo) {
		
		adminOrderMapper.order_basic_update(vo);
	}
}
```
</details>
<details><summary>OrderDetailInfoVO.java
</summary>

```java
@Setter
@Getter
public class OrderDetailInfoVO {
	
	//ot.ord_code, ot.pro_num, ot.dt_amount, ot.dt_price, p.pro_name, p.pro_up_folder, p.pro_img
	
	private Long ord_code;
	private Integer pro_num;
	private int dt_amount;
	private int dt_price;
	private String pro_name;
	private String pro_up_folder;
	private String pro_img;
}
```
</details>
<details><summary>AdminOrderMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.order.AdminOrderMapper">
<!-- 검색조건 -->
<sql id="mysqlCriteria">
<trim prefixOverrides="OR">
<foreach collection="cri.typeArr" item="type">
<trim prefix="OR">
<choose>
<when test="type == 'N'.toString()">
ord_name like concat('%',#{cri.keyword},'%')
</when>
<when test="type == 'I'.toString()">
u_id like concat('%',#{cri.keyword},'%')
</when>
<when test="type == 'C'.toString()">
ord_code like concat('%',#{cri.keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>
<sql id="countCriteria">
<trim suffix="and" prefixOverrides="OR">
<foreach collection="cri.typeArr" item="type">
<trim prefix="OR">
<choose>
<when test="type == 'N'.toString()">
ord_name like concat('%',#{cri.keyword},'%')
</when>
<when test="type == 'I'.toString()">
u_id like concat('%',#{cri.keyword},'%')
</when>
<when test="type == 'C'.toString()">
ord_code like concat('%',#{cri.keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>
<!-- 날짜 검색 -->
<sql id="period">
<if test="start_date != null and !start_date.equals('') and end_date != null and !end_date.equals('')">
<![CDATA[
and ord_regdate >= str_to_date(#{start_date}, '%Y-%m-%d') and ord_regdate < str_to_date(#{end_date}, '%Y-%m-%d') + 1 
]]>
</if>
</sql>
<sql id="countPeriod">
<if test="start_date != null and !start_date.equals('') and end_date != null and !end_date.equals('')">
<![CDATA[
ord_regdate >= str_to_date(#{start_date}, '%Y-%m-%d') and ord_regdate < str_to_date(#{end_date}, '%Y-%m-%d') + 1 and 
]]>
</if>
</sql>

<!-- 검색조건추가 리스트 -->
<select id="order_list" resultType="OrderVO" parameterType="com.food.basic.common.dto.Criteria">
select * from (
select @rownum:=@rownum + 1 as rn, o.*
from order_t o, (select @rownum:=0) r 
order by ord_code desc) list 
<where>
        <include refid="mysqlCriteria"/>

        <if test="start_date != null and start_date != ''
          and end_date != null and end_date != ''">
            AND ord_regdate >= STR_TO_DATE(#{start_date}, '%Y-%m-%d')
            AND ord_regdate &lt; DATE_ADD(
                STR_TO_DATE(#{end_date}, '%Y-%m-%d'),
                INTERVAL 1 DAY
            )
        </if>
    </where>
limit #{cri.amount} offset #{cri.startList}
</select>

<select id="order_list2" resultType="hashmap">
select o.ord_code, o.u_id, o.ord_name, o.ord_zip_code, o.ord_addr, o.ord_deaddr, o.ord_phone, o.ord_price,
ot.pro_num, ot.dt_amount, ot.dt_price,
p.pro_name, p.pro_up_folder, p.pro_img
from order_t o 
inner join ordt_t ot
on o.ord_code = ot.ord_code
inner join product_t p
on ot.pro_num = p.pro_num
</select>

<select id="getTotalCount" resultType="int">
select count(*)
from order_t
where <include refid="countCriteria"></include>
		<include refid="countPeriod"></include>
ord_code > 0
</select>

<select id="order_info" parameterType="Long" resultType="OrderVO">
select ord_code, u_id, ord_name, ord_zip_code, ord_addr, ord_deaddr, ord_phone, ord_price, ord_regdate, ord_desc
from order_t
where ord_code = #{ord_code}
</select>

<select id="order_detail_info" parameterType="Long" resultType="com.food.basic.admin.order.OrderDetailInfoVO">
select ot.ord_code, ot.pro_num, ot.dt_amount, ot.dt_price, p.pro_name, p.pro_up_folder, p.pro_img
from ordt_t ot 
inner join product_t p
on ot.pro_num = p.pro_num
where ot.ord_code = #{ord_code}
</select>

<delete id="order_product_delete" parameterType="map">
delete from ordt_t
where ord_code = #{ord_code}
and pro_num = #{pro_num}
</delete>

<insert id="order_basic_update" parameterType="OrderVO">
update order_t
set ord_name = #{ord_name}, ord_zip_code = #{ord_zip_code}, ord_addr = #{ord_addr},
ord_deaddr = #{ord_deaddr}, ord_phone = #{ord_phone}, ord_desc = #{ord_desc}, ord_admin_memo = #{ord_admin_memo}
where ord_code = #{ord_code}
</insert>

<update id="order_tot_price_change" parameterType="Long">
update order_t
set ord_price = (
				select sum(dt_amount * dt_price) from ordt_t where ord_code = #{ord_code}
                )
where ord_code = #{ord_code}
</update>
</mapper>
```
</details>
<details><summary>order_list.html script
</summary>

```js
<th:block layout:fragment="script">  
    <script>
$(document).ready(function(){
  
  		let actionForm = $("#actionForm");


      //페이지 번호 클릭시 이전 1 2 3 4 5 다음 actionForm을 사용
	  $(".movepage").on("click", function(e){
		e.preventDefault(); //a태그의 href기능 제거
		//주소변경
		actionForm.attr("action", "/admin/order/order_list");
		//클릭한 페이지번호 작업
		actionForm.find("input[name='pageNum']").val($(this).attr("href"));
		
		actionForm.submit();
	  });
	  let ord_code;
	  //주문내역 버튼 클릭시 name="btn_order_info"
	  $("button[name='btn_order_info']").on("click", function(){
		ord_code = $(this).data("ord_code");
		
		order_detail_info();
	  });
	  
	  function order_detail_info() {
			//주문상세정보 id="order_detail_info_popup"
		$("#order_detail_info_popup").modal('show');
		//$("popup_info").load("/admin/order/order_detail_info?ord_code=" + ord_code);
		$.ajax({
			url : '/admin/order/order_detail_info',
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
	  }
	  //주문상품 개별 삭제
	  $("div#popup_info div#order_product_info").on("click", "button[name='order_product_detail']", function() {
		
		if(!confirm("삭제하시겠습니까?"));
		
		let pro_num = $(this).data("pro_num");
		//ord_code : 주문번호는 상세보기 클릭시 위에 전역변수로 선언
		console.log("상품코드", pro_num);
		console.log("주문번호", ord_code);
		
		$.ajax({
			url : '/admin/order/order_product_delete',
			type : 'get',
			data : {ord_code : ord_code, pro_num : pro_num},
			dataType : 'text',
			success : function(result) {
				if(result == "success") {
					alert("주문상품이 삭제되었습니다.");
					order_detail_info();
				}
			}
		});

	  });

	  //기본 주문 정보 수정하기
	  $("button#btn_order_basic_save").on("click", function() {
		//ord_code : 주문번호는 상세보기 클릭시 위에 전역변수로 선언
		//u_id : 세션에서 참조하면 안됨
		let ord_basic_data = {
			ord_code : ord_code, ord_name : $("#ord_name").val(), u_id : $("#u_id").val(), ord_zip_code : $("#sample2_postcode").val(),
			ord_addr : $("#sample2_address").val(), ord_deaddr : $("#sample2_detailAddress").val(), ord_phone : $("#ord_phone").val(),
			ord_desc : $("#ord_desc").val(), ord_admin_memo : $("#ord_admin_memo").val()
		}

		$.ajax({
			url : '/admin/order/order_basic_update',
			type : 'get',
			data : ord_basic_data,
			dataType : 'text',
			success : function(result) {
				if(result == "success") {
					alert("주문정보가 수정되었습니다.");
					order_detail_info();
				}
			}
		});
	  });

	  
	  	
      
});//ready 끝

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


      </script>
    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/d66e48fb-1a00-41f6-98a8-ae145bc7a44e" width="80%" height="80%"></p>
<p><img src="https://github.com/user-attachments/assets/eefe3dee-64b4-4252-b137-e203451d6882" width="80%" height="80%"></p>
</details>