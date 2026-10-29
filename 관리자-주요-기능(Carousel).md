## 🛠 CAROUSEL  

### 1. 배너 목록
- 등록한 배너의 목록을 볼 수 있다.
- 등록한 배너를 삭제할 수 있고 수정, 등록 페이지로도 이동할 수 있다.

### 💻 Code
<details><summary>CarouselController.java
</summary>

```java
@Slf4j
@RequestMapping("/admin/carousel/*")
@RequiredArgsConstructor
@Controller
public class CarouselController {
	
	private final CarouselService carouselService;
	private final AdminProductService adminProductService;
	
       	//상품 이미지 업로드
	@Value("${file.product.image.dir}")
	private String uploadPath;
        
        //관리자 페이지 캐러셀 목록
	@GetMapping("/carousel_list")
	public void carousel_list(Criteria cri, Model model) throws Exception {
		
		cri.setAmount(5);
		
		List<CarouselVO> carousel_list = carouselService.carousel_list(cri);
		carousel_list.forEach(vo -> {
			vo.setCaro_up_folder(vo.getCaro_up_folder().replace("\\", "/"));
		});
		
		int totalCount = carouselService.getTotalCount(cri);
		
		//페이징
		model.addAttribute("carousel_list", carousel_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		log.info("캐러셀 리스트 : " + carousel_list);
	}
	
	//리스트에서 사용할 이미지보여주기. 1)<img src="매핑주소"> 2) <img src="test.gif">
	@GetMapping("/image_display")
	public ResponseEntity<byte[]> image_display(String dateFolderName, String fileName) throws Exception {
	
		return FileManagerUtils.getFile(uploadPath + dateFolderName, fileName);
	    }
	
	//캐러셀 등록폼
	@GetMapping("/carousel_insert")
	public void carousel_insertForm(Criteria cri, Model model) throws Exception {
		
		cri.setAmount(5);
		
		//상품리스트
		List<ProductVO> pro_list = adminProductService.pro_list(cri);
		//슬래시 변환
		pro_list.forEach(vo -> {
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
		});
		
		int totalCount = adminProductService.getTotalCount(cri);
		
		//페이징
		model.addAttribute("pro_list", pro_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		log.info("상품리스트 : " + pro_list);
		
	}
	
	//캐러셀 등록
	@PostMapping("/carousel_insert")
	public String carousel_insert(CarouselVO vo, MultipartFile uploadFile) throws Exception {
		
		//상품 이미지 업로드
		String dateFolder = FileManagerUtils.getDateFolder();
		String saveFileName = FileManagerUtils.uploadFile(uploadPath, dateFolder, uploadFile);
		
		vo.setCaro_img(saveFileName);
		vo.setCaro_up_folder(dateFolder);
		
		log.info("캐러셀 정보 : " + vo);
		
		//db저장
		carouselService.carousel_insert(vo);
		
		return "redirect:/admin/carousel/carousel_list";
	}
	
	//캐러셀 수정폼
	@GetMapping("/carousel_update")
	public void carousel_updateForm(@ModelAttribute("cri") Criteria cri, Integer caro_num, Model model) throws Exception {
		
		//model명 : caro
		CarouselVO caro_vo = carouselService.carousel_updateForm(caro_num);
		caro_vo.setCaro_up_folder(caro_vo.getCaro_up_folder().replace("\\", "/"));
		model.addAttribute("caro", caro_vo);
		//상품리스트
		List<ProductVO> pro_list = adminProductService.pro_list(cri);
		//슬래시 변환
		pro_list.forEach(vo -> {
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
		});
		
		int totalCount = adminProductService.getTotalCount(cri);
		
		//페이징
		model.addAttribute("pro_list", pro_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		log.info("상품리스트 : " + pro_list);
	}
	
	//캐러셀 수정
	@PostMapping("/carousel_update")
	public String carousel_update(CarouselVO vo, MultipartFile uploadFile, Criteria cri) throws Exception {
		
		log.info("상품수정정보 : " + vo);
		
		//상품 이미지 변경(업로드) 유무
		if(!uploadFile.isEmpty()) {
			//상품 기존 이미지삭제
			FileManagerUtils.delete(uploadPath, vo.getCaro_up_folder(), vo.getCaro_img(), "image");
			//변경이미지 업로드
			String dateFolder = FileManagerUtils.getDateFolder();
			String saveFileName = FileManagerUtils.uploadFile(uploadPath, dateFolder, uploadFile);
			//새로운 파일명, 날짜폴더명
			vo.setCaro_img(saveFileName);
			vo.setCaro_up_folder(dateFolder);	
		}
		//db저장
		carouselService.carousel_update(vo);
		
		return "redirect:/admin/carousel/carousel_list" + cri.getListLink();
	}
	
	//캐러셀 삭제
	@PostMapping("/carousel_delete")
	public String carousel_delete(Criteria cri, Integer caro_num) throws Exception {
		
		carouselService.carousel_delete(caro_num);
		
		return "redirect:/admin/carousel/carousel_list" + cri.getListLink();
	}
}
```
</details>
<details><summary>CarouselMapper.java
</summary>

