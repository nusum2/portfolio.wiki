## 🛠 Product  

### 1. 상품 목록
- 내가 등록한 상품의 목록을 확인할 수 있고 삭제가 가능하다.
- 등록, 수정 페이지로 이동할 수 있다.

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

        //상품리스트
		@GetMapping("/pro_list")
		public void pro_list(Criteria cri, Model model) throws Exception {
			
			cri.setAmount(5);
			
			log.info("Criteria : " + cri);
			
			List<ProductVO> pro_list = adminProductService.pro_list(cri);
			//슬래시 변환
			pro_list.forEach(vo -> {
				vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
			});
			int totalCount = adminProductService.getTotalCount(cri);
			//페이징
			
			
			log.info("카운트:" + new PageDTO(cri, totalCount));
			model.addAttribute("pro_list", pro_list);
			model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
			
			log.info("리스트 : " + pro_list);
		}
		
		// 상품리스트에서 사용할 이미지보여주기. 1)<img src="매핑주소"> 2) <img src="test.gif">
		@GetMapping("/image_display")
		public ResponseEntity<byte[]> image_display(String dateFolderName, String fileName) throws Exception {
		
			return FileManagerUtils.getFile(uploadPath + dateFolderName, fileName);
    }
		//상품수정 폼
		@GetMapping("pro_edit")
		public void pro_edit(@ModelAttribute("cri") Criteria cri, Integer pro_num, Model model) throws Exception {
			
			//1차 카테고리 목록
			List<AdminCategoryVO> cate_list = adminCategoryService.getFirstCategoryList();
			model.addAttribute("cate_list", cate_list);
			
			//2차 카테고리
			//model이름 : productVO
			ProductVO vo = adminProductService.pro_edit(pro_num);
			
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
			model.addAttribute("productVO", vo);
			
			//1차 카테고리
			int cate_code = vo.getCate_code();
			int cate_pcode = adminCategoryService.getFirstCategoryBySecondCategory(cate_code).getCate_pcode();
			model.addAttribute("cate_pcode", cate_pcode);
			
			//2차 카테고리 목록
			model.addAttribute("sub_cate_list", adminCategoryService.getSecondCategoryList(cate_pcode));
			
		}
		//상품수정하기
		@PostMapping("pro_edit")
		public String pro_edit_ok(ProductVO vo, MultipartFile uploadFile, Criteria cri, RedirectAttributes rttr) throws Exception {
			
			log.info("상품수정정보 : " + vo);
			
			//상품 이미지 변경(업로드) 유무
			if(!uploadFile.isEmpty()) {
				//상품 기존 이미지삭제
				FileManagerUtils.delete(uploadPath, vo.getPro_up_folder(), vo.getPro_img(), "image");
				//변경이미지 업로드
				String dateFolder = FileManagerUtils.getDateFolder();
				String saveFileName = FileManagerUtils.uploadFile(uploadPath, dateFolder, uploadFile);
				//새로운 파일명, 날짜폴더명
				vo.setPro_img(saveFileName);
				vo.setPro_up_folder(dateFolder);
				
				
			}
			//db저장(update)
			adminProductService.pro_edit_ok(vo);
			
			return "redirect:/admin/product/pro_list" + cri.getListLink();
		}
		//상품 삭제하기
		@PostMapping("/pro_delete")
		public String pro_delete(Criteria cri, Integer pro_num) throws Exception {
			
			adminProductService.pro_delete(pro_num);
			
			return "redirect:/admin/product/pro_list" + cri.getListLink();
		}
		//체크상품 수정작업1
		@PostMapping("pro_checked_modify1")
		public ResponseEntity<String> pro_checked_modify1(
				@RequestParam("pro_num_arr") List<Integer> pro_num_arr,
				@RequestParam("pro_price_arr") List<Integer> pro_price_arr,
				@RequestParam("pro_discount_arr") List<Integer> pro_discount_arr,
				@RequestParam("pro_disprice_arr") List<Integer> pro_disprice_arr,
				@RequestParam("pro_buy_arr") List<String> pro_buy_arr) throws Exception {
			log.info("상품코드 : " + pro_num_arr);
			log.info("상품가격 : " + pro_price_arr);
			log.info("할인율 : " + pro_discount_arr);
			log.info("할인가 : " + pro_disprice_arr);
			log.info("상품판매 : " + pro_buy_arr);
			
			adminProductService.pro_checked_modify1(pro_num_arr, pro_price_arr, pro_discount_arr, pro_disprice_arr, pro_buy_arr);
			
			ResponseEntity<String> entity = null;
			entity = new ResponseEntity<>("success", HttpStatus.OK);
			
			return entity;
		}
		//체크상품 수정작업2
		@PostMapping("pro_checked_modify2")
		public ResponseEntity<String> pro_checked_modify2(
				@RequestParam("pro_num_arr") List<Integer> pro_num_arr,
				@RequestParam("pro_price_arr") List<Integer> pro_price_arr,
				@RequestParam("pro_discount_arr") List<Integer> pro_discount_arr,
				@RequestParam("pro_disprice_arr") List<Integer> pro_disprice_arr,
				@RequestParam("pro_buy_arr") List<String> pro_buy_arr) throws Exception {
			log.info("상품코드 : " + pro_num_arr);
			log.info("상품가격 : " + pro_price_arr);
			log.info("할인율 : " + pro_discount_arr);
			log.info("할인가 : " + pro_disprice_arr);
			log.info("상품판매 : " + pro_buy_arr);
			
			adminProductService.pro_checked_modify2(pro_num_arr, pro_price_arr, pro_discount_arr, pro_disprice_arr, pro_buy_arr);
			
			ResponseEntity<String> entity = null;
			entity = new ResponseEntity<>("success", HttpStatus.OK);
			
			return entity;
		}
        	
}
```
</details>
<details><summary>AdminProductMapper.java
</summary>

```java
public interface AdminProductMapper {
	
	//등록
	void pro_insert(ProductVO vo);
	//목록
	List<ProductVO> pro_list(Criteria cri);
	//총개수
	int getTotalCount(Criteria cri);
	//수정폼
	ProductVO pro_edit(Integer pro_num);
	//수정
	void pro_edit_ok(ProductVO vo);
	//삭제
	void pro_delete(Integer pro_num);
	//상세, 리뷰관리폼
	ProductVO pro_detail(int pro_num);
	//체크수정1
	void pro_checked_modify1(@Param("pro_num") Integer pro_num, @Param("pro_price") Integer pro_price, @Param("pro_discount") Integer pro_discount, @Param("pro_disprice") Integer pro_disprice, @Param("pro_buy") String pro_buy);
	//체크수정2
	void pro_checked_modify2(List<ProductDTO> pro_modify_list);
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
	
	private final AdminProductMapper adminProductMapper;
	
