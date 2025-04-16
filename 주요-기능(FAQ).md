## 🛠 FAQ  

### 1. FAQ 목록
- 메인페이지 하단에 있는 고객센터 버튼을 누르면 FAQ 목록 페이지로 이동
- 제목과 내용을 검색할 수 있음 

### 💻 Code
<details><summary>FaqController.java
</summary>

```java
@RequiredArgsConstructor
@RequestMapping("/faq/*")
@Slf4j
@Controller
public class FaqController {
	
	private final FaqService faqService;
	
	//faq목록
	@GetMapping("/faq_list")
	public void faq_list(Criteria cri, Model model) throws Exception {
		
		cri.setAmount(5);
		
		List<FaqVO> faq_list = faqService.faq_list(cri);
		
		int totalCount = faqService.getTotalCount(cri);
		//페이징
		model.addAttribute("faq_list", faq_list);
		model.addAttribute("pageMaker", new PageDTO(cri, totalCount));
		
		log.info("faq리스트 : " + faq_list);
	}	
}
```
</details>
<details><summary>FaqMapper.java
</summary>

```java
public interface FaqMapper {
	
	List<FaqVO> faq_list(Criteria cri);
	
    int getTotalCount(Criteria cri);
	
}
```
</details>
<details><summary>FaqService.java
</summary>

```java
@RequiredArgsConstructor
@Slf4j
@Service
public class FaqService {
	
	private final FaqMapper faqMapper;
	
	public List<FaqVO> faq_list(Criteria cri) {
		
		return faqMapper.faq_list(cri);
	}
	
	public int getTotalCount(Criteria cri) {
		
		return faqMapper.getTotalCount(cri);
	}
}
```
</details>
<details><summary>FaqMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.faq.FaqMapper">
<!-- 검색조건 -->
<sql id="criteria">
<trim prefix="(" suffix=") AND" prefixOverrides="OR">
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

</mapper>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/9104f30a-8a28-490c-8276-0385a6ee0d86" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/dc8842dd-5582-4cdd-9eb8-8f985a704410" width="70%" height="60%"></p>
</details>
