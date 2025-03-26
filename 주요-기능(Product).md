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

### 2. 상품 상세 페이지
- 상품의 상세 정보, 판매자 정보, 상품 후기 각 탭을 클릭하면 내용을 보여줌
- 상품 후기 작성, 수정, 삭제는 로그인 시 사용 가능
- 사용자가 정한 수량 만큼 구매하거나 장바구니에 저장 가능
- 상품 후기 목록은 핸들바 템플릿으로 구현
- 현재 로그인한 아이디와 후기를 남긴 아이디가 같을 경우 수정, 삭제 버튼 노출
- 작성 버튼을 누르면 후기 작성 모달을 띄움
- 자세히보기 클릭시 후기 내용을 보여주는 모달을 띄움
- 수정 클릭시 작성한 내용을 수정할 수 있는 모달을 띄움
- 삭제 버튼 클릭시 리뷰 삭제 후 목록 갱신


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

        //상품화면
	@GetMapping("pro_detail")
	public void pro_detail(int pro_num, Model model) throws Exception {
		
		log.info("상품코드 : " + pro_num);
		
		//db연동
		ProductVO vo = productService.pro_detail(pro_num);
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
        
        public ProductVO pro_detail(int pro_num) {
		
		return productMapper.pro_detail(pro_num);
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
<select id="pro_detail" parameterType="int" resultType="ProductVO">
select pro_num, cate_code, pro_name, pro_price, pro_discount, pro_disprice, pro_publisher, pro_content, pro_up_folder, pro_img, pro_amount, pro_buy, pro_date, pro_updatedate, pro_publtell, pro_publemail
from product_t
where pro_num = #{pro_num}
</select>
</mapper>
```
</details>
<details><summary>ReviewController.java
</summary>

```java
@RequestMapping("/review/*")
@RequiredArgsConstructor
@Slf4j
@RestController
public class ReviewController {
	
	private final ReviewService reviewService;
	
        //리뷰목록
	@GetMapping("/re_list/{pro_num}/{page}")
	public ResponseEntity<Map<String, Object>> re_list(@PathVariable("pro_num")int pro_num, @PathVariable("page")int page) throws Exception {
		ResponseEntity<Map<String, Object>> entity = null;
		
		Map<String, Object> map = new HashMap<>();
		//후기 목록
		Criteria cri = new Criteria();
		cri.setAmount(8);
		cri.setPageNum(page);
		List<ReviewVO> re_list = reviewService.re_list(pro_num, cri);
		
		//페이징 정보
		int re_count = reviewService.re_count(pro_num);
		PageDTO pageMaker = new PageDTO(cri, re_count);
		
		map.put("re_list", re_list);
		map.put("pageMaker", pageMaker);
		
		entity = new ResponseEntity<Map<String,Object>>(map, HttpStatus.OK);
				
		return entity;
		
	}
	
	//상품후기 저장 consumes : 클라이언트에서 보내오는 값의 포맷(MIME)
	@PostMapping(value = "/review_save", consumes = {"application/json"}, produces = {MediaType.TEXT_PLAIN_VALUE})
	public ResponseEntity<String> review_save(@RequestBody ReviewVO vo, HttpSession session, MultipartFile uploadFile) throws Exception {
		
		String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
		vo.setU_id(u_id);

		log.info("상품리뷰데이터 : " + vo);
		
		//리뷰 db저장
		reviewService.review_save(vo);
		
		ResponseEntity<String> entity = null;
		entity = new ResponseEntity<String>("success", HttpStatus.OK);
		
		return entity;
	}
	
	//리뷰삭제
	@DeleteMapping("/review_delete/{re_code}")
	public ResponseEntity<String> review_delete(@PathVariable("re_code") Long re_code) throws Exception {
		
		log.info("장바구니코드 : " + re_code);
		ResponseEntity<String> entity = null;
		reviewService.review_delete(re_code);
		
		entity = new ResponseEntity<String>("success", HttpStatus.OK);
		
		return entity;
	}
	
	//리뷰수정폼
	@GetMapping("/review_modify/{re_code}")
	public ResponseEntity<ReviewVO> review_modify(@PathVariable("re_code") Long re_code) throws Exception {
		
		log.info("장바구니코드 : " + re_code);
		ResponseEntity<ReviewVO> entity = null;
		 
		reviewService.review_modify(re_code);
		
		
		entity = new ResponseEntity<ReviewVO>(reviewService.review_modify(re_code), HttpStatus.OK);
		
		return entity;
	}
	
	//리뷰수정
	@PutMapping("/review_modify")
	public ResponseEntity<String> review_update(@RequestBody ReviewVO vo, MultipartFile uploadFile) throws Exception {
		ResponseEntity<String> entity = null;
		
		reviewService.review_update(vo);
		entity = new ResponseEntity<String>("success", HttpStatus.OK);
		
		return entity;
	}
	
	//리뷰상세폼
	@GetMapping("/review_detail/{re_code}")
	public ResponseEntity<ReviewVO> review_detail(@PathVariable("re_code") Long re_code) throws Exception {
		
		log.info("장바구니코드 : " + re_code);
		ResponseEntity<ReviewVO> entity = null;
		//ReviewVO vo = 
		reviewService.review_detail(re_code);
		//vo.setRe_up_folder(vo.getRe_up_folder().replace("\\", "/"));
		
		entity = new ResponseEntity<ReviewVO>(reviewService.review_detail(re_code), HttpStatus.OK);
		
		return entity;
	}

}
```
</details>
<details><summary>ReviewMapper.java
</summary>

```java
public interface ReviewMapper {
        
        List<ReviewVO> re_list(@Param("pro_num")Integer pro_num, @Param("cri") Criteria cri);
	
	int re_count(Integer pro_num);
	
	void review_save(ReviewVO vo);
	
	void review_delete(Long re_code);
	//리뷰 수정폼
	ReviewVO review_modify(Long re_code);
	//리뷰 수정
	void review_update(ReviewVO vo);
	
	ReviewVO review_detail(Long re_code);
}
```
</details>
<details><summary>ReviewService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class ReviewService {
	
	private final ReviewMapper reviewMapper;

        public List<ReviewVO> re_list(Integer pro_num, Criteria cri) {
		
		return reviewMapper.re_list(pro_num, cri);
	}
	
	public int re_count(Integer pro_num) {
		
		return reviewMapper.re_count(pro_num);
	}
	
	public void review_save(ReviewVO vo) {
		
		reviewMapper.review_save(vo);
	}
	
	public void review_delete(Long re_code) {
		
		reviewMapper.review_delete(re_code);
	}
	
	public ReviewVO review_modify(Long re_code) {
		
		return reviewMapper.review_modify(re_code);
	}
	
	public void review_update(ReviewVO vo) {
		
		reviewMapper.review_update(vo);
	}
	
	public ReviewVO review_detail(Long re_code) {
		
		return reviewMapper.review_detail(re_code);
	}

}
```
</details>
<details><summary>ReviewMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.review.ReviewMapper">
<select id="re_list" parameterType="map" resultType="com.food.basic.review.ReviewVO">
select pro_num, re_code, re_title, re_content, re_date, u_id, re_rate
from(
select
@rownum := @rownum + 1 as rn, pro_num, re_code, re_title, re_content, re_date, u_id, re_rate
from review_t, (select @rownum := 0) r order by re_code desc) list

where pro_num = #{pro_num}
limit #{cri.amount} offset #{cri.startList}
</select>

<select id="re_count" parameterType="int" resultType="int">
select count(*)
from review_t
where pro_num = #{pro_num}
</select>

<insert id="review_save" parameterType="com.food.basic.review.ReviewVO">
insert into review_t(re_code, u_id, pro_num, re_title, re_content, re_rate)
values(null, #{u_id}, #{pro_num}, #{re_title}, #{re_content}, #{re_rate})
</insert>

<delete id="review_delete" parameterType="Long">
delete from review_t
where re_code = #{re_code}
</delete>

<select id="review_modify" parameterType="Long" resultType="com.food.basic.review.ReviewVO">
select re_code, u_id, pro_num, re_title, re_content, re_rate, re_date
from review_t
where re_code = #{re_code}
</select>

<update id="review_update" parameterType="com.food.basic.review.ReviewVO">
update review_t
set re_title = #{re_title}, re_content = #{re_content}, re_rate = #{re_rate}, re_date = now()
where re_code = #{re_code}
</update>

<select id="review_detail" parameterType="Long" resultType="com.food.basic.review.ReviewVO">
select re_code, u_id, pro_num, re_title, re_content, re_rate, re_date
from review_t
where re_code = #{re_code}
</select>
</mapper>
```
</details>

<details><summary>pro_detail.html script
</summary>

```js
<script src="https://code.jquery.com/ui/1.13.3/jquery-ui.js"></script>
	<script th:inline="javascript">

			var loginStatus = /*[[${session.login_status}]]*/;
			var kakaoStatus = /*[[${session.kakao_status}]]*/;
			var naverStatus = /*[[${session.naver_status}]]*/;


		$(document).ready(function(){
			$("#pro_info").tabs();
			
		$("button#btn_cart_add").on("click", function(){
			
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
					}
				}
			});
			}
		});
		
		//상품후기, 페이징정보 호출 작업
		let reviewPage = 1; //첫번째 페이지
		let url = "/review/re_list/" + [[${product.pro_num}]] + "/" + reviewPage;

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
		//핸들바 함수 : 작성자와 로그인 사용자가 일치되는 경우 수정, 삭제버튼 표시
		Handlebars.registerHelper("authControlView", function(u_id, re_code){
			
			let loginVO = /*[[${session.login_status}]]*/;
			
			let loginId = "";

			let str = "";

			if(loginVO !== null) {
				loginId = /*[[${session.login_status == null ? '' : session.login_status.u_id}]]*/;
			}

			
			if(loginVO !== null && loginId == u_id) {
				str += `<button type="button" name="btn_review_detail_modal" class="btn btn-link" data-re_code="${re_code}">자세히보기</button>`
				str += `<button type="button" name="btn_review_edit" class="btn btn-link" data-re_code="${re_code}">수정</button>`
				str += `<button type="button" name="btn_review_delete" class="btn btn-link" data-re_code="${re_code}">삭제</button>`
			
				return new Handlebars.SafeString(str);
			}else{
				str += `<button type="button" name="btn_review_detail_modal" class="btn btn-link" data-re_code="${re_code}">자세히보기</button>`
				return new Handlebars.SafeString(str);
			}

			
		});
		
		//페이지 클릭 이벤트
		$("#review_paging").on("click", "nav ul.pagination a", function(e){
			e.preventDefault();
			reviewPage = $(this).attr("href"); //선택한 페이지번호

			url = "/review/re_list/" + [[${product.pro_num}]] + "/" + reviewPage;

			getReviewList(url);
		});

		//상품후기 modal
		$("#btn_review_modal").on("click", function(){

			if(loginStatus == null && kakaoStatus == null && naverStatus == null) {
				alert("로그인 후 이용해주세요.");
				return false;
			}else{
				$("#btn_review_save").show();
				$("#btn_review_modify").hide();
				$("#review_modal").modal('show');
			}
		});

		//평점 클릭
		$("p#star_re_rate a.re_rate").on("click", function(e){
			e.preventDefault();
			$(this).parent().children().removeClass("on"); //on 선택자 제거
			$(this).addClass("on").prevAll("a").addClass("on"); //현재 선택한 별과 이전 별까지 on 선택자 추가

		});
		//취소버튼으로 비우기
		$("button#btn_review_close").on("click", function(){
			$("#re_title").val("");
			$("#re_content").val("");
			//$("#review_form")[0].reset();	
		});

		//닫기버튼으로 비우기
		$('.modal').on('hidden.bs.modal', function() {
			$("#review_form")[0].reset();
		  });

		//리뷰저장
		$("button#btn_review_save").on("click", function(){
			let pro_num = $(this).data("pro_num");
			//console.log(pro_num);
			let re_title = $("#re_title").val();
			let re_content = $("#re_content").val();
			let re_rate = 0;

			$("p#star_re_rate a.re_rate").each(function(){
				if($(this).attr("class") == "re_rate on") {
					re_rate += 1;
				}
			});
			if(re_title == "") {
				alert("제목을 입력하세요.");
				return;
			}

			if(re_content == "") {
				alert("내용을 입력하세요.");
				return;
			}

			if(re_rate == 0) {
				alert("평점을 선택하세요.");
				return;
			}

			//자바스크립트 object문법
			let review_data = {pro_num : pro_num, re_title : re_title, re_content : re_content, re_rate : re_rate};
			
			$.ajax({
				url : '/review/review_save',
				//브라우저는 get post 지원
				//rest api에서는 get post delete put patch 지원
				//스프링 컨트롤러에서 rest api 매핑주소로 설정시
				//아래와 같이"X-HTTP-Method-Override" : "요청방식" 으로 코드를 구성해줘야 정상적으로 주소 호출 가능해짐
				headers : {
					"Content-Type" : "application/json", "X-HTTP-Method-Override" : "POST"
				},
				type : 'post',
				data : JSON.stringify(review_data), //자바스크립트 object문법을 json으로 변환
				dataType : 'text',
				success : function(result) {
					alert("상품후기 등록완료");
					//저장 후 모달창 비우기
					$("#re_title").val("");
					$("#re_content").val("");
					$("#review_modal").modal('hide');
					getReviewList(url); //상품후기목록과 페이징 정보를 갱신
				}
			});
		});
		
		//리뷰 삭제
		$("div#review_list").on("click", "button[name='btn_review_delete']", function(){
			if(!confirm("리뷰를 삭제하시겠습니까?")) return;
			let re_code = $(this).data("re_code");

			$.ajax({
				url : '/review/review_delete/' + re_code,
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
		//리뷰 수정 모달
		$("div#review_list").on("click", "button[name='btn_review_edit']", function(){
			if(!confirm("리뷰를 수정하시겠습니까?")) return;
			let re_code = $(this).data("re_code");

			$.ajax({
				url : '/review/review_modify/' + re_code,
				headers : {
					"Content-Type" : "application/json", "X-HTTP-Method-Override" : "GET"
				},
				type : 'get',
				dataType : 'json',
				success : function(result) {
					console.log(result);

					//모달 내용에 리뷰 출력
					$("#re_title").val(result.re_title);
					$("#re_content").val(result.re_content);
					$("#re_code").val(result.re_code); //input type="hidden"

					//$("#btn_review_save").html("리뷰 수정");
					
					let re_rate = result.re_rate;
					
					$("p#star_re_rate a.re_rate").each(function(index, item){
							
						if(index < re_rate) {
							$(this).addClass("on");
						}
					
						});
					//모달 보여주기
					$("#btn_review_save").hide();
					$("#btn_review_modify").show();
					$("#review_modal").modal('show');	
				}
			});
		});

		//리뷰 수정 기능
		$("button#btn_review_modify").on("click", function(){
			let pro_num = $(this).data("pro_num");
			//console.log(pro_num);
			let re_title = $("#re_title").val();
			let re_content = $("#re_content").val();
			let re_code = $("#re_code").val();
			let re_rate = 0;

			$("p#star_re_rate a.re_rate").each(function(){
				if($(this).attr("class") == "re_rate on") {
					re_rate += 1;
				}
			});
			if(re_title == "") {
				alert("제목을 입력하세요.");
				return;
			}

			if(re_content == "") {
				alert("내용을 입력하세요.");
				return;
			}

			if(re_rate == 0) {
				alert("평점을 선택하세요.");
				return;
			}

			//자바스크립트 object문법
			let review_data = {pro_num : pro_num, re_title : re_title, re_content : re_content, re_rate : re_rate, re_code : re_code};

			$.ajax({
				url : '/review/review_modify',
				headers : {
					"Content-Type" : "application/json", "X-HTTP-Method-Override" : "PUT"
				},
				type : 'put',
				data : JSON.stringify(review_data), //자바스크립트 object문법을 json으로 변환
				dataType : 'text',
				success : function(result) {
					alert("수정완료");
					//저장 후 모달창 비우기
					$("#re_title").val("");
					$("#re_content").val("");
					$("#review_modal").modal('hide');
					getReviewList(url); //상품후기목록과 페이징 정보를 갱신
				}
			});
		});
		//리뷰 상세보기 모달
		$("div#review_list").on("click", "button[name='btn_review_detail_modal']" , function(){
			
			let re_code = $(this).data("re_code");

			$.ajax({
				url : '/review/review_detail/' + re_code,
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

		//구매하기
		$("button#btn_direct_order").on("click", function(){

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

		//핸들바 인덱스+1 만들기
		Handlebars.registerHelper("counter", function (index){
			return index + 1;
		});
});

	</script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/09dcad3e-2493-4c6d-936c-064b328d551b" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/3a7c9722-30f8-4a39-89f1-d5fc09ddc1e7" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/e81c33b3-00a0-4cd3-943e-01fb79ed0787" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/d117c75d-c656-4228-98c0-39f98fc09631" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/32498792-71b6-45b8-aa7c-e53a04d2d3ff" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/951eced4-c08f-48f4-bc2c-d07371097b4d" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/caefba25-b7ba-4f27-bd11-ea1b01d347eb" width="70%" height="60%"></p>
</details>