```java
public interface CarouselMapper {
	
	//관리자 페이지 캐러셀 목록
	List<CarouselVO>carousel_list(Criteria cri);
	
	//데이터 목록 총개수
	int getTotalCount(Criteria cri);
	
	//캐러셀 등록
	void carousel_insert(CarouselVO vo);
	
	//캐러셀 삭제
	void carousel_delete(Integer caro_num);
	
	//캐러셀 수정폼
	CarouselVO carousel_updateForm(Integer caro_num);
	
	//캐러셀 수정
	void carousel_update(CarouselVO vo);
}
```
</details>
<details><summary>CarouselService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class CarouselService {
	
	private final CarouselMapper carouselMapper;
	
	public List<CarouselVO>carousel_list(Criteria cri) {
		
		return carouselMapper.carousel_list(cri);
	}
	
	public int getTotalCount(Criteria cri) {
		
		return carouselMapper.getTotalCount(cri);
	}
	
	public void carousel_insert(CarouselVO vo) {
		
		carouselMapper.carousel_insert(vo);
	}
	
	public void carousel_delete(Integer caro_num) {
		
		carouselMapper.carousel_delete(caro_num);
	}
	
	public CarouselVO carousel_updateForm(Integer caro_num) {
		
		return carouselMapper.carousel_updateForm(caro_num);
	}
	
	public void carousel_update(CarouselVO vo) {
		
		carouselMapper.carousel_update(vo);
	}
}
```
</details>
<details><summary>CarouselVO.java
</summary>

```java
@Data
public class CarouselVO {
	
