## 🛠 User  

 1. Login
    - 로그인 시 사용자가 입력한 아이디, 비밀번호와 DB에 저장된 값을 비교하여 일치하면 로그인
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
</mapper>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<img src="https://github.com/user-attachments/assets/68e0be3a-6794-48be-87d1-66be9bf78014" width="800" height="550">
</details>

 2. ID 찾기
    - 이메일 입력 후 인증코드발송 버튼 클릭시 입력된 이메일로 인증코드 발송
    - 아이디 찾기 버튼 클릭시 사용자가 입력한 이름, 이메일, 인증코드를 DB와 세션에 저장된 값과 비교 후 일치하면 이메일로 아이디 발송 
    - 정상 진행 되었다면 아이디 찾기 버튼 클릭시 로그인 화면으로 리다이렉트도 같이 진행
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

        //아이디 찾기 폼
	@GetMapping("/idfind")
	public void idfindForm() {
		
	}
	@PostMapping("/idfind")
	public String idfindOk(String u_name, String u_email, String authcode, HttpSession session, RedirectAttributes rttr) throws Exception {
		
		String url = "";
		String msg = "";
		
		//인증코드 확인 작업
		if(authcode.equals(session.getAttribute("authcode"))) {
			//이름과 메일주소를 확인
			String u_id = userService.idfind(u_name, u_email);
			if(u_id != null) {
			    //아이디를 내용으로 메일 발송 작업
			    String subject = "Foodmart 아이디를 보냅니다.";
			    EmailDTO dto = new EmailDTO("Foodmart", "Foodmart", u_email, subject, u_id);
			    
			    emailService.sendMail("emailIDResult", dto, u_id);
			    
			    session.removeAttribute("authcode");
			    
			    msg = "success";
			    url = "user/login";
			    rttr.addFlashAttribute("msg", msg);
			    
			}else {
				msg = "failID";
				url = "user/idfind";
			}
			
			
		}else {
			msg = "failAuthCode";
			url = "user/idfind";
		}
		rttr.addFlashAttribute("msg", msg);
		return "redirect:/" + url;
	}
}
```
</details>
<details><summary>UserMapper.java
</summary>

```java
public interface UserMapper {
        //아이디찾기
	String idfind(@Param("u_name") String u_name, @Param("u_email") String u_email);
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

        public String idfind(String u_name, String u_email) {
		
		return userMapper.idfind(u_name, u_email);
	}
}
```
</details>
<details><summary>EmailController.java
</summary>

```java
@RequiredArgsConstructor
@RequestMapping("/email/*")
@Slf4j
@RestController
public class EmailController {
	
	private final EmailService emailService;
	
