## 🛠 FAQ  

### 1. faq 목록
- 등록한 faq의 목록을 확인할 수 있고 삭제하거나 등록 페이지로 이동할 수 있다.

### 💻 Code
<details><summary>AdminFaqController.java
</summary>

```java
@RequestMapping("/admin/faq/*")
@RequiredArgsConstructor
@Slf4j
@Controller
public class AdminFaqController {
	
	private final AdminFaqService adminFaqService;
	
       	//관리자 페이지 faq목록
	@GetMapping("/faq_admin_list")
	public void faq_list(Criteria cri, Model model) throws Exception {
		
		cri.setAmount(5);
		
		List<FaqVO> faq_list = adminFaqService.faq_list(cri);
		
		int totalCount = adminFaqService.getTotalCount(cri);
		//페이징
		model.addAttribute("faq_list", faq_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		
		log.info("faq리스트 : " + faq_list);
	}
        
        //faq 삭제
	@GetMapping("faq_delete")
	public String faq_delete(int q_num, Criteria cri) throws Exception {
		
		adminFaqService.faq_delete(q_num);
		
		return "redirect:/admin/faq/faq_admin_list" + cri.getListLink();
	}
}
```
</details>
<details><summary>AdminFaqMapper.java
</summary>

```java
public interface AdminFaqMapper {
	
	void faq_write(FaqVO vo);
	
	List<FaqVO> faq_list(Criteria cri);
	
        int getTotalCount(Criteria cri);
	
	FaqVO faq_content(int q_num);
	
	void faq_update(FaqVO vo);
	
	void faq_delete(int q_num);
}
```
</details>
<details><summary>AdminFaqService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AdminFaqService {
	
	private final AdminFaqMapper AdminFaqMapper;
	
	void faq_write(FaqVO vo);
	
	List<FaqVO> faq_list(Criteria cri);
	
        int getTotalCount(Criteria cri);
	
	FaqVO faq_content(int q_num);
	
	void faq_update(FaqVO vo);
	
	void faq_delete(int q_num);
}
```
</details>
<details><summary>AdminFaqMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.faq.AdminFaqMapper">
<!-- 검색조건 -->
<sql id="mysqlCriteria">
<trim prefix="where" prefixOverrides="OR">
<foreach collection="typeArr" item="type">
<trim prefix="OR">
<choose>
<when test="type == 'T'.toString()">
q_title like concat('%',#{keyword},'%')
</when>
<when test="type == 'C'.toString()">
q_content like concat('%',#{keyword},'%')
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
<when test="type == 'T'.toString()">
q_title like concat('%',#{keyword},'%')
</when>
<when test="type == 'C'.toString()">
q_content like concat('%',#{keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>

<!-- 검색조건추가 리스트 -->
<select id="faq_list" resultType="com.food.basic.faq.FaqVO" parameterType="com.food.basic.common.dto.Criteria">
select q_num, q_title, q_content, q_regdate, q_updatedate
from(
select
@rownum := @rownum + 1 as rn, q_num, q_title, q_content, q_regdate, q_updatedate
from faq_t, (select @rownum := 0) r order by q_num desc) list
<include refid="mysqlCriteria"></include>
limit #{amount} offset #{startList}
</select>

<select id="getTotalCount" resultType="int">
select count(*)
from faq_t
where <include refid="countCriteria"></include>
q_num > 0
</select>
<delete id="faq_delete" parameterType="int">
delete from faq_t
where q_num = #{q_num}
</delete>
</mapper>
```
</details>
<details><summary>faq_admin_list.html script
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
		actionForm.attr("action", "/admin/faq/faq_admin_list");
		//클릭한 페이지번호 작업
		actionForm.find("input[name='pageNum']").val($(this).attr("href"));
		
		actionForm.submit();
	  });

      //삭제버튼 클릭시
	  $("button[name='btn_faq_del']").on("click", function(){
		if(!confirm("이 글을 삭제하시겠습니까?")) return;
		
		let q_num = $(this).data("q_num");
		//뒤로버튼 클릭시 발생하는 문제 방지 목적
		actionForm.find("input[name='q_num']").remove();

		location.href = "/admin/faq/faq_delete?q_num=" + q_num;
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

<p><img src="https://github.com/user-attachments/assets/85cf5c75-b457-4643-b4b9-8c5866539bba" width="80%" height="80%"></p>
</details>