	private Integer caro_num; //캐러셀번호
	private Integer pro_num; //상품번호
	private String pro_name; //상품명
	private String caro_content; //제목
	private String caro_up_folder; //이미지 업로드 폴더
	private String caro_img; //이미지
	private Date caro_date; //등록일
	private Date caro_up_date; //수정일
}
```
</details>
<details><summary>CarouselMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.carousel.CarouselMapper">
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
caro_content like concat('%',#{keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>
<!-- 리스트 카운트용 -->
<sql id="countCriteria">
<trim suffix="and" prefixOverrides="OR">
<foreach collection="typeArr" item="type">
<trim prefix="OR">
<choose>
<when test="type == 'N'.toString()">
pro_name like concat('%',#{keyword},'%')
</when>
<when test="type == 'C'.toString()">
caro_content like concat('%',#{keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>

<select id="carousel_list" resultType="com.food.basic.admin.carousel.CarouselVO" parameterType="com.food.basic.common.dto.Criteria">
select caro_num, pro_num, pro_name, caro_content, caro_up_folder, caro_img, caro_date, caro_up_date
from(
select
@rownum := @rownum + 1 as rn, caro_num, pro_num, pro_name, caro_content, caro_up_folder, caro_img, caro_date, caro_up_date
from carousel_t, (select @rownum := 0) r order by caro_num desc) list 
<include refid="mysqlCriteria"></include>
limit #{amount} offset #{startList}
</select>

<select id="getTotalCount" resultType="int">
select count(*)
from carousel_t
where <include refid="countCriteria"></include>
caro_num > 0
</select>

<delete id="carousel_delete" parameterType="Integer">
delete from carousel_t
where caro_num = #{caro_num}
</delete>

</mapper>
```
</details>
<details><summary>carousel_list.html script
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
		actionForm.attr("action", "/admin/carousel/carousel_list");
		//클릭한 페이지번호 작업
		actionForm.find("input[name='pageNum']").val($(this).attr("href"));
		
		actionForm.submit();
	  });
      
      //수정버튼 클릭시
      $("button[name='btn_caro_edit']").on("click", function(){
        if(!confirm("이 항목을 수정하시겠습니까?")) return;

        let caro_num = $(this).data("caro_num");
        //뒤로버튼 클릭시 발생하는 문제 방지 목적
		actionForm.find("input[name='caro_num']").remove();
        //자바스크립트 문법 : string template, 백틱에 문자열과 변수를 함께 사용 가능한 문법
		let str = `<input type="hidden" name="caro_num" id="caro_num" value="${caro_num}"/>`;
		console.log(str);

		actionForm.append(`<input type="hidden" name="caro_num" id="caro_num" value="${caro_num}"/>`);
		actionForm.attr("method", "get");
		actionForm.attr("action", "/admin/carousel/carousel_update");

		actionForm.submit();
      });


      //삭제버튼 클릭시
	  $("button[name='btn_caro_del']").on("click", function(){
		if(!confirm("이 항목을 삭제하시겠습니까?")) return;
		
		let caro_num = $(this).data("caro_num");
		//뒤로버튼 클릭시 발생하는 문제 방지 목적
		actionForm.find("input[name='caro_num']").remove();

		//자바스크립트 문법 : string template, 백틱에 문자열과 변수를 함께 사용 가능한 문법
		let str = `<input type="hidden" name="caro_num" id="caro_num" value="${caro_num}"/>`;
		console.log(str);

		actionForm.append(`<input type="hidden" name="caro_num" id="caro_num" value="${caro_num}"/>`);
		actionForm.attr("method", "post");
		actionForm.attr("action", "/admin/carousel/carousel_delete");

		actionForm.submit();
	  });
      
      
});//ready 끝


      </script>
    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/614ddbfb-a5d1-4d46-8166-589a4cee82b2" width="80%" height="80%"></p>
</details>

### 2. 배너 등록
- 상품과 배너로 사용할 이미지를 선택해 등록할 수 있다.

### 💻 Code
<details><summary>CarouselController.java
</summary>

```java
@Slf4j
@RequestMapping("/admin/carousel/*")
@RequiredArgsConstructor
@Controller
public class CarouselController {
	
	private final CarouselService carouselService;
	private final AdminProductService adminProductService;
	
       	//상품 이미지 업로드
	@Value("${file.product.image.dir}")
	private String uploadPath;
        
        //캐러셀 등록폼
	@GetMapping("/carousel_insert")
	public void carousel_insertForm(Criteria cri, Model model) throws Exception {
		
		cri.setAmount(5);
		
		//상품리스트
		List<ProductVO> pro_list = adminProductService.pro_list(cri);
		//슬래시 변환
		pro_list.forEach(vo -> {
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
		});
		
		int totalCount = adminProductService.getTotalCount(cri);
		
		//페이징
		model.addAttribute("pro_list", pro_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		log.info("상품리스트 : " + pro_list);
		
	}
	
	//캐러셀 등록
	@PostMapping("/carousel_insert")
	public String carousel_insert(CarouselVO vo, MultipartFile uploadFile) throws Exception {
		
		//상품 이미지 업로드
		String dateFolder = FileManagerUtils.getDateFolder();
		String saveFileName = FileManagerUtils.uploadFile(uploadPath, dateFolder, uploadFile);
		
		vo.setCaro_img(saveFileName);
		vo.setCaro_up_folder(dateFolder);
		
		log.info("캐러셀 정보 : " + vo);
		
		//db저장
		carouselService.carousel_insert(vo);
		
		return "redirect:/admin/carousel/carousel_list";
	}
}
```
</details>
<details><summary>CarouselMapper.java
</summary>