	//스프링이 밑작업 자동으로 처리
	//EmailDTO dto = new EmailDTO();
	//dto.setReceiverMail("입력한 메일주소")
	@GetMapping("/authcode")
	public ResponseEntity<String> authcode(String type, EmailDTO dto, HttpSession session) {
		log.info("dto : " + dto); //dto.toString()으로
		
		ResponseEntity<String> entity = null;
		
		String authcode = "";
		for(int i=0; i<6; i++) {
			authcode += String.valueOf((int)(Math.random() * 10));
		}
		log.info("인증코드 : " + authcode);
		
		//사용자가 자신의 메일에서 발급받은 인증코드를 읽고 회원가입시 인증확인란에 입력 하게되면 서버에서 비교목적의 인증코드를 세션방식으로 메모리에 저장
		session.setAttribute("authcode", authcode);
		
		try {
			//메일발송
			
			//메일 제목 작업
			if(type.equals("emailJoin")) {
				dto.setSubject("푸드마트 회원가입 메일인증코드입니다.");
			}else if(type.equals("emailID")) {
				dto.setSubject("푸드마트 아이디 찾기 메일인증코드입니다.");
			}else if(type.equals("emailPw")) {
				dto.setSubject("푸드마트 비밀번호 찾기 메일인증코드입니다.");
			}
			
			
			emailService.sendMail(type, dto, authcode);
			entity = new ResponseEntity<String>("success", HttpStatus.OK); //200
		} catch (Exception e) {
			e.printStackTrace();
			entity = new ResponseEntity<String>(HttpStatus.INTERNAL_SERVER_ERROR); //500
		}
		
		return entity;
	}
	//인증확인
	@GetMapping("/confirm_authcode")
	public ResponseEntity<String> confirm_authcode(String authcode, HttpSession session) {
		
		ResponseEntity<String> entity = null;
		
		//세션이 유지되고있는동안
		if(session.getAttribute("authcode") != null) {
			if(authcode.equals(session.getAttribute("authcode"))) {
				entity = new ResponseEntity<String>("success", HttpStatus.OK);
				session.removeAttribute("authcode"); //서버의 메모리 초기화
		}else{
			entity = new ResponseEntity<String>("fail", HttpStatus.OK);
		}
		}else{ //세션이 소멸되었을 경우
			entity = new ResponseEntity<String>("request", HttpStatus.OK);
		}
		
		return entity;
	}
}
```
</details>
<details><summary>EmailService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class EmailService {
	
	//EmailConfig.java 파일의 JavaMailSender()메소드가 스프링에서 실행되어 리턴되는 타입의 객체
	//bean 생성 및 등록작업 후 아래 객체에 주입해준다.
	private final JavaMailSender mailSender;
	
	//타임리프 템플릿 사용용 필드
	private final SpringTemplateEngine templateEngine;
	
	
	public void sendMail(String type, EmailDTO dto, String authcode) {
		
		type = Constants.MAILFOLDERNAME + "/" + type;
		
		//메일 구성 정보 담당(받는사람, 보내는 사람, 받는 사람 메일주소, 본문내용)
		MimeMessage mimeMessage = mailSender.createMimeMessage();
		
		try {			
			//타임리프 사용용 코드 구성
			MimeMessageHelper mimeMessageHelper = new MimeMessageHelper(mimeMessage, false, "UTF-8");
			mimeMessageHelper.setTo(dto.getReceiverMail()); //메일수신자
			mimeMessageHelper.setFrom(new InternetAddress(dto.getSenderMail(), dto.getSenderName()));
			mimeMessageHelper.setSubject(dto.getSubject()); //메일 제목
			mimeMessageHelper.setText(setContext(authcode, type), true); //메일 본문 내용, HTML 여부
			
			//메일 발송기능
			mailSender.send(mimeMessage);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	public void sendMail(EmailDTO dto, String[] emailArr) {
		
		//메일구성정보 담당(받는사람, 보내는 사람, 받는사람 메일주소, 본문내용)
		MimeMessage mimeMessage = mailSender.createMimeMessage();
		
		try {
			
			// 메일템플릿으로 타임리프 사용목적으로 아래코드가 구성됨.
			MimeMessageHelper mimeMessageHelper = new MimeMessageHelper(mimeMessage, false, "UTF-8");
            			
			mimeMessageHelper.setTo(emailArr); // 메일 수신자
            
            
            
            mimeMessageHelper.setFrom(new InternetAddress(dto.getSenderMail(), dto.getSenderName()));
            mimeMessageHelper.setSubject(dto.getSubject()); // 메일 제목
            mimeMessageHelper.setText(dto.getMessage(), true); // 메일 본문 내용, HTML 여부
			
			// 메일발송기능
			mailSender.send(mimeMessage);
		}catch(Exception e) {
			e.printStackTrace();
		}			
	}
        //타임리프를 통한 html 적용
	//String authcode : 인증코드, String type : email.html
	public String setContext(String authcode, String type) {
		Context context = new Context();
		context.setVariable("authcode", authcode);
		
		return templateEngine.process(type, context);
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

<select id="idfind" resultType="String">
select u_id
from user_t
where u_name = #{u_name}
and u_email = #{u_email}
</select>
</mapper>
```
</details>
<details><summary>idfind.html
</summary>