	public void pro_insert(ProductVO vo) {
		
		adminProductMapper.pro_insert(vo);
	}
	
	public List<ProductVO> pro_list(Criteria cri) {
		
		return adminProductMapper.pro_list(cri);
	}
	
	public int getTotalCount(Criteria cri) {
		
		return adminProductMapper.getTotalCount(cri);
	}
	
	public ProductVO pro_edit(Integer pro_num) {
		
		return adminProductMapper.pro_edit(pro_num);
	}
	
	public void pro_edit_ok(ProductVO vo) {
		
		adminProductMapper.pro_edit_ok(vo);
	}
	
	public void pro_delete(Integer pro_num) {
		
		adminProductMapper.pro_delete(pro_num);
	}
	//체크된 개수만큼 반복문이 동작되어 커넥션 객체수 만큼 진행이 되기때문에 성능적으로는 권장할 사항은 아니다.
	//다수의 사용자가 동시에 작업하면 성능에 문제가 생김
	//관리자의 경우 문제x
	public void pro_checked_modify1(List<Integer> pro_num_arr, List<Integer> pro_price_arr, List<Integer> pro_discount_arr, List<Integer> pro_disprice_arr, List<String> pro_buy_arr) {
		
		for(int i=0; i<pro_num_arr.size(); i++) {
			adminProductMapper.pro_checked_modify1(pro_num_arr.get(i), pro_price_arr.get(i), pro_discount_arr.get(i), pro_disprice_arr.get(i), pro_buy_arr.get(i));
		}
	}
	
	public void pro_checked_modify2(List<Integer> pro_num_arr, List<Integer> pro_price_arr, List<Integer> pro_discount_arr, List<Integer> pro_disprice_arr, List<String> pro_buy_arr) {
		
		List<ProductDTO> pro_modify_list = new ArrayList<>();
		
		for(int i=0; i<pro_num_arr.size(); i++) {
			ProductDTO productDTO = new ProductDTO(pro_num_arr.get(i), pro_price_arr.get(i), pro_discount_arr.get(i), pro_disprice_arr.get(i), pro_buy_arr.get(i));
			pro_modify_list.add(productDTO);
		}
		adminProductMapper.pro_checked_modify2(pro_modify_list);
	}
	//상품 상세정보
	public ProductVO pro_detail(int pro_num) {
		
		return adminProductMapper.pro_detail(pro_num);
	}
}
```
</details>
<details><summary>ProductDTO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
}
```
</details>
<details><summary>ProductVO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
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