```java
public interface CarouselMapper {
	
	//관리자 페이지 캐러셀 목록
	List<CarouselVO>carousel_list(Criteria cri);
	
	//데이터 목록 총개수
	int getTotalCount(Criteria cri);
	
	//캐러셀 등록
	void carousel_insert(CarouselVO vo);
	
	//캐러셀 삭제
	void carousel_delete(Integer caro_num);
	
	//캐러셀 수정폼
	CarouselVO carousel_updateForm(Integer caro_num);
	
	//캐러셀 수정
	void carousel_update(CarouselVO vo);
}
```
</details>
<details><summary>CarouselService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class CarouselService {
	
	private final CarouselMapper carouselMapper;
	
	public List<CarouselVO>carousel_list(Criteria cri) {
		
		return carouselMapper.carousel_list(cri);
	}
	
	public int getTotalCount(Criteria cri) {
		
		return carouselMapper.getTotalCount(cri);
	}
	
	public void carousel_insert(CarouselVO vo) {
		
		carouselMapper.carousel_insert(vo);
	}
	
	public void carousel_delete(Integer caro_num) {
		
		carouselMapper.carousel_delete(caro_num);
	}
	
	public CarouselVO carousel_updateForm(Integer caro_num) {
		
		return carouselMapper.carousel_updateForm(caro_num);
	}
	
	public void carousel_update(CarouselVO vo) {
		
		carouselMapper.carousel_update(vo);
	}
}
```
</details>
<details><summary>CarouselVO.java
</summary>

```java
@Data
public class CarouselVO {
	
	private Integer caro_num; //캐러셀번호
	private Integer pro_num; //상품번호
	private String pro_name; //상품명
	private String caro_content; //제목
	private String caro_up_folder; //이미지 업로드 폴더
	private String caro_img; //이미지
	private Date caro_date; //등록일
	private Date caro_up_date; //수정일
}
```
</details>
<details><summary>CarouselMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.carousel.CarouselMapper">
<insert id="carousel_insert" parameterType="com.food.basic.admin.carousel.CarouselVO">
insert into carousel_t (caro_num, pro_num, pro_name, caro_content, caro_up_folder, caro_img)
values (null, #{pro_num}, #{pro_name}, #{caro_content}, #{caro_up_folder}, #{caro_img})
</insert>

</mapper>
```
</details>
<details><summary>carousel_insert.html script
</summary>

