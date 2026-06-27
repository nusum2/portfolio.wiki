## 🛠 User  

### 1. 회원 목록
- 사이트에 가입한 회원들의 목록을 보여준다.
- 회원의 이름이나 아이디를 검색할 수 있다.
- 삭제 버튼 클릭시 회원 탈퇴를 시킬 수 있다.

### 💻 Code
<details><summary>AdminUserController.java
</summary>

```java
@RequestMapping("/admin/user/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class AdminUserController {
	
	private final AdminUserService adminUserService;
	private final EmailService emailService;
	
	//ckeditor 업로드 경로
	@Value("${file.ckdir}")
	private String uploadCKPath;

        //회원목록
	@GetMapping("/user_list")
	public void user_list(Criteria cri, Model model) throws Exception {
		
		cri.setAmount(10);
		
		List<UserVO> user_list = adminUserService.user_list(cri);
		
		int userCount = adminUserService.userCount(cri);
		
		//페이징
		model.addAttribute("user_list", user_list);
		model.addAttribute("pageMaker", new PageDTO(cri, userCount));
		log.info("회원 목록 : " + user_list);
	}

	//회원조회
	@GetMapping("/user_info")
	public void user_info(@ModelAttribute("cri") Criteria cri, String u_id, Model model) throws Exception {
		
		UserVO vo = adminUserService.user_info(u_id);
		model.addAttribute("user", vo);
	}
	
	//회원탈퇴
	@PostMapping("/user_delete")
	public String user_delete(Criteria cri, String u_id) throws Exception {
		
		adminUserService.user_delete(u_id);
		
		return "redirect:/admin/user/user_list" + cri.getListLink();
	}	
}
```
</details>
<details><summary>AdminUserMapper.java
</summary>

```java
public interface AdminUserMapper {
	
	//회원목록
	List<UserVO> user_list(Criteria cri);
	//총 회원수
	int userCount(Criteria cri);
	//회원정보
	UserVO user_info(String u_id);
	//회원탈퇴
	void user_delete(String u_id);
}
```
</details>
<details><summary>AdminUserService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AdminUserService {
	
	private final AdminUserMapper adminUserMapper;
	
	public List<UserVO> user_list(Criteria cri) {
		
		return adminUserMapper.user_list(cri);
	}
	
	public int userCount(Criteria cri) {
		
		return adminUserMapper.userCount(cri);
	}
	
	public UserVO user_info(String u_id) {
		
		return adminUserMapper.user_info(u_id);
	}
	
	public void user_delete(String u_id) {
		
		adminUserMapper.user_delete(u_id);
	}
}
```
</details>
<details><summary>AdminUserMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.user.AdminUserMapper">
<resultMap type="MailMngVO" id="mailmngMap">
	<id property="idx" column="m_idx"/>
	<result property="title" column="m_title" />
	<result property="content" column="m_content" />
	<result property="gubun" column="m_gubun" />
	<result property="sendcount" column="m_send_count" />
	<result property="regDate" column="regDate" />
</resultMap>

<!-- 검색조건 -->
<sql id="mysqlCriteria">
<trim prefix="where" prefixOverrides="OR">
<foreach collection="typeArr" item="type">
<trim prefix="OR">
<choose>
<when test="type == 'N'.toString()">
u_name like concat('%',#{keyword},'%')
</when>
<when test="type == 'I'.toString()">
u_id like concat('%',#{keyword},'%')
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
u_name like concat('%',#{keyword},'%')
</when>
<when test="type == 'I'.toString()">
u_id like concat('%',#{keyword},'%')
</when>
</choose>
</trim>
</foreach>
</trim>
</sql>

<select id="user_list" resultType="UserVO" parameterType="com.food.basic.common.dto.Criteria">
select u_id, u_name, u_email, u_zipcode, u_addr, u_deaddr, u_phone, u_receive, u_lastlogin, u_regdate, u_update
from(
select @rownum := @rownum + 1 as rn, u_id, u_name, u_email, u_zipcode, u_addr, u_deaddr, u_phone, u_receive, u_lastlogin, u_regdate, u_update
from user_t, (select @rownum := 0) r order by u_id desc) list 
<include refid="mysqlCriteria"></include>
limit #{amount} offset #{startList}
</select>

<select id="userCount" resultType="int">
select count(*)
from user_t
where <include refid="countCriteria"></include>
u_id = u_id
</select>

<select id="user_info" parameterType="String" resultType="UserVO">
select u_id, u_password, u_name, u_email, u_zipcode, u_addr, u_deaddr, u_phone, u_receive,
u_lastlogin, u_regdate, u_update
from user_t
where u_id = #{u_id}
</select>

<delete id="user_delete" parameterType="String">
delete from user_t
where u_id = #{u_id}
</delete>

</mapper>
```
</details>
<details><summary>user_list.html script
</summary>