```js
<script th:inline="javascript">
		    let msg = [[${msg}]]; //'${msg}'
		    if(msg == "failID") {
		        alert("이름과 메일 정보를 확인해주세요.");
		        document.getElementById("u_email").focus();
		    }else if(msg == "failAuthCode") {
		        alert("인증코드를 확인해주세요.");
		        document.getElementById("authcode").focus();
		    }
		    
		$(document).ready(function(){
		        //메일 인증코드
		        $("#btnMailAuthcode").on("click", function(){
		          if($("#u_email").val() == "") {
		              alert("메일을 입력하세요.");
		              $("#u_email").focus();
		              return;
		          }
		
		          $.ajax({
		              url : '/email/authcode',
		              type : 'get',
		              data : {receiverMail : $("#u_email").val(), type : "emailID"},
		              dataType : 'text',
		              success : function(result) {
		                  if(result == "success") {
		                      alert("메일로 인증코드가 발급되었습니다.");
		                  }
		              }
		          });
		      });
		      });
    </script>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/3338fa77-4628-464c-9aa5-d0d3fac2f339" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/307d3669-3d36-4c93-844d-2854f7db6502" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/ef953eb3-c0e1-4167-b7bb-97e5aaac399e" width="70%" height="60%"></p>
</details>

 3. 비밀번호 찾기
    - 이메일 입력 후 인증코드발송 버튼 클릭시 입력된 이메일로 인증코드 발송
    - 비밀번호 재설정 버튼 클릭시 사용자가 입력한 아이디, 이름, 이메일, 인증코드를 DB와 세션에 저장된 값과 비교 후 일치하면 임시 비밀번호 생성 후 이메일로 발송 
    - 사용자의 비밀번호를 생성된 임시 비밀번호로 변경 후 로그인 화면으로 리다이렉트

### 💻 Code

<details><summary>UserController.java
</summary>

```java
RequestMapping("/user/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class UserController {
	
	private final UserService userService;
	
	private final PasswordEncoder passwordEncoder;
	
	private final EmailService emailService;

        //비밀번호 찾기 폼
	@GetMapping("/pwfind")
	public void pwfindForm() {
		
	}
	@PostMapping("/pwfind")
	public String pwfindOk(String u_id, String u_name, String u_email, String authcode, HttpSession session, RedirectAttributes rttr) throws Exception {
		
		String url = "";
		String msg = "";
		
		if(authcode.equals(session.getAttribute("authcode"))) {
			//사용자가 입력한 3개 정보(아이디, 이름, 이메일)를 조건으로 사용하여, 이메일을 db에서 가져온다
			String d_email = userService.pwfind(u_id, u_name, u_email);
			if(d_email != null) {
				//임시 비밀번호 생성
				String tempPw = userService.getTempPw(); // - 를 제거
				
				//암호화된 비밀번호
				String enc_pw = passwordEncoder.encode(tempPw);
				
				userService.tempPwUpdate(u_id, enc_pw);
				
				EmailDTO dto = new EmailDTO("Foodmart", "Foodmart", d_email, "임시 비밀번호입니다.", tempPw);
				
				emailService.sendMail("emailPwResult", dto, tempPw); //타임리프 파일명
				
				session.removeAttribute("authcode");
				
				msg = "success";
				url = "user/pwfind";
				
			}else {
				url = "user/pwfind";
				msg = "failInput";
			}		
		}else {
			url = "user/pwfind";
			msg = "failAuth";
		}
		rttr.addFlashAttribute("msg", msg);
		return "redirect:/" + url;
	}
}
```
</details>
<details><summary>UserMapper.java
</summary>

```java
public interface UserMapper {

        //비번찾기
	String pwfind(@Param("u_id")String u_id ,@Param("u_name") String u_name, @Param("u_email")String u_email);
	//임시 비밀번호
	void tempPwUpdate(@Param("u_id") String u_id, @Param("enc_pw") String enc_pw);
}
```
</details>
<details><summary>UserService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class UserService {

        public String pwfind(String u_id, String u_name, String u_email) {
		
		return userMapper.pwfind(u_id, u_name, u_email);
	}
	
	//임시비밀번호 10자리 생성
	public String getTempPw() {
		
		return UUID.randomUUID().toString().replaceAll("-", "").substring(0,10);
	}
	
	
	public void tempPwUpdate(String u_id, String enc_pw) {
		
		userMapper.tempPwUpdate(u_id, enc_pw);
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
<select id="pwfind" resultType="String" parameterType="map">
select u_email
from user_t
where u_id = #{u_id}
and u_name = #{u_name}
and u_email = #{u_email}
</select>

<update id="tempPwUpdate" parameterType="map">
update user_t
set u_password = #{enc_pw}
where u_id = #{u_id}
</update>
</mapper>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/70a645f1-01cb-4892-afce-e39be183e024" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/317bb8e3-e4bf-4d10-a576-031978bf26b1" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/2190171f-179f-48c3-af73-0db7882bc939" width="70%" height="60%"></p>
</details>