<insert id="pro_insert" parameterType="com.food.basic.admin.product.ProductVO">
insert into product_t (pro_num, cate_code, pro_name, pro_price, pro_discount, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_disprice, pro_publtell, pro_publemail)
values (null, #{cate_code}, #{pro_name}, #{pro_price}, #{pro_discount}, #{pro_publisher}, #{pro_content}, #{pro_up_folder}, #{pro_img}, #{pro_amount}, #{pro_buy}, #{pro_disprice}, #{pro_publtell}, #{pro_publemail})        
</insert>

<!-- 검색조건 -->
<sql id="mysqlCriteria">
<trim prefix="where" prefixOverrides="OR">
<foreach collection="typeArr" item="type">
<trim prefix="OR">
<choose>
<when test="type == 'N'.toString()">
pro_name like concat('%',#{keyword},'%')
</when>
<when test="type == 'C'.toString()">
cate_code like concat('%',#{keyword},'%')
</when>
<when test="type == 'P'.toString()">
pro_publisher like concat('%',#{keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>
<!-- 검색조건 카운트용 -->
<sql id="countCriteria">
<trim suffix="and" prefixOverrides="OR">
<foreach collection="typeArr" item="type">
<trim prefix="OR">
<choose>
<when test="type == 'N'.toString()">
pro_name like concat('%',#{keyword},'%')
</when>
<when test="type == 'C'.toString()">
cate_code like concat('%',#{keyword},'%')
</when>
<when test="type == 'P'.toString()">
pro_publisher like concat('%',#{keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>
<!-- 검색조건추가 리스트 -->
<select id="pro_list" resultType="ProductVO" parameterType="com.food.basic.common.dto.Criteria">
select * from (
select
@rownum:=@rownum + 1 as rn, p.*
from product_t p, (select @rownum:=0) r
order by pro_num desc
) list 
<include refid="mysqlCriteria"></include>
limit #{amount} offset #{startList}
</select>

<select id="getTotalCount" resultType="int">
select count(*)
from product_t
where <include refid="countCriteria"></include>
pro_num > 0
</select>

<select id="pro_edit" resultType="ProductVO" parameterType="Integer">
select pro_num, cate_code, pro_name, pro_price, pro_discount, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate, pro_disprice, pro_publtell, pro_publemail
from product_t
where pro_num = #{pro_num}
</select>


<update id="pro_edit_ok" parameterType="ProductVO">
update product_t
set cate_code = #{cate_code}, pro_name = #{pro_name}, pro_price = #{pro_price}, pro_discount = #{pro_discount}, 
pro_publisher = #{pro_publisher}, pro_content = #{pro_content}, pro_up_folder = #{pro_up_folder}, 
pro_img = #{pro_img}, pro_amount = #{pro_amount}, pro_buy = #{pro_buy}, pro_updatedate = now(), pro_disprice = #{pro_disprice}, pro_publtell = #{pro_publtell}, pro_publemail = #{pro_publemail}
where pro_num = #{pro_num}
</update>

<delete id="pro_delete" parameterType="Integer">
delete from product_t
where pro_num = #{pro_num}
</delete>

<update id="pro_checked_modify1" parameterType="map">
update product_t
set pro_price = #{pro_price}, pro_buy = #{pro_buy}, pro_discount = #{pro_discount}, pro_disprice = #{pro_disprice}
where pro_num = #{pro_num}
</update>

<update id="pro_checked_modify2" parameterType="list">
<foreach collection="list" item="item" separator=";">
update product_t
set pro_price = #{item.pro_price}, pro_buy = #{item.pro_buy}, pro_discount = #{item.pro_discount}, pro_disprice = #{item.pro_disprice}
where pro_num = #{item.pro_num}
</foreach>
</update>

<select id="pro_detail" parameterType="int" resultType="ProductVO">
select pro_num, cate_code, pro_name, pro_price, pro_discount, pro_disprice, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate, pro_publtell, pro_publemail
from product_t
where pro_num = #{pro_num}
</select>

</mapper>
```
</details>
<details><summary>pro_list.html script
</summary>

```js
<script>
$(document).ready(function(){
  //1차 카테고리 선택
  $("#btn_firstCategory").on("change", function(){
    let cate_code = $("#btn_firstCategory").val();

    //console.log("cate_code", cate_code);

    //2차 카테고리 주소
    let url = "/admin/category/secondcategory/" + cate_code;

	//배포시
	//let url = "admin/category/secondcategory/" + cate_code;

    $.getJSON(url, function(secondcategory_result) {
      let btn_secondCategory = $("#btn_secondCategory"); //2차 카테고리 셀렉트 태그 참조
      let optionStr = "";

      for(let i=0; i<secondcategory_result.length; i++) {
        optionStr += "<option value='" + secondcategory_result[i].cate_code + "'>" + secondcategory_result[i].cate_name + "</option>";

      }
      btn_secondCategory.find("option").remove();
      btn_secondCategory.append("<option>2차 카테고리 선택</option>");
      btn_secondCategory.append(optionStr);
    });
  });
  		let actionForm = $("#actionForm");


      //페이지 번호 클릭시 이전 1 2 3 4 5 다음 actionForm을 사용
	  $(".movepage").on("click", function(e){
		e.preventDefault(); //a태그의 href기능 제거
		
		//클릭한 페이지번호 작업
		$("input[name='pageNum']").val($(this).attr("href"));
		//주소변경
		actionForm.attr("action", "/admin/product/pro_list");
		actionForm.submit();
	  });
	  //수정버튼 클릭시 name="btn_pro_edit"
	  $("button[name='btn_pro_edit']").on("click", function(){
		let pro_num = $(this).data("pro_num");
		//뒤로버튼 클릭시 발생하는 문제 방지 목적
		actionForm.find("input[name='pro_num']").remove();

		//console.log("상품코드", pro_num);

		//자바스크립트 문법 : string template, 백틱에 문자열과 변수를 함께 사용 가능한 문법
		let str = `<input type="hidden" name="pro_num" id="pro_num" value="${pro_num}"/>`;
		console.log(str);

		actionForm.append(`<input type="hidden" name="pro_num" id="pro_num" value="${pro_num}"/>`);
		actionForm.attr("method", "get");
		actionForm.attr("action", "/admin/product/pro_edit");

		actionForm.submit();
	  });
	  //삭제버튼 클릭시 name="btn_pro_del"
	  $("button[name='btn_pro_del']").on("click", function(){

		if(!confirm("상품을 삭제하겠습니까?")) return;

		let pro_num = $(this).data("pro_num");
		//뒤로버튼 클릭시 발생하는 문제 방지 목적
		actionForm.find("input[name='pro_num']").remove();

		console.log("상품코드", pro_num);

		//자바스크립트 문법 : string template, 백틱에 문자열과 변수를 함께 사용 가능한 문법
		let str = `<input type="hidden" name="pro_num" id="pro_num" value="${pro_num}"/>`;
		console.log(str);

		actionForm.append(`<input type="hidden" name="pro_num" id="pro_num" value="${pro_num}"/>`);
		actionForm.attr("method", "post");
		actionForm.attr("action", "/admin/product/pro_delete");

		actionForm.submit();
	  });
	  	//제목 checkBox 체크하기
	  	let isCheck = true;
		$("#checkAll").on("click", function(){

			//this.checked : 제목의 check 상태

			$("input[name='check']").prop("checked", this.checked);
			isCheck = this.checked;
		});
		//목록에서 데이터행 체크하기
		$("input[name='check']").on("click", function() {
			$("#checkAll").prop("checked", this.checked);

			$("input[name='check']").each(function() {
				if(!$(this).is(":checked")) {
					$("#checkAll").prop("checked", false);
				}

			});
		});
      //체크 수정상품1 id="btn_check_modify1"
	  	$("#btn_check_modify1").on("click", function(){
			//name이 check인 애들중 checked 된 애들
			if($("input[name='check']:checked").length == 0) {
				alert("수정할 상품을 체크하세요.");
				return;
			}
			//자바스크립트 배열문법
			let pro_num_arr = []; //체크된 상품코드들이 저장될 배열
			let pro_price_arr = []; //체크된 상품가격들이 저장될 배열
			let pro_discount_arr = []; //체크된 상품들의 할인율이 저장될 배열
			let pro_disprice_arr = []; //체크된 상품들의 할인가가 저장될 배열
			let pro_buy_arr = []; //체크된 상품진열정보들이 저장될 배열

			//체크된 상태를 접근
			$("input[name='check']:checked").each(function(){
				pro_num_arr.push($(this).val());
				pro_price_arr.push($(this).parent().parent().find("input[name='pro_price']").val());
				pro_discount_arr.push($(this).parent().parent().find("input[name='pro_discount']").val());
				pro_disprice_arr.push($(this).parent().parent().find("input[name='pro_disprice']").val());
				pro_buy_arr.push($(this).parent().parent().find("select[name='pro_buy']").val());
			});
			console.log("상품코드", pro_num_arr);
			console.log("상품가격", pro_price_arr);
			console.log("할인율", pro_discount_arr);
			console.log("할인가", pro_disprice_arr);
			console.log("상품진열", pro_buy_arr);

			$.ajax({
				url : '/admin/product/pro_checked_modify1',
				type : 'post',
				data : {pro_num_arr : pro_num_arr, pro_price_arr : pro_price_arr, pro_discount_arr : pro_discount_arr, pro_disprice_arr : pro_disprice_arr, pro_buy_arr : pro_buy_arr},
				dataType : 'text',
				success : function(result) {
					if(result == 'success') {
						alert("체크상품이 수정되었습니다.");
					}
				}
			});
	  });
	  //체크 수정상품2 id="btn_check_modify2"
	  	$("#btn_check_modify2").on("click", function(){
			//name이 check인 애들중 checked 된 애들
			if($("input[name='check']:checked").length == 0) {
				alert("수정할 상품을 체크하세요.");
				return;
			}
			//자바스크립트 배열문법
			let pro_num_arr = []; //체크된 상품코드들이 저장될 배열
			let pro_price_arr = []; //체크된 상품가격들이 저장될 배열
			let pro_discount_arr = []; //체크된 상품들의 할인율이 저장될 배열
			let pro_disprice_arr = []; //체크된 상품들의 할인가가 저장될 배열
			let pro_buy_arr = []; //체크된 상품진열정보들이 저장될 배열

			//체크된 상태를
			$("input[name='check']:checked").each(function(){
				pro_num_arr.push($(this).val());
				pro_price_arr.push($(this).parent().parent().find("input[name='pro_price']").val());
				pro_discount_arr.push($(this).parent().parent().find("input[name='pro_discount']").val());
				pro_disprice_arr.push($(this).parent().parent().find("input[name='pro_disprice']").val());
				pro_buy_arr.push($(this).parent().parent().find("select[name='pro_buy']").val());
			});
			console.log("상품코드", pro_num_arr);
			console.log("상품가격", pro_price_arr);
			console.log("할인율", pro_discount_arr);
			console.log("할인가", pro_disprice_arr);
			console.log("상품진열", pro_buy_arr);

			$.ajax({
				url : '/admin/product/pro_checked_modify2',
				type : 'post',
				data : {pro_num_arr : pro_num_arr, pro_price_arr : pro_price_arr, pro_discount_arr : pro_discount_arr, pro_disprice_arr : pro_disprice_arr, pro_buy_arr : pro_buy_arr},
				dataType : 'text',
				success : function(result) {
					if(result == 'success') {
						alert("체크상품이 수정되었습니다.");
					}
				}
			});
	  });

	  //상품가격에 할인율 적용후 할인가 출력하는 스크립트
	  $('.num_only').keyup(function () {
        this.value = this.value.replace(/[^0-9]/g,''); // input 박스에 숫자만 입력 가능하게한다

		//리스트 첫번째줄
        var pro_price0 = Number($("#pro_price0").val());
        var pro_discount0 = Number($("#pro_discount0").val());
        var pro_disfloor0 = pro_price0 * (1 - (pro_discount0 / 100));

		var pro_disprice0 = Math.floor(pro_disfloor0 / 10) * 10; // 1의 자리 소수점 이하로 보낸후 버림

        $("#pro_disprice0").val(pro_disprice0);

		//리스트 두번째줄
		var pro_price1 = Number($("#pro_price1").val());
        var pro_discount1 = Number($("#pro_discount1").val());
        var pro_disfloor1 = pro_price1 * (1 - (pro_discount1 / 100));

		var pro_disprice1 = Math.floor(pro_disfloor1 / 10) * 10;

        $("#pro_disprice1").val(pro_disprice1);

		//리스트 세번째줄
		var pro_price2 = Number($("#pro_price2").val());
        var pro_discount2 = Number($("#pro_discount2").val());
        var pro_disfloor2 = pro_price2 * (1 - (pro_discount2 / 100));

		var pro_disprice2 = Math.floor(pro_disfloor2 / 10) * 10;

        $("#pro_disprice2").val(pro_disprice2);

		//리스트 네번째줄
		var pro_price3 = Number($("#pro_price3").val());
        var pro_discount3 = Number($("#pro_discount3").val());
        var pro_disfloor3 = pro_price3 * (1 - (pro_discount3 / 100));

		var pro_disprice3 = Math.floor(pro_disfloor3 / 10) * 10;

        $("#pro_disprice3").val(pro_disprice3);

		//리스트 다섯번째줄
		var pro_price4 = Number($("#pro_price4").val());
        var pro_discount4 = Number($("#pro_discount4").val());
        var pro_disfloor4 = pro_price4 * (1 - (pro_discount4 / 100));

		var pro_disprice4 = Math.floor(pro_disfloor4 / 10) * 10;

        $("#pro_disprice4").val(pro_disprice4);
      });
      
});//ready 끝


      </script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/cd563ac5-96a8-40aa-b26a-f0dd4e4a219d" width="80%" height="80%"></p>
</details>

### 2. 상품 등록
- 상품을 쇼핑몰에 등록할 수 있다.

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

        //상품등록 폼
	@GetMapping("pro_insert")
	public void pro_insertForm(Model model) {
		
		List<AdminCategoryVO> cate_list = adminCategoryService.getFirstCategoryList();
		model.addAttribute("cate_list", cate_list);
	}
	
	//상품등록
	@PostMapping("pro_insert")
	public String pro_insertOk(ProductVO vo, MultipartFile uploadFile) throws Exception {
		
		//상품 이미지 업로드
		String dateFolder = FileManagerUtils.getDateFolder();
		String saveFileName = FileManagerUtils.uploadFile(uploadPath, dateFolder, uploadFile);
		
		vo.setPro_img(saveFileName);
		vo.setPro_up_folder(dateFolder);
		
		log.info("상품정보 : " + vo);
		
		//상품정보 db저장
		adminProductService.pro_insert(vo);
		
		return "redirect:/admin/product/pro_list";
	}
	
	//ckeditor 상품설명 이미지 업로드
	//ckeditor 업로드
	//MultipartFile 변수는 파일선택 버튼의 name= 참조
	//req : 클라이언트의 요청 정보를 가지고 있는 객체
	//res : 서버에서 클라이언트에게 보낼 정보를 응답하는 객체
	@PostMapping("/imageupload")
	public void imageupload(HttpServletRequest req, HttpServletResponse res, MultipartFile upload) {
		
		OutputStream out = null;
		PrintWriter printWriter = null; //서버에서 클라이언트에게 응답정보를 보낼때 사용 (업로드한 이미지정보를 브라우저에게 보내는 작업용도)
		
		try {
			String fileName = upload.getOriginalFilename(); //업로드할 클라이언트 파일 이름
			byte[] bytes = upload.getBytes(); //업로드할 파일의 바이트배열
			
			String ckUploadPath = uploadCKPath + fileName; //"C:\\Dev\\upload\\ckeditor\\" + "abc.gif"
			
			out = new FileOutputStream(ckUploadPath); //0byte 파일생성 
			out.write(bytes); //스트림의 공간에 업로드 할 파일의 바이트배열을 채운 상태
			out.flush(); //0byte에서 크기가 채워진 정상적인 파일로 인식
			
			//업로드 할 이미지파일에 대한 정보를 클라이언트에게 보내는 작업
			
			printWriter = res.getWriter();
			
			String fileUrl = "/admin/product/display/" + fileName;
			//String fileUrl = fileName;
			
			//CKeditor 4.12에서는 파일정보를 다음과 같이 만들어 보내야함.
			//{"fileName : "abc.gif", "uploaded" : 1, "url" : "/ckupload/abc.gif"}
			//{"fileName : "변수", "uploaded" : 1, "url" : "변수"}
			printWriter.println("{\"fileName\" :\"" + fileName + "\", \"uploaded\":1, \"url\":\"" + fileUrl + "\"}");
			printWriter.flush();
		} catch (Exception ex) {
			ex.printStackTrace();
		}finally {
			if(out != null) {
				try {
					out.close();
				} catch (Exception ex) {
					ex.printStackTrace();
				}
			}
			if(printWriter != null) printWriter.close();
		}
		
	}
	//<img src="매핑주소">
		@GetMapping("/display/{fileName}")
		public ResponseEntity<byte[]> getFile(@PathVariable("fileName")String fileName) {
			
			log.info("파일이미지 : " + fileName);
			
			ResponseEntity<byte[]> entity = null;
			
			try {
				entity = FileManagerUtils.getFile(uploadCKPath, fileName);
			} catch (Exception e) {
				
				e.printStackTrace();
			}

			return entity;
		}	
}
```
</details>
<details><summary>AdminProductMapper.java
</summary>

```java
public interface AdminProductMapper {
	
	//등록
	void pro_insert(ProductVO vo);
	//목록
	List<ProductVO> pro_list(Criteria cri);
	//총개수
	int getTotalCount(Criteria cri);
	//수정폼
	ProductVO pro_edit(Integer pro_num);
	//수정
	void pro_edit_ok(ProductVO vo);
	//삭제
	void pro_delete(Integer pro_num);
	//상세, 리뷰관리폼
	ProductVO pro_detail(int pro_num);
	//체크수정1
	void pro_checked_modify1(@Param("pro_num") Integer pro_num, @Param("pro_price") Integer pro_price, @Param("pro_discount") Integer pro_discount, @Param("pro_disprice") Integer pro_disprice, @Param("pro_buy") String pro_buy);
	//체크수정2
	void pro_checked_modify2(List<ProductDTO> pro_modify_list);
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
	
	private final AdminProductMapper adminProductMapper;
	
	public void pro_insert(ProductVO vo) {
		
		adminProductMapper.pro_insert(vo);
	}
	
	public List<ProductVO> pro_list(Criteria cri) {
		
		return adminProductMapper.pro_list(cri);
	}
	
	public int getTotalCount(Criteria cri) {
		
		return adminProductMapper.getTotalCount(cri);
	}
	
	public ProductVO pro_edit(Integer pro_num) {
		
		return adminProductMapper.pro_edit(pro_num);
	}
	
	public void pro_edit_ok(ProductVO vo) {
		
		adminProductMapper.pro_edit_ok(vo);
	}
	
	public void pro_delete(Integer pro_num) {
		
		adminProductMapper.pro_delete(pro_num);
	}
	//체크된 개수만큼 반복문이 동작되어 커넥션 객체수 만큼 진행이 되기때문에 성능적으로는 권장할 사항은 아니다.
	//다수의 사용자가 동시에 작업하면 성능에 문제가 생김
	//관리자의 경우 문제x
	public void pro_checked_modify1(List<Integer> pro_num_arr, List<Integer> pro_price_arr, List<Integer> pro_discount_arr, List<Integer> pro_disprice_arr, List<String> pro_buy_arr) {
		
		for(int i=0; i<pro_num_arr.size(); i++) {
			adminProductMapper.pro_checked_modify1(pro_num_arr.get(i), pro_price_arr.get(i), pro_discount_arr.get(i), pro_disprice_arr.get(i), pro_buy_arr.get(i));
		}
	}
	
	public void pro_checked_modify2(List<Integer> pro_num_arr, List<Integer> pro_price_arr, List<Integer> pro_discount_arr, List<Integer> pro_disprice_arr, List<String> pro_buy_arr) {
		
		List<ProductDTO> pro_modify_list = new ArrayList<>();
		
		for(int i=0; i<pro_num_arr.size(); i++) {
			ProductDTO productDTO = new ProductDTO(pro_num_arr.get(i), pro_price_arr.get(i), pro_discount_arr.get(i), pro_disprice_arr.get(i), pro_buy_arr.get(i));
			pro_modify_list.add(productDTO);
		}
		adminProductMapper.pro_checked_modify2(pro_modify_list);
	}
	//상품 상세정보
	public ProductVO pro_detail(int pro_num) {
		
		return adminProductMapper.pro_detail(pro_num);
	}
}
```
</details>
<details><summary>ProductDTO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
}
```
</details>
<details><summary>ProductVO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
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

<insert id="pro_insert" parameterType="com.food.basic.admin.product.ProductVO">
insert into product_t (pro_num, cate_code, pro_name, pro_price, pro_discount, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_disprice, pro_publtell, pro_publemail)
values (null, #{cate_code}, #{pro_name}, #{pro_price}, #{pro_discount}, #{pro_publisher}, #{pro_content}, #{pro_up_folder}, #{pro_img}, #{pro_amount}, #{pro_buy}, #{pro_disprice}, #{pro_publtell}, #{pro_publemail})        
</insert>

</mapper>
```
</details>
<details><summary>pro_insert.html script
</summary>

```js
<script>
$(document).ready(function(){
  //1차 카테고리 선택
  $("#btn_firstCategory").on("change", function(){
    let cate_code = $("#btn_firstCategory").val();

    //console.log("cate_code", cate_code);

    //2차 카테고리 주소
    let url = "/admin/category/secondcategory/" + cate_code;

    $.getJSON(url, function(secondcategory_result) {
      let btn_secondCategory = $("#btn_secondCategory"); //2차 카테고리 셀렉트 태그 참조
      let optionStr = "";

      for(let i=0; i<secondcategory_result.length; i++) {
        optionStr += "<option value='" + secondcategory_result[i].cate_code + "'>" + secondcategory_result[i].cate_name + "</option>";

      }
      btn_secondCategory.find("option").remove();
      btn_secondCategory.append("<option>2차 카테고리 선택</option>");
      btn_secondCategory.append(optionStr);
    });
  });
      //파일 첨부시 이미지 미리보기
      $("#uploadFile").on("change", function(e) {
        let file = e.target.files[0];

        let reader = new FileReader();
        reader.readAsDataURL(file);

        reader.onload = function(e) {
          $("#img_preview").attr("src", e.target.result);
        }
      });
   // ckeditor 환경설정. 자바스크립트 Ojbect문법
	    var ckeditor_config = {
	            resize_enabled : true,
	            enterMode : CKEDITOR.ENTER_BR,
	            shiftEnterMode : CKEDITOR.ENTER_P,
	            toolbarCanCollapse : true,
	            removePlugins : "elementspath", 
	            //업로드 탭기능추가 속성. CKEditor에서 파일업로드해서 서버로 전송클릭하면 , 이 주소가 동작된다.
	            filebrowserUploadUrl: '/admin/product/imageupload' 
	    }
	
	    CKEDITOR.replace("pro_content", ckeditor_config);
	
	    console.log("ckediotr 버전: ", CKEDITOR.version); // ckeditor버전 : 4.12.1 (Standard)
      
      //상품가격에 할인율 적용후 할인가 출력하는 스크립트
      $('.num_only').keyup(function () {
        this.value = this.value.replace(/[^0-9]/g,''); // input 박스에 숫자만 입력 가능하게한다

        var pro_price = Number($('#pro_price').val());
        var pro_discount = Number($('#pro_discount').val());
        var pro_disprice = pro_price * (1 - (pro_discount / 100));

        $('#pro_disprice').val(pro_disprice);
      });
      
});//ready 끝


      </script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/a0be0c0f-b6fa-4712-b9a0-ebe94d8c5b91" width="80%" height="80%"></p>
</details>

### 3. 상품 상세 정보
- 등록한 상품의 정보와 리뷰를 확인할 수 있다.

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

        //상품 상세 + 리뷰관리폼
		@GetMapping("pro_detail")
		public void pro_detail(int pro_num, Model model) throws Exception {
			
			log.info("상품코드 : " + pro_num);
			
			//db연동
			ProductVO vo = adminProductService.pro_detail(pro_num);
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
			
			model.addAttribute("product", vo);
		}	
}
```
</details>
<details><summary>AdminProductMapper.java
</summary>

```java
public interface AdminProductMapper {
	
	//등록
	void pro_insert(ProductVO vo);
	//목록
	List<ProductVO> pro_list(Criteria cri);
	//총개수
	int getTotalCount(Criteria cri);
	//수정폼
	ProductVO pro_edit(Integer pro_num);
	//수정
	void pro_edit_ok(ProductVO vo);
	//삭제
	void pro_delete(Integer pro_num);
	//상세, 리뷰관리폼
	ProductVO pro_detail(int pro_num);
	//체크수정1
	void pro_checked_modify1(@Param("pro_num") Integer pro_num, @Param("pro_price") Integer pro_price, @Param("pro_discount") Integer pro_discount, @Param("pro_disprice") Integer pro_disprice, @Param("pro_buy") String pro_buy);
	//체크수정2
	void pro_checked_modify2(List<ProductDTO> pro_modify_list);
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
	
	private final AdminProductMapper adminProductMapper;
	
	public void pro_insert(ProductVO vo) {
		
		adminProductMapper.pro_insert(vo);
	}
	
	public List<ProductVO> pro_list(Criteria cri) {
		
		return adminProductMapper.pro_list(cri);
	}
	
	public int getTotalCount(Criteria cri) {
		
		return adminProductMapper.getTotalCount(cri);
	}
	
	public ProductVO pro_edit(Integer pro_num) {
		
		return adminProductMapper.pro_edit(pro_num);
	}
	
	public void pro_edit_ok(ProductVO vo) {
		
		adminProductMapper.pro_edit_ok(vo);
	}
	
	public void pro_delete(Integer pro_num) {
		
		adminProductMapper.pro_delete(pro_num);
	}
	//체크된 개수만큼 반복문이 동작되어 커넥션 객체수 만큼 진행이 되기때문에 성능적으로는 권장할 사항은 아니다.
	//다수의 사용자가 동시에 작업하면 성능에 문제가 생김
	//관리자의 경우 문제x
	public void pro_checked_modify1(List<Integer> pro_num_arr, List<Integer> pro_price_arr, List<Integer> pro_discount_arr, List<Integer> pro_disprice_arr, List<String> pro_buy_arr) {
		
		for(int i=0; i<pro_num_arr.size(); i++) {
			adminProductMapper.pro_checked_modify1(pro_num_arr.get(i), pro_price_arr.get(i), pro_discount_arr.get(i), pro_disprice_arr.get(i), pro_buy_arr.get(i));
		}
	}
	
	public void pro_checked_modify2(List<Integer> pro_num_arr, List<Integer> pro_price_arr, List<Integer> pro_discount_arr, List<Integer> pro_disprice_arr, List<String> pro_buy_arr) {
		
		List<ProductDTO> pro_modify_list = new ArrayList<>();
		
		for(int i=0; i<pro_num_arr.size(); i++) {
			ProductDTO productDTO = new ProductDTO(pro_num_arr.get(i), pro_price_arr.get(i), pro_discount_arr.get(i), pro_disprice_arr.get(i), pro_buy_arr.get(i));
			pro_modify_list.add(productDTO);
		}
		adminProductMapper.pro_checked_modify2(pro_modify_list);
	}
	//상품 상세정보
	public ProductVO pro_detail(int pro_num) {
		
		return adminProductMapper.pro_detail(pro_num);
	}
}
```
</details>
<details><summary>ProductDTO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
}
```
</details>
<details><summary>ProductVO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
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
<select id="pro_detail" parameterType="int" resultType="ProductVO">
select pro_num, cate_code, pro_name, pro_price, pro_discount, pro_disprice, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate, pro_publtell, pro_publemail
from product_t
where pro_num = #{pro_num}
</select>

</mapper>
```
</details>
<details><summary>pro_detail.html script
</summary>

```js
<th:block layout:fragment="script">  
  <script src="https://code.jquery.com/ui/1.13.3/jquery-ui.js"></script>
  <script th:inline="javascript">
$(document).ready(function(){
  $("#pro_info").tabs();

  //상품후기, 페이징정보 호출 작업
  let reviewPage = 1; //첫번째 페이지
  let url = "/admin/review/re_list/" + [[${product.pro_num}]] + "/" + reviewPage;

  //console.log("상품후기주소", url);

  getReviewList(url);

  //ajax 주소요청
  function getReviewList(url) {
    $.getJSON(url, function(reviewlist){

      print_reviewlist(reviewlist.re_list, $("#review_list"), $("#review-template"));
      print_paging(reviewlist.pageMaker, $("#review_paging"));
    });
  }
  //핸들바 템플릿 : 상품후기 ui작업
  let print_reviewlist = function(reviewData, target, template) {
    let templateObj = Handlebars.compile(template.html()); //템플릿 문법검사 및 참조
    let reviewHtml = templateObj(reviewData);
    target.children().remove();
    target.append(reviewHtml);
  }
  //페이징 ui작업 - 로직으로 작업 pageData = pageMaker
  let print_paging = function(pageData, target) {
    let str = `<nav aria-label="Page navigation example" class="nav justify-content-center">`;
      str += `<ul class="pagination">`;
    
    //이전 표시여부
    if(pageData.prev) {
      str += `<li class="page-item">`;
      str += `<a class="page-link" href="${pageData.startPage - 1}" aria-label="Previous">`;
      str += `<span aria-hidden="true">&laquo;</span>`;
      str += ` </a>`;
    }

    //번호 표시
    for(let i=pageData.startPage; i<=pageData.endPage; i++) {
      let className = pageData.cri.pageNum == i ? 'active' : '';
      str += `<li class="page-item ${className}"><a class="page-link" href="${i}">${i}</a></li>`;
    }

    //다음 표시여부
    if(pageData.next) {
      str += `<li class="page-item">`;
      str += `<a class="page-link" href="${pageData.endPage + 1}" aria-label="Next">`;
      str += `<span aria-hidden="true">&raquo;</span>`;
      str += ` </a>`;
    }
    target.html(str);
  }

  //핸들바 함수 : 평점
  Handlebars.registerHelper("displayStar", function(rating){
    let star = "";
    switch(rating) {
      case 1 :
        star = "★☆☆☆☆";
        break;
      case 2 :
        star = "★★☆☆☆";
        break;
      case 3 :
        star = "★★★☆☆";
        break;
      case 4 :
        star = "★★★★☆";
        break;
      case 5 :
        star = "★★★★★";
        break;
    }
    return star;
  });
  //핸들바 함수 : 날짜 포맷 2024/07/10
  Handlebars.registerHelper("convertDate", function(re_date){
    const d = new Date(re_date);
    let year = d.getFullYear();
    let month = d.getMonth() + 1;
    let date = d.getDate();
    let hour = d.getHours();
    let minute = d.getMinutes();

    return `${year}/${month}/${date} ${hour}:${minute}`;
  });
  //핸들바 함수 : 자세히, 삭제버튼 표시
  Handlebars.registerHelper("authControlView", function(re_code){
			
    let str = "";

      str += `<button type="button" name="btn_review_detail_modal" class="btn btn-link" data-re_code="${re_code}">자세히보기</button>`
      str += `<button type="button" name="btn_review_delete" class="btn btn-link" data-re_code="${re_code}">삭제</button>`
      
      return new Handlebars.SafeString(str);   
  });

  //핸들바 인덱스+1 만들기
  Handlebars.registerHelper("counter", function (index){
    return index + 1;
  });
  
  //페이지 클릭 이벤트
  $("#review_paging").on("click", "nav ul.pagination a", function(e){
    e.preventDefault();
    reviewPage = $(this).attr("href"); //선택한 페이지번호

    url = "/review/re_list/" + [[${product.pro_num}]] + "/" + reviewPage;

    getReviewList(url);
  });

  //리뷰 상세보기 모달
  $("div#review_list").on("click", "button[name='btn_review_detail_modal']" , function(){
			
    let re_code = $(this).data("re_code");

    $("#btn_review_modal_delete").attr("data-re_code", re_code)

    $.ajax({
      url : '/admin/review/review_detail/' + re_code,
      headers : {
        "Content-Type" : "application/json", "X-HTTP-Method-Override" : "GET"
      },
      type : 'get',
      dataType : 'json',
      success : function(result) {
        console.log(result);

        //모달 내용에 리뷰 출력
        $("#re_title_detail").val(result.re_title);
        $("#re_content_detail").val(result.re_content);
        $("#re_code_detail").val(result.re_code); //input type="hidden"
        $("#re_rate_detail").val(result.re_rate);
        //$("#re_img_detail").attr("src", result.re_img);

        //평점 출력
        let re_rate = $("#re_rate_detail").val();
        
          if(re_rate == 5) {
          $("p#star_re_rate_detail").text("★★★★★");
        } else if(re_rate == 4) {
          $("p#star_re_rate_detail").text("★★★★☆");
        } else if(re_rate == 3) {
          $("p#star_re_rate_detail").text("★★★☆☆");
        } else if(re_rate == 2) {
          $("p#star_re_rate_detail").text("★★☆☆☆");
        } else {
          $("p#star_re_rate_detail").text("★☆☆☆☆");
        }
        
        
        
        //모달 보여주기
        $("#review_detail_modal").modal('show');	
      }
    });
  });

  		//취소버튼으로 비우기
      $("button#btn_review_close").on("click", function(){
        //$("#re_title").val("");
        //$("#re_content").val("");
        //$("#uploadFile").val("");
        //$("#re_img").attr("src", "");
        $("#review_form")[0].reset();	
      });
      //닫기버튼으로 비우기
      $('.modal').on('hidden.bs.modal', function() {
        $("#review_form")[0].reset();
      });

      //리뷰 삭제
		$("div#review_list").on("click", "button[name='btn_review_delete']", function(){
			if(!confirm("리뷰를 삭제하시겠습니까?")) return;
			let re_code = $(this).data("re_code");

			$.ajax({
				url : '/admin/review/review_delete/' + re_code,
				//브라우저는 get post 지원
				//rest api에서는 get post delete put patch 지원
				//스프링 컨트롤러에서 rest api 매핑주소로 설정시
				//아래와 같이"X-HTTP-Method-Override" : "요청방식" 으로 코드를 구성해줘야 정상적으로 주소 호출 가능해짐
				headers : {
					"Content-Type" : "application/json", "X-HTTP-Method-Override" : "DELETE"
				},
				type : 'delete',
				dataType : 'text',
				success : function(result) {
					alert("리뷰삭제완료");
					getReviewList(url); //상품후기목록과 페이징 정보를 갱신
				}
			});
		});

    //리뷰 상세창에서 삭제
    $("div#modal_button").on("click", "button[name='btn_review_modal_delete']", function(){
			if(!confirm("리뷰를 삭제하시겠습니까?")) return;
			let re_code = $(this).data("re_code");

			$.ajax({
				url : '/admin/review/review_delete/' + re_code,
				//브라우저는 get post 지원
				//rest api에서는 get post delete put patch 지원
				//스프링 컨트롤러에서 rest api 매핑주소로 설정시
				//아래와 같이"X-HTTP-Method-Override" : "요청방식" 으로 코드를 구성해줘야 정상적으로 주소 호출 가능해짐
				headers : {
					"Content-Type" : "application/json", "X-HTTP-Method-Override" : "DELETE"
				},
				type : 'delete',
				dataType : 'text',
				success : function(result) {
					alert("리뷰삭제완료");
          //삭제 후 모달창 비우기
					$("#re_title_detail").val("");
					$("#re_content_detail").val("");
          $("#re_rate_detail").val("");
					$("#review_detail_modal").modal('hide');
					getReviewList(url); //상품후기목록과 페이징 정보를 갱신
				}
			});
		});
});//ready 끝


      </script>
    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/aab02a93-53dd-4d26-8b03-851d8ffa539e" width="80%" height="80%"></p>
<p><img src="https://github.com/user-attachments/assets/c9bb152d-23fe-4f9b-8aa6-98f198d2b039" width="80%" height="80%"></p>
<p><img src="https://github.com/user-attachments/assets/ee346137-7a5c-4873-956a-706d81f94636" width="80%" height="80%"></p>
</details>

### 4. 상품 수정
- 내가 등록한 상품의 정보를 수정할 수 있다.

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

        //상품수정 폼
		@GetMapping("pro_edit")
		public void pro_edit(@ModelAttribute("cri") Criteria cri, Integer pro_num, Model model) throws Exception {
			
			//1차 카테고리 목록
			List<AdminCategoryVO> cate_list = adminCategoryService.getFirstCategoryList();
			model.addAttribute("cate_list", cate_list);
			
			//2차 카테고리
			//model이름 : productVO
			ProductVO vo = adminProductService.pro_edit(pro_num);
			
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
			model.addAttribute("productVO", vo);
			
			//1차 카테고리
			int cate_code = vo.getCate_code();
			int cate_pcode = adminCategoryService.getFirstCategoryBySecondCategory(cate_code).getCate_pcode();
			model.addAttribute("cate_pcode", cate_pcode);
			
			//2차 카테고리 목록
			model.addAttribute("sub_cate_list", adminCategoryService.getSecondCategoryList(cate_pcode));
			
		}
		//상품수정하기
		@PostMapping("pro_edit")
		public String pro_edit_ok(ProductVO vo, MultipartFile uploadFile, Criteria cri, RedirectAttributes rttr) throws Exception {
			
			log.info("상품수정정보 : " + vo);
			
			//상품 이미지 변경(업로드) 유무
			if(!uploadFile.isEmpty()) {
				//상품 기존 이미지삭제
				FileManagerUtils.delete(uploadPath, vo.getPro_up_folder(), vo.getPro_img(), "image");
				//변경이미지 업로드
				String dateFolder = FileManagerUtils.getDateFolder();
				String saveFileName = FileManagerUtils.uploadFile(uploadPath, dateFolder, uploadFile);
				//새로운 파일명, 날짜폴더명
				vo.setPro_img(saveFileName);
				vo.setPro_up_folder(dateFolder);
				
				
			}
			//db저장(update)
			adminProductService.pro_edit_ok(vo);
			
			return "redirect:/admin/product/pro_list" + cri.getListLink();
		}	
}
```
</details>
<details><summary>AdminProductMapper.java
</summary>

```java
public interface AdminProductMapper {
	
	//등록
	void pro_insert(ProductVO vo);
	//목록
	List<ProductVO> pro_list(Criteria cri);
	//총개수
	int getTotalCount(Criteria cri);
	//수정폼
	ProductVO pro_edit(Integer pro_num);
	//수정
	void pro_edit_ok(ProductVO vo);
	//삭제
	void pro_delete(Integer pro_num);
	//상세, 리뷰관리폼
	ProductVO pro_detail(int pro_num);
	//체크수정1
	void pro_checked_modify1(@Param("pro_num") Integer pro_num, @Param("pro_price") Integer pro_price, @Param("pro_discount") Integer pro_discount, @Param("pro_disprice") Integer pro_disprice, @Param("pro_buy") String pro_buy);
	//체크수정2
	void pro_checked_modify2(List<ProductDTO> pro_modify_list);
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
	
	//등록
	void pro_insert(ProductVO vo);
	//목록
	List<ProductVO> pro_list(Criteria cri);
	//총개수
	int getTotalCount(Criteria cri);
	//수정폼
	ProductVO pro_edit(Integer pro_num);
	//수정
	void pro_edit_ok(ProductVO vo);
	//삭제
	void pro_delete(Integer pro_num);
	//상세, 리뷰관리폼
	ProductVO pro_detail(int pro_num);
	//체크수정1
	void pro_checked_modify1(@Param("pro_num") Integer pro_num, @Param("pro_price") Integer pro_price, @Param("pro_discount") Integer pro_discount, @Param("pro_disprice") Integer pro_disprice, @Param("pro_buy") String pro_buy);
	//체크수정2
	void pro_checked_modify2(List<ProductDTO> pro_modify_list);
}
```
</details>
<details><summary>ProductDTO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
}
```
</details>
<details><summary>ProductVO.java
</summary>

```java
@AllArgsConstructor
@Data
public class ProductDTO {
	private Integer pro_num;
	private int pro_price;
	private int pro_discount;
	private int pro_disprice;
	private String pro_buy;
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
<select id="pro_edit" resultType="ProductVO" parameterType="Integer">
select pro_num, cate_code, pro_name, pro_price, pro_discount, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate, pro_disprice, pro_publtell, pro_publemail
from product_t
where pro_num = #{pro_num}
</select>


<update id="pro_edit_ok" parameterType="ProductVO">
update product_t
set cate_code = #{cate_code}, pro_name = #{pro_name}, pro_price = #{pro_price}, pro_discount = #{pro_discount}, 
pro_publisher = #{pro_publisher}, pro_content = #{pro_content}, pro_up_folder = #{pro_up_folder}, 
pro_img = #{pro_img}, pro_amount = #{pro_amount}, pro_buy = #{pro_buy}, pro_updatedate = now(), pro_disprice = #{pro_disprice}, pro_publtell = #{pro_publtell}, pro_publemail = #{pro_publemail}
where pro_num = #{pro_num}
</update>

</mapper>
```
</details>
<details><summary>pro_edit.html script
</summary>

```js
<th:block layout:fragment="script">  
    <script>
$(document).ready(function(){
  //1차 카테고리 선택
  $("#btn_firstCategory").on("change", function(){
    let cate_code = $("#btn_firstCategory").val();

    //console.log("cate_code", cate_code);

    //2차 카테고리 주소
    let url = "/admin/category/secondcategory/" + cate_code;

    $.getJSON(url, function(secondcategory_result) {
      let btn_secondCategory = $("#btn_secondCategory"); //2차 카테고리 셀렉트 태그 참조
      let optionStr = "";

      for(let i=0; i<secondcategory_result.length; i++) {
        optionStr += "<option value='" + secondcategory_result[i].cate_code + "'>" + secondcategory_result[i].cate_name + "</option>";

      }
      btn_secondCategory.find("option").remove();
      btn_secondCategory.append("<option>2차 카테고리 선택</option>");
      btn_secondCategory.append(optionStr);
    });
  });
      //파일 첨부시 이미지 미리보기
      $("#uploadFile").on("change", function(e) {
        let file = e.target.files[0];

        let reader = new FileReader();
        reader.readAsDataURL(file);

        reader.onload = function(e) {
          $("#img_preview").attr("src", e.target.result);
        }
      });
   // ckeditor 환경설정. 자바스크립트 Ojbect문법
	    var ckeditor_config = {
	            resize_enabled : true,
	            enterMode : CKEDITOR.ENTER_BR,
	            shiftEnterMode : CKEDITOR.ENTER_P,
	            toolbarCanCollapse : true,
	            removePlugins : "elementspath", 
	            //업로드 탭기능추가 속성. CKEditor에서 파일업로드해서 서버로 전송클릭하면 , 이 주소가 동작된다.
	            filebrowserUploadUrl: '/admin/product/imageupload' 
	    }
	
	    CKEDITOR.replace("pro_content", ckeditor_config);
	
	    console.log("ckediotr 버전: ", CKEDITOR.version); // ckeditor버전 : 4.12.1 (Standard)

      //상품가격에 할인율 적용후 할인가 출력하는 스크립트
      $('.num_only').keyup(function () {
        this.value = this.value.replace(/[^0-9]/g,''); // input 박스에 숫자만 입력 가능하게한다

        var pro_price = Number($('#pro_price').val());
        var pro_discount = Number($('#pro_discount').val());
        var pro_disprice = pro_price * (1 - (pro_discount / 100));

        $('#pro_disprice').val(pro_disprice);
      });
      
});//ready 끝


      </script>
    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/f1519abe-4fba-4f1c-a9c2-4f3631151fa7" width="80%" height="80%"></p>
</details>