```js
<script>
$(document).ready(function(){
  		let actionForm = $("#actionForm");


      //페이지 번호 클릭시 이전 1 2 3 4 5 다음 actionForm을 사용
	  $(".movepage").on("click", function(e){
		e.preventDefault(); //a태그의 href기능 제거
		
		//주소변경
		actionForm.attr("action", "/admin/user/user_list");
		//클릭한 페이지번호 작업
		actionForm.find("input[name='pageNum']").val($(this).attr("href"));
		
		actionForm.submit();
	  });
      //아이디 클릭시 정보창으로
	  $("a[name='u_id']").on("click", function(){
		let u_id = $(this).data("u_id");
		//뒤로버튼 클릭시 발생하는 문제 방지 목적
		actionForm.find("input[name='u_id']").remove();

		//console.log("상품코드", pro_num);

		//자바스크립트 문법 : string template, 백틱에 문자열과 변수를 함께 사용 가능한 문법
		let str = `<input type="hidden" name="u_id" id="u_id" value="${u_id}"/>`;
		console.log(str);

		actionForm.append(`<input type="hidden" name="u_id" id="u_id" value="${u_id}"/>`);
		actionForm.attr("method", "get");
		actionForm.attr("action", "/admin/user/user_info");

		actionForm.submit();
	  });
      //삭제버튼 클릭시
	  $("button[name='btn_user_del']").on("click", function(){
		if(!confirm("이 회원을 탈퇴 처리하겠습니까?")) return;
		
		let u_id = $(this).data("u_id");
		//뒤로버튼 클릭시 발생하는 문제 방지 목적
		actionForm.find("input[name='u_id']").remove();

		//자바스크립트 문법 : string template, 백틱에 문자열과 변수를 함께 사용 가능한 문법
		let str = `<input type="hidden" name="u_id" id="u_id" value="${u_id}"/>`;
		console.log(str);

		actionForm.append(`<input type="hidden" name="u_id" id="u_id" value="${u_id}"/>`);
		actionForm.attr("method", "post");
		actionForm.attr("action", "/admin/user/user_delete");

		actionForm.submit();
	  });
      
      
});//ready 끝


      </script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/e7c2bdf3-1f91-4720-b448-d959d45f9a21" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/5ed90fe8-211e-4215-b370-0d4f19f2c34e" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/2751d37b-cf21-4f3f-bc55-3a6e60c462bb" width="70%" height="60%"></p>
</details>

### 2. 메일 관리 - 메일 목록
- 등록한 메일들의 리스트를 볼 수 있다.
- 제목으로 등록한 메일을 검색할 수 있다.
- 메일 등록 버튼을 누르면 메일 작성 페이지로 이동한다.
- 수정 버튼을 누르면 메일 수정 페이지로 이동한다.
- 삭제 버튼을 눌러서 등록한 메일을 삭제할 수 있다.
- 자세히 버튼을 눌러서 등록한 메일의 내용을 볼 수 있다.

### 💻 Code
<details><summary>AdminUserController.java
</summary>

```java
@RequestMapping("/admin/user/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class AdminUserController {
	
	private final AdminUserService adminUserService;
	private final EmailService emailService;
	
	//ckeditor 업로드 경로
	@Value("${file.ckdir}")
	private String uploadCKPath;

        //메일발송 목록
	@GetMapping("/mailinglist")
	public void mailinglist(Criteria cri, String title, Model model) throws Exception {
		cri.setAmount(5);
		
		List<MailMngVO> maillist = adminUserService.getMailInfoList(cri, title);
		
		int totalcount = adminUserService.getMailListCount(title);
		PageDTO pageDto = new PageDTO(cri, totalcount);
		
		model.addAttribute("maillist", maillist);
		model.addAttribute("pageMaker", pageDto);
	}

	//메일 수정폼
	@GetMapping("/mailingsendform")
	public void mailsendform(int idx, Model model) throws Exception {
		
		MailMngVO vo = adminUserService.getMailSendInfo(idx);
		
		model.addAttribute("vo", vo);
	}

        //메일 내용 보기
	@GetMapping("/mailingcontent")
	public void mailingcontent(int idx, Model model) throws Exception {
		
		MailMngVO vo = adminUserService.getMailSendInfo(idx);
		
		model.addAttribute("vo", vo);
	}

        //메일삭제
	@GetMapping("/mail_delete")
	public String mail_delete(int idx, Criteria cri) throws Exception {
		
		adminUserService.mail_delete(idx);
		
		return "redirect:/admin/user/mailinglist" + cri.getListLink();
	}
}
```
</details>
<details><summary>AdminUserMapper.java
</summary>

```java
public interface AdminUserMapper {
	
