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

        	
}
```
</details>
<details><summary>AdminUserMapper.java
</summary>

```java
public interface AdminUserMapper {
	
	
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