## 🛠 Admin  

### 1. 로그인, 메인페이지
- 로그인 버튼을 누르면 관리자 메인페이지로 이동 (아이디, 비밀번호 미리 입력 되어있음) 
- 메인페이지 좌측 메뉴들을 통해 각각의 페이지로 이동 가능

### 💻 Code
<details><summary>AdminController.java
</summary>

```java
@RequiredArgsConstructor
@RequestMapping("/admin/*")
@Slf4j
@Controller
public class AdminController {
	
	private final AdminService adminService;
	private final PasswordEncoder passwordEncoder;
	
	@GetMapping("/login")
	public String loginForm() {
		
		return "admin/adLogin";
	}
	
	@PostMapping("/admin_ok")
	public String admin_ok(AdminVO vo, HttpSession session) throws Exception {
		
		log.info("관리자 정보 : " + vo);
		
		AdminVO d_vo = adminService.loginOk(vo.getAdmin_id());
		String url = "";
		
		if(d_vo != null) {
			if(passwordEncoder.matches(vo.getAdmin_pw(), d_vo.getAdmin_pw())) {
				
				d_vo.setAdmin_pw("");
				session.setAttribute("admin_state", d_vo);
				url = "admin/admin_menu";
			}
		}
		
		return "redirect:/" + url;
	}
	
	@GetMapping("/admin_menu")
	public void admin_menu() {
		
	}
	
	//로그아웃
	@GetMapping("/admin_logout")
	public String admin_logout(HttpSession session) {
		
		session.removeAttribute("admin_state");
		
		return "redirect:/admin/login";
	}
}	
```
</details>
<details><summary>AdminMapper.java
</summary>

```java
public interface AdminMapper {
	
	AdminVO loginOk(String admin_id);
}
```
</details>
<details><summary>AdminService.java
</summary>

```java
@RequiredArgsConstructor
@Slf4j
@Service
public class AdminService {
	
	private final AdminMapper adminMapper;
	
	public AdminVO loginOk(String admin_id) {
		
		return adminMapper.loginOk(admin_id);
	}
}
```
</details>
<details><summary>AdminMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.AdminMapper">
<select id="loginOk" parameterType="String" resultType="com.food.basic.admin.AdminVO">
select admin_id, admin_pw, admin_visit_date
from admin_t
where admin_id = #{admin_id}
</select>

</mapper>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/9e2dcd8a-554b-42b2-8488-7f7eeb631ba7" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/a9bb4928-562f-4c97-b038-d6a09d7a6590" width="70%" height="60%"></p>
</details>