	//메일저장
	void mailing_save(MailMngVO vo);
	//메일삭제
	void mail_delete(int idx);
	//메일주소
	String[] getAllMailAddress();
	//메일 보낸 횟수
	void mailSendCountUpdate(int idx);
	//메일목록
	List<MailMngVO> getMailInfoList(@Param("cri") Criteria cri, @Param("title") String title);
	//목록 총개수
	int getMailListCount(String title);
	//메일정보
	MailMngVO getMailSendInfo(int idx);
	//메일수정
	void mailingedit(MailMngVO vo);
}
```
</details>
<details><summary>AdminUserService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AdminUserService {
	
	private final AdminUserMapper adminUserMapper;
	
	public void mailing_save(MailMngVO vo) {
		
		adminUserMapper.mailing_save(vo);
	}
	
	public void mail_delete(int idx) {
		
		adminUserMapper.mail_delete(idx);
	}
	
	public String[] getALLMailAddress() {
		
		return adminUserMapper.getAllMailAddress();
	}
	
	public void mailSendCountUpdate(int idx) {
		
		adminUserMapper.mailSendCountUpdate(idx);
	}
	
	public List<MailMngVO> getMailInfoList(Criteria cri, String title) {
		
		return adminUserMapper.getMailInfoList(cri, title);
	}
	
	public int getMailListCount(String title) {
		
		return adminUserMapper.getMailListCount(title);
	}
	
	public MailMngVO getMailSendInfo(int idx) {
		
		return adminUserMapper.getMailSendInfo(idx);
	}
	
	public void mailingedit(MailMngVO vo) {
		
		adminUserMapper.mailingedit(vo);
	}
}
```
</details>
<details><summary>AdminUserMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.user.AdminUserMapper">
<resultMap type="MailMngVO" id="mailmngMap">
	<id property="idx" column="m_idx"/>
	<result property="title" column="m_title" />
	<result property="content" column="m_content" />
	<result property="gubun" column="m_gubun" />
	<result property="sendcount" column="m_send_count" />
	<result property="regDate" column="regDate" />
</resultMap>