```js
<th:block layout:fragment="script">  
    <script>
$(document).ready(function(){
      //파일 첨부시 이미지 미리보기
      $("#uploadFile").on("change", function(e) {
        let file = e.target.files[0];

        let reader = new FileReader();
        reader.readAsDataURL(file);

        reader.onload = function(e) {
          $("#img_preview").attr("src", e.target.result);
        }
      });

      let actionForm = $("#actionForm");

      //페이지 번호 클릭시 이전 1 2 3 4 5 다음 actionForm을 사용
	    $(".movepage").on("click", function(e){
        e.preventDefault(); //a태그의 href기능 제거
        
        //1)클릭한 페이지번호 작업
        $("input[name='pageNum']").val($(this).attr("href"));

        //주소변경
        actionForm.attr("action", "/admin/carousel/carousel_insert");
        actionForm.submit();
        });
      
      //https://blog.naver.com/10hsb04/221665740294
      //상품 리스트에서 상품번호 클릭시 상품번호, 상품명 자동 입력
      $("a#list_pro_num").on("click", function(e){
        e.preventDefault(); //a태그의 href기능 제거
        let pro_row = $(this).closest('tr');
        let row_pro_num = pro_row.find('td:eq(1)').text(); //상품번호
        let row_pro_name = pro_row.find('td:eq(2)').text(); //상품명

        //console.log(row_pro_num, row_pro_name);
        
        $("#pro_num").val(row_pro_num);
        $("#pro_name").val(row_pro_name);

        $("#pro_num").focus();
      });
});//ready 끝

      </script>
    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/d90dcbd4-dbb6-440f-8282-c75dc05030f2" width="80%" height="80%"></p>
</details>

### 3. 배너 수정
- 등록한 배너의 내용을 수정할 수 있다.

### 💻 Code
<details><summary>CarouselController.java
</summary>

```java
@Slf4j
@RequestMapping("/admin/carousel/*")
@RequiredArgsConstructor
@Controller
public class CarouselController {
	
	private final CarouselService carouselService;
	private final AdminProductService adminProductService;
	
       	//상품 이미지 업로드
	@Value("${file.product.image.dir}")
	private String uploadPath;
        
        //캐러셀 수정폼
	@GetMapping("/carousel_update")
	public void carousel_updateForm(@ModelAttribute("cri") Criteria cri, Integer caro_num, Model model) throws Exception {
		
		//model명 : caro
		CarouselVO caro_vo = carouselService.carousel_updateForm(caro_num);
		caro_vo.setCaro_up_folder(caro_vo.getCaro_up_folder().replace("\\", "/"));
		model.addAttribute("caro", caro_vo);
		//상품리스트
		List<ProductVO> pro_list = adminProductService.pro_list(cri);
		//슬래시 변환
		pro_list.forEach(vo -> {
			vo.setPro_up_folder(vo.getPro_up_folder().replace("\\", "/"));
		});
		
		int totalCount = adminProductService.getTotalCount(cri);
		
		//페이징
		model.addAttribute("pro_list", pro_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		log.info("상품리스트 : " + pro_list);
	}
	
	//캐러셀 수정
	@PostMapping("/carousel_update")
	public String carousel_update(CarouselVO vo, MultipartFile uploadFile, Criteria cri) throws Exception {
		
		log.info("상품수정정보 : " + vo);
		
		//상품 이미지 변경(업로드) 유무
		if(!uploadFile.isEmpty()) {
			//상품 기존 이미지삭제
			FileManagerUtils.delete(uploadPath, vo.getCaro_up_folder(), vo.getCaro_img(), "image");
			//변경이미지 업로드
			String dateFolder = FileManagerUtils.getDateFolder();
			String saveFileName = FileManagerUtils.uploadFile(uploadPath, dateFolder, uploadFile);
			//새로운 파일명, 날짜폴더명
			vo.setCaro_img(saveFileName);
			vo.setCaro_up_folder(dateFolder);	
		}
		//db저장
		carouselService.carousel_update(vo);
		
		return "redirect:/admin/carousel/carousel_list" + cri.getListLink();
	}
}
```
</details>
<details><summary>CarouselMapper.java
</summary>

```java
public interface CarouselMapper {
	
	//관리자 페이지 캐러셀 목록
	List<CarouselVO>carousel_list(Criteria cri);
	
	//데이터 목록 총개수
	int getTotalCount(Criteria cri);
	
	//캐러셀 등록
	void carousel_insert(CarouselVO vo);
	
	//캐러셀 삭제
	void carousel_delete(Integer caro_num);
	
