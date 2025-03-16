## 🛠 User  

 1. Login
    - 로그인 시 사용자가 입력한 아이디, 비밀번호와 DB에 저장된 값을 비교하여 일치하면 로그인 허용
    - 로그인에 성공하면 session 생성 후 메인 페이지로 이동
### 💻 Code
<details><summary>UserController.java
</summary>

```java
@RequestMapping("/user/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class UserController {
	
	private final UserService userService;
	
	private final PasswordEncoder passwordEncoder;
	
	private final EmailService emailService;

@GetMapping("login")
	public void loginForm() {
		
	}
	//파라미터 둘 다 가능 1)LoginDTO 사용  2)String u_id, String u_pwd 사용
	//dto로 묶어서 사용하면 재사용성 높음
	@PostMapping("login") 
	public String loginOk(LoginDTO dto, UserVO lastlogin, HttpSession session, RedirectAttributes rttr) throws Exception{
		
		UserVO vo = userService.login(dto.getU_id());
		
		String msg = "";
		String url = ""; // "/"메인주소
		
		if(vo != null) { //아이디가 존재하는 경우
			//비밀번호 비교 1번자리 평문, 2번자리 암호화
			if(passwordEncoder.matches(dto.getU_password(), vo.getU_password())) { //사용자가 입력한 비밀번호가 암호화된 형태에 해당하는 것이라면
				vo.setU_password("");
				session.setAttribute("login_status", vo);
				userService.user_lastlogin(lastlogin); //마지막 로그인 시간 기록
				
			}else { //사용자가 입력한 비밀번호가 암호화된 형태에 해당하지 않는 것이라면
				msg = "failPW";
				url = "user/login";
			}
		}else { //아이디가 존재하지 않을 경우
			msg = "failID";
			url = "user/login";
		}
		rttr.addFlashAttribute("msg", msg); //jsp에서 msg변수 출력 목적
				
		return "redirect:/" + url; //메인으로 이동
	}
}

```
</details>
<details><summary>UserMapper.java
</summary>

```java
public interface UserMapper {
//로그인
UserVO login(String u_id);
//마지막 로그인 접속일
void user_lastlogin(UserVO lastlogin);
}
```
</details>
<details><summary>UserService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class UserService {
	
	private final UserMapper userMapper;

public UserVO login(String u_id) {
		
		return userMapper.login(u_id);
	}

public void user_lastlogin(UserVO lastlogin) {
		
		userMapper.user_lastlogin(lastlogin);
	}
}
```
</details>
<details><summary>UserMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.user.UserMapper">
<select id="login" resultType="UserVO">
select u_id, u_password, u_name, u_email, u_zipcode, u_addr, u_deaddr, u_phone, u_receive,
u_lastlogin, u_regdate, u_update
from user_t 
where u_id = #{u_id}
</select>

<update id="user_lastlogin" parameterType="UserVO">
update user_t
set u_lastlogin = now()
where u_id = #{u_id}
</update>

```
</details>

### 📺 View

<details><summary>Image
</summary>

<img src="https://github.com/user-attachments/assets/68e0be3a-6794-48be-87d1-66be9bf78014" width="800" height="550">
</details>

 2. ID 찾기
    - 회원가입 할 때 입력한 아이디와 이메일 값을 DB에서 가져와서 사용자가 현재 입력한 값과 비교 
    - 값이 일치할 시 ...