<insert id="mailing_save" parameterType="MailMngVO">
insert into mailing_t (m_idx, m_title, m_content, m_gubun)
values (#{idx}, #{title}, #{content}, #{gubun})
<selectKey keyProperty="idx" resultType="Integer" order="AFTER">
select last_insert_id()
</selectKey>
</insert>

<delete id="mail_delete" parameterType="int">
delete from mailing_t
where m_idx = #{idx}
</delete>

<select id="getAllMailAddress" resultType="String">
select u_email
from user_t
</select>

<update id="mailSendCountUpdate" parameterType="int">
update mailing_t
set m_send_count = m_send_count + 1
where m_idx = #{idx}
</update>

<select id="getMailInfoList" resultMap="mailmngMap" parameterType="com.food.basic.common.dto.Criteria">
select m_idx, m_title, m_content, m_gubun, m_send_count, regDate
from(
select
@rownum := @rownum + 1 as rn, m_idx, m_title, m_content, m_gubun, m_send_count, regDate
from mailing_t, (select @rownum := 0) r order by m_idx desc) list
where 1 = 1
<include refid="mailsearch"></include>
limit #{cri.amount} offset #{cri.startList}
</select>

<select id="getMailListCount" parameterType="String" resultType="int">
select count(*)
from mailing_t
where 1 = 1
<include refid="mailsearch"></include>
</select>

<sql id="mailsearch">
<if test="title != null and !title.equals('')">and m_title like concat('%',#{title},'%')</if>
</sql>

<select id="getMailSendInfo" resultMap="mailmngMap" parameterType="int">
select m_idx, m_title, m_content, m_gubun, m_send_count, regDate
from mailing_t
where m_idx = #{idx}
</select>

<update id="mailingedit" parameterType="MailMngVO">
update mailing_t
set m_title = #{title}, m_content = #{content}, m_gubun = #{gubun}, regDate = now()
where m_idx = #{idx}
</update>

</mapper>
```
</details>
<details><summary>mailinglist.html script
</summary>

```js
	<th:block layout:fragment="script">
	<script th:inline="javascript">
	
		let msg = [[${msg}]];  // null 
		if(msg == 'save') {
			alert("메일정보가 저장됨");
		}
	
	</script>
    <script>

      $(document).ready(function() {
			// 메일보내기 name="btn_mail_content"  actionForm 을 이용한 시작했던 목록의 페이지이동작업
			$("button[name='btn_mail_content']").on("click", function() {
				let idx = $(this).data("idx");

				location.href = "/admin/user/mailingcontent?idx=" + idx;
			});

			// 메일수정 name="btn_mail_edit"   actionForm 을 이용한 시작했던 목록의 페이지이동작업
			$("button[name='btn_mail_edit']").on("click", function() {
				let idx = $(this).data("idx");

				location.href = "/admin/user/mailingsendform?idx=" + idx;
			});

			// 메일등록 id="btn_mail_register"
			$("#btn_mail_register").on("click", function() {
				
				location.href = "/admin/user/mailingform";
			});
        
      }); // ready event end

    </script>
    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/b649ae08-6662-4450-8c03-bbc69f05de6a" width="80%" height="80%"></p>
</details>

### 3. 메일 관리 - 메일 저장
- 회원들에게 보낼 메일의 내용을 저장하거나 저장하지 않고 바로 보낼 수 있다.

### 💻 Code
<details><summary>AdminUserController.java
</summary>

```java
@RequestMapping("/admin/user/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class AdminUserController {
	
	private final AdminUserService adminUserService;
	private final EmailService emailService;
	
	//ckeditor 업로드 경로
	@Value("${file.ckdir}")
	private String uploadCKPath;

        //일반메서드를 호출 하는 경우에는 파라미터(매개변수)값을 제공해야 한다.
	//주소에 의하여 호출되는 메서드는 파라미터를 스프링이 관여하여, 객체를 먼저 생성한다. 그리고 사용자가 입력한 값이 setter메서드에의하여 객체에 저장된다.
	//매일발송 폼 (CKEditor 사용) - 구분 1.광고/이벤트 2.일반
	@GetMapping("/mailingform")
	public void mailingform(@ModelAttribute("vo") MailMngVO vo) {
		
	}
	
	//메일발송 프로세스
	@PostMapping("/mailingsend")
	public String mailprocess(MailMngVO vo, RedirectAttributes rttr) throws Exception {
		
		log.info("메일내용 : " + vo);
		// 1)메일발송
		// 1.1)회원테이블에서 전체회원 메일정보를 읽어오는 작업 
		String[] emailArr = adminUserService.getALLMailAddress();
		
		EmailDTO dto = new EmailDTO("Foodmart", "Foodmart", "", vo.getTitle(), vo.getContent());
		
		emailService.sendMail(dto, emailArr);
		
		// 메일발송 횟수 업데이트
		if(vo.getIdx() != null) { 
			adminUserService.mailSendCountUpdate(vo.getIdx());
		
		    rttr.addFlashAttribute("msg", "send");
		}else if(vo.getIdx() == null) {
			rttr.addFlashAttribute("msg", "direct");
		}
		
		return "redirect:/admin/user/mailinglist";
	}
	
	//메일저장
	@PostMapping("/mailingsave")
	public String mailingsave(@ModelAttribute("vo") MailMngVO vo, Model model, RedirectAttributes rttr) throws Exception {
		
		log.info("메일내용: " + vo);
		
		adminUserService.mailing_save(vo);  // vo 참조(주소)값
		
		log.info("시퀀스: " + vo.getIdx());
		
		model.addAttribute("idx", vo.getIdx()); // 메일보내기 횟수작업 사용
		
//		rttr.addFlashAttribute("msg", "save"); // redirect 사용시 적용됨.
		
		model.addAttribute("msg", "save");
		
		return "admin/user/mailingform"; //리다이렉트 사용 안할 경우에는 주소가 아니라 타임리프 파일명으로 해석된다.
	}
}
```
</details>
<details><summary>AdminUserMapper.java
</summary>

```java
public interface AdminUserMapper {
	
	//메일저장
	void mailing_save(MailMngVO vo);

        //메일 보낸 횟수
	void mailSendCountUpdate(int idx);
}
```
</details>
<details><summary>AdminUserService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AdminUserService {
	
	private final AdminUserMapper adminUserMapper;
	
	public void mailing_save(MailMngVO vo) {
		
		adminUserMapper.mailing_save(vo);
	}

        public void mailSendCountUpdate(int idx) {
		
		adminUserMapper.mailSendCountUpdate(idx);
	}
}
```
</details>
<details><summary>AdminUserMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.user.AdminUserMapper">
<resultMap type="MailMngVO" id="mailmngMap">
	<id property="idx" column="m_idx"/>
	<result property="title" column="m_title" />
	<result property="content" column="m_content" />
	<result property="gubun" column="m_gubun" />
	<result property="sendcount" column="m_send_count" />
	<result property="regDate" column="regDate" />
</resultMap>

<insert id="mailing_save" parameterType="MailMngVO">
insert into mailing_t (m_idx, m_title, m_content, m_gubun)
values (#{idx}, #{title}, #{content}, #{gubun})
<selectKey keyProperty="idx" resultType="Integer" order="AFTER">
select last_insert_id()
</selectKey>
</insert>

<update id="mailSendCountUpdate" parameterType="int">
update mailing_t
set m_send_count = m_send_count + 1
where m_idx = #{idx}
</update>

</mapper>
```
</details>
<details><summary>mailingform.html script
</summary>

```js
      <script th:inline="javascript">
        let msg = [[${msg}]]; //null
        if(msg == 'save') {
          alert("메일정보가 저장됨");
        }else if(msg == 'direct') {
          alert("메일을 저장하지않고 바로 보냈습니다")
        }
      </script>
      
      <script>
        $(document).ready(function(){
   // ckeditor 환경설정. 자바스크립트 Ojbect문법
	    var ckeditor_config = {
	            resize_enabled : true,
	            enterMode : CKEDITOR.ENTER_BR,
	            shiftEnterMode : CKEDITOR.ENTER_P,
	            toolbarCanCollapse : true,
	            removePlugins : "elementspath", 
	            //업로드 탭기능추가 속성. CKEditor에서 파일업로드해서 서버로 전송클릭하면 , 이 주소가 동작된다.
	            filebrowserUploadUrl: '/admin/user/imageupload' 
	    }
	
	    CKEDITOR.replace("content", ckeditor_config);
	
	    console.log("ckediotr 버전: ", CKEDITOR.version); // ckeditor버전 : 4.12.1 (Standard)
      
      let mailingform = $("#mailingform");

      //메일저장
      $("#btn_mail_save").on("click", function() {
        mailingform.attr("action", "/admin/user/mailingsave");
        mailingform.submit();
       });
  
       // 메일보내기 id="btn_mail_send"
       $("#btn_mail_send").on("click", function() {
        mailingform.attr("action", "/admin/user/mailingsend");
        mailingform.submit();
       });
  
  
       // 메일목록 id="btn_mail_list"
       $("#btn_mail_list").on("click", function() {
         location.href = "/admin/user/mailinglist";
       });

});//ready 끝
      </script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/56c36d05-c903-409e-b4c3-26ea5af7ac47" width="80%" height="80%"></p>
<p><img src="https://github.com/user-attachments/assets/706bd6e4-b6e6-4dd3-892a-dc3aa1253379" width="80%" height="80%"></p>
<p><img src="https://github.com/user-attachments/assets/6175d2c8-0186-4439-b4ec-6610a35b699b" width="80%" height="80%"></p>
</details>