	//캐러셀 수정폼
	CarouselVO carousel_updateForm(Integer caro_num);
	
	//캐러셀 수정
	void carousel_update(CarouselVO vo);
}
```
</details>
<details><summary>CarouselService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class CarouselService {
	
	private final CarouselMapper carouselMapper;
	
	public List<CarouselVO>carousel_list(Criteria cri) {
		
		return carouselMapper.carousel_list(cri);
	}
	
	public int getTotalCount(Criteria cri) {
		
		return carouselMapper.getTotalCount(cri);
	}
	
	public void carousel_insert(CarouselVO vo) {
		
		carouselMapper.carousel_insert(vo);
	}
	
	public void carousel_delete(Integer caro_num) {
		
		carouselMapper.carousel_delete(caro_num);
	}
	
	public CarouselVO carousel_updateForm(Integer caro_num) {
		
		return carouselMapper.carousel_updateForm(caro_num);
	}
	
	public void carousel_update(CarouselVO vo) {
		
		carouselMapper.carousel_update(vo);
	}
}
```
</details>
<details><summary>CarouselVO.java
</summary>

```java
@Data
public class CarouselVO {
	
	private Integer caro_num; //캐러셀번호
	private Integer pro_num; //상품번호
	private String pro_name; //상품명
	private String caro_content; //제목
	private String caro_up_folder; //이미지 업로드 폴더
	private String caro_img; //이미지
	private Date caro_date; //등록일
	private Date caro_up_date; //수정일
}
```
</details>
<details><summary>CarouselMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.carousel.CarouselMapper">
<select id="carousel_updateForm" resultType="com.food.basic.admin.carousel.CarouselVO" parameterType="Integer">
select caro_num, pro_num, pro_name, caro_content, caro_up_folder, caro_img, caro_date, caro_up_date
from carousel_t
where caro_num = #{caro_num}
</select>

<update id="carousel_update" parameterType="com.food.basic.admin.carousel.CarouselVO">
update carousel_t
set pro_num = #{pro_num}, pro_name = #{pro_name}, caro_content = #{caro_content},
caro_up_folder = #{caro_up_folder}, caro_img = #{caro_img}, caro_up_date = now()
where caro_num = #{caro_num}
</update>

</mapper>
```
</details>
<details><summary>carousel_update.html script
</summary>

```js
<th:block layout:fragment="script">  
    <script>
$(document).ready(function(){
      //파일 첨부시 이미지 미리보기
      $("#uploadFile").on("change", function(e) {
        let file = e.target.files[0];

        let reader = new FileReader();
        reader.readAsDataURL(file);

        reader.onload = function(e) {
          $("#img_preview").attr("src", e.target.result);
        }
      });

      //페이지 번호 클릭시 이전 1 2 3 4 5 다음 actionForm을 사용
	    $(".movepage").on("click", function(e){
        e.preventDefault(); //a태그의 href기능 제거
        //주소변경
        actionForm.attr("action", "/product/pro_list");
        //1)클릭한 페이지번호 작업
        actionForm.find("input[name='pageNum']").val($(this).attr("href"));
    
        actionForm.submit();
        });

      //https://blog.naver.com/10hsb04/221665740294
      //상품 리스트에서 상품번호 클릭시 상품번호, 상품명 자동 입력
      $("a#list_pro_num").on("click", function(e){
        e.preventDefault(); //a태그의 href기능 제거
        let pro_row = $(this).closest('tr');
        let row_pro_num = pro_row.find('td:eq(1)').text();
        let row_pro_name = pro_row.find('td:eq(2)').text();

        //console.log(row_pro_num, row_pro_name);
        
        $("#pro_num").val(row_pro_num);
        $("#pro_name").val(row_pro_name);

        $("#pro_num").focus();
      });
});//ready 끝

      </script>
    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/d4872604-7edb-4e20-b8fa-69b20811bc0f" width="80%" height="80%"></p>
</details>
