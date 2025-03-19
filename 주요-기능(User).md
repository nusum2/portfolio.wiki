## 🛠 User  

### 1. Login
    - 로그인 시 사용자가 입력한 아이디, 비밀번호와 DB에 저장된 값을 비교하여 일치하면 로그인
    - 로그인에 성공하면 session 생성 후 메인 페이지로 이동
    - 네이버, 카카오 로그인 버튼 클릭시 각각의 sns 계정으로 로그인
    - DB에 등록 되어 있지않은 계정일 경우 sns 계정으로 회원가입 진행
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
<details><summary>KakaoLoginController.java
</summary>

```java
@RequestMapping("/oauth2")
@Slf4j
@Controller
@RequiredArgsConstructor
public class KakaoLoginController {
	
	private final KakaoLoginService kakaoLoginService;
	private final UserService userService;
	
	@Value("${kakao.client.id}")
	private String clientId;
	
	@Value("${kakao.redirect.uri}")
	private String redirectUri;
	
	@Value("${kakao.client.secret}")
	private String clientSecret;
	
	//스텝 1단계
	//카카오 로그인 api 서버에게 인가코드를 요청하는 작업
	@GetMapping("/kakaologin")
	public String connect() {
		
		StringBuffer url = new StringBuffer();
		url.append("https://kauth.kakao.com/oauth/authorize?");
		url.append("response_type=code");
		url.append("&client_id=" + clientId);
		url.append("&redirect_uri=" + redirectUri); //http://localhost:9090/oauth2/callback/kakao
		
		//추가옵션 다시 사용자 인증을 수행하고자 할 때 사용
		url.append("&prompt=login");
		
		log.info("인가코드 : " + url.toString());
		
		return "redirect:" + url.toString();
	}
	
	//스텝 2단계
	//카카오 로그인 api에서 callback호출. 카카오 개발자에서 애플리케이션 등록과정에서 아래주소로 설정을 이미 한 상태
	@GetMapping("/callback/kakao")
	public String callback(String code, HttpSession session) {
		
		log.info("code : " + code);
		
		String accessToken = "";
		KakaoUserInfo kakaoUserInfo = null;
		
		try {
			//카카오 로그인 api 서버에게 로그인 인증 성공, 인증토큰을 아용하여 카카오 사용자에 대한 정보를 제공
			accessToken = kakaoLoginService.getAccessToken(code); //인가코드를 통한 인증토큰을 요청
		}catch(Exception ex){
			ex.printStackTrace();
		}
		
		try {
			//카카오 로그인 api 서버에서 보내온 사용자 정보
			kakaoUserInfo = kakaoLoginService.getKakaoUserInfo(accessToken);
		}catch(Exception ex) {
			ex.printStackTrace();
		}
		
		if(kakaoUserInfo != null) {
			log.info("사용자정보 : " + kakaoUserInfo);
			
			//인증을 세션 방식으로 처리
			session.setAttribute("kakao_status", kakaoUserInfo); //인증여부에 사용
			session.setAttribute("accessToken", accessToken); //카카오 로그아웃에 사용
			
			String sns_email = kakaoUserInfo.getEmail();
			
			String sns_login_type = userService.existsUserInfo(sns_email);
			
			if(userService.existsUserInfo(sns_email) == null && userService.sns_user_check(sns_email) == null) {
				//sns 테이블에서 데이터 삽입작업
				SNSUserDto dto = new SNSUserDto();
				dto.setId(kakaoUserInfo.getId().toString());
				dto.setEmail(kakaoUserInfo.getEmail());
				dto.setName(kakaoUserInfo.getNickname());
				dto.setSns_type("kakao");
				
				userService.sns_user_insert(dto);
			}
		}
		
		return "redirect:/";
		
	}
	
	@GetMapping("/kakaologout")
	public String kakaologout(HttpSession session) {
		
		String accessToken = (String) session.getAttribute("accessToken");
		
		if(accessToken != null && !"".equals(accessToken)) {
			try {
				kakaoLoginService.kakaologout(accessToken);
			}catch(JsonProcessingException ex) {
				throw new RuntimeException();
			}
			session.removeAttribute("kakao_status");
			session.removeAttribute("accessToken");
		}
		
		return "redirect:/";
	}
}
```
</details>
<details><summary>KakaoLoginService.java
</summary>

```java
@RequiredArgsConstructor
@Slf4j
@Service
public class KakaoLoginService {
	
	@Value("${kakao.client.id}")
	private String clientId;
	
	@Value("${kakao.redirect.uri}")
	private String redirectUri;
	
	@Value("${kakao.client.secret}")
	private String clientSecret;
	
	@Value("${kakao.oauth.tokenuri}")
	private String tokenuri;
	
	@Value("${kakao.oauth.userinfouri}")
	private String userinfoUri;
	
	@Value("${kakao.user.logout}")
	private String kakaologout;
	
	//https://kauth.kakao.com/oauth/token 주소 호출
	//post
	//Content-type: application/x-www-form-urlencoded;charset=utf-8
	/*
	grant_type : authorization_code
	client_id : 앱 rest api 키
	redirect_uri : 인가코드 리다이렉트
	code : 인가 코드
	client_secret : 보안 강화 코드	
	
	*/
	public String getAccessToken(String code) throws JsonProcessingException{
		
		//1.헤더 생성
		HttpHeaders headers = new HttpHeaders();
		headers.add("Content-type", "application/x-www-form-urlencoded;charset=utf-8");
		
		//2.바디 생성
		MultiValueMap<String, String> body = new LinkedMultiValueMap<>();
		body.add("grant_type", "authorization_code");
		body.add("client_id", clientId);
		body.add("redirect_uri", redirectUri);
		body.add("code", code);
		body.add("client_secret", clientSecret);
		
		//3.헤더 + 바디로 엔티티 구성
		HttpEntity<MultiValueMap<String, String>> tokenKakaoRequest = new HttpEntity<MultiValueMap<String, String>>(body, headers);
		
		//4.Http 요청보내기 (API Server와 통신을 담당하는 기능을 제공하는 클래스)
		RestTemplate restTemplate = new RestTemplate();
		
		ResponseEntity<String> response = restTemplate.exchange(tokenuri, HttpMethod.POST, tokenKakaoRequest, String.class);
		
		//5.Http 응답(JSON) -> Access Token 추출(Parsing)작업
		String responseBody = response.getBody();
		
		log.info("응답데이터 : " + responseBody);
		
		ObjectMapper objectMapper = new ObjectMapper();
		JsonNode jsonNode = objectMapper.readTree(responseBody);
		
		
		
		return jsonNode.get("access_token").asText();
	}
	//액세스 토큰을 이용한 사용자 정보 받아오기
	public KakaoUserInfo getKakaoUserInfo(String accessToken) throws JsonProcessingException {
		
		//1.헤더 생성
		HttpHeaders headers = new HttpHeaders();
		headers.add("Authorization", "Bearer " + accessToken);
		headers.add("Content-type", "application/x-www-form-urlencoded;charset=utf-8");
		
		//2.바디 생성안함. API 메뉴얼에서 필수가 아님.
		
		//3.헤더 + 바디로 엔티티 구성
		HttpEntity<MultiValueMap<String, String>> userInfoKakaoRequest = new HttpEntity<>(headers);
		
		//4.Http 요청보내기
		RestTemplate restTemplate = new RestTemplate();
		
		//5.Http 응답
		ResponseEntity<String> responseEntity = restTemplate.exchange(userinfoUri, HttpMethod.POST, userInfoKakaoRequest, String.class);
		
		String responseBody = responseEntity.getBody();
		
		log.info("응답 사용자 정보 : " + responseBody);
		
		ObjectMapper objectMapper = new ObjectMapper();
		JsonNode jsonNode = objectMapper.readTree(responseBody);
		
		//인증토큰을 이용한 카카오 사용자에 대한 정보를 받아옴
		Long id = jsonNode.get("id").asLong();
		String email = jsonNode.get("kakao_account").get("email").asText();
		String nickname = jsonNode.get("properties").get("nickname").asText();
		
		return new KakaoUserInfo(id, nickname, email);
	}
	
	//카카오 로그아웃 https://kapi.kakao.com/v1/user/logout 헤더는 있고 파라미터는 없는 경우
	//헤더 Authorization: Bearer ${ACCESS_TOKEN}
	public void kakaologout(String accessToken) throws JsonProcessingException {
		
		//http header 생성
		HttpHeaders headers = new HttpHeaders();
		headers.add("Authorization", "Bearer " + accessToken);
		headers.add("Content-type", "application/x-www-form-urlencoded;charset=utf-8");
		
		//http 요청작업
		HttpEntity<MultiValueMap<String, String>> kakaoLogoutRequest = new HttpEntity<>(headers);
		
		//http 요청하기
		RestTemplate restTemplate = new RestTemplate();
		ResponseEntity<String> response = restTemplate.exchange(kakaologout, HttpMethod.POST, kakaoLogoutRequest, String.class);
		
		//리턴된 정보 : json포맷의 문자열
		String responseBody = response.getBody();
		log.info("responseBody:" + responseBody);
		
		//JSON문자열을 java객체로 역직렬화 하거나 java객체를 json으로 직렬화 할때 사용하는 jackson 라이브러리 클래스
		//ObjectMapper 생성 비용이 비싸기때문에 bean/static으로 처리하는 것이 성능에 좋다.
		ObjectMapper objectMapper = new ObjectMapper();
		JsonNode jsonNode = objectMapper.readTree(responseBody);
		
		Long id = jsonNode.get("id").asLong();
		
		log.info("id : " + id);
	}
}
```
</details>
<details><summary>NaverLoginController.java
</summary>

```java
@RequiredArgsConstructor
@RequestMapping("/oauth2")
@Slf4j
@Controller
public class NaverLoginController {
	
	private final NaverLoginService naverLoginService;
	private final UserService userService;
	
	//스텝1
	@GetMapping("naverlogin")
	public String connect() throws UnsupportedEncodingException{
		
		String url = naverLoginService.getNaverAuthorizeUri();
		
		return "redirect:" + url;
	}
	
	//스텝2
	//callback 주소 생성작업 http://localhost:9090/oauth2/callback/naver
	//api 요청 성공시 : http://콜백url/redirect?code={code값}&state
	//
	@GetMapping("/callback/naver")
	public String callBack(NaverCallback callback, HttpSession session) throws Exception {
		
		if(callback.getError() != null) {
			log.info(callback.getError_description());
		}
		//json포맷 응답데이터
		String responseToken = naverLoginService.getNaverTokenUrl(callback);
		
		ObjectMapper objectMapper = new ObjectMapper();
		NaverToken naverToken = objectMapper.readValue(responseToken, NaverToken.class);
		
		log.info("토큰정보 : " + naverToken.toString());
		
		//액세스토큰을 이용한 사용자 정보 받아오기
		String responseUser = naverLoginService.getNaverUserByToken(naverToken);
		NaverResponse naverResponse = objectMapper.readValue(responseUser, NaverResponse.class);
		
		log.info("사용자정보 : " + naverResponse.toString());
		
		String sns_email = naverResponse.getResponse().getEmail();
		
		if(naverResponse != null) {
			session.setAttribute("naver_status", naverResponse);
			session.setAttribute("accessToken", naverToken.getAccess_token());
			
			if(userService.existsUserInfo(sns_email) == null && userService.sns_user_check(sns_email) == null) {
				SNSUserDto dto = new SNSUserDto();
				dto.setId(naverResponse.getResponse().getId());
				dto.setEmail(naverResponse.getResponse().getEmail());
				dto.setName(naverResponse.getResponse().getName());
				dto.setSns_type("naver");
				
				userService.sns_user_insert(dto);
			}
		}
		
		return "redirect:/";
	}
	
	@GetMapping("/naverlogout")
	public String naverlogout(HttpSession session) {
		
		String accessToken = (String) session.getAttribute("accessToken");
		
		naverLoginService.getNaverTokenDelete(accessToken);
		
		if(accessToken != null && !"".equals(accessToken)) {
			session.removeAttribute("naver_status");
			session.removeAttribute("accessToken");
		}
		
		return "redirect:/";
	}
	
}
```
</details>
<details><summary>NaverLoginService.java
</summary>

```java
@Slf4j
@Service
public class NaverLoginService {
	
	@Value("${naver.client.id}")
	private String clientId;
	
	@Value("${naver.redirect.uri}")
	private String redirectUri;
	
	@Value("${naver.client.secret}")
	private String clientSecret;
	
	//https://nid.naver.com/oauth2.0/authorize?response_type=code&client_id=CLIENT_ID&state=STATE_STRING&redirect_uri=CALLBACK_URL
	public String getNaverAuthorizeUri() throws UnsupportedEncodingException {
		
		UriComponents uriComponents = UriComponentsBuilder
				.fromUriString("https://nid.naver.com/oauth2.0/authorize")
				.queryParam("response_type", "code")
				.queryParam("client_id", clientId)
				.queryParam("state", URLEncoder.encode("1234", "UTF-8"))
				.queryParam("redirect_uri", URLEncoder.encode(redirectUri, "UTF-8"))
				.build();
		
		return uriComponents.toString();
	}
	
	public String getNaverTokenUrl(NaverCallback callback) throws Exception {
		
		try {
		
		
		//access token을 받기위한 요청 보내기 작업후 결과값이 json으로 응답
		UriComponents uriComponents = UriComponentsBuilder
				.fromUriString("https://nid.naver.com/oauth2.0/token")
				.queryParam("grant_type", "authorization_code")
				.queryParam("client_id", clientId)
				.queryParam("client_secret", clientSecret)
				.queryParam("code", callback.getCode())
				.queryParam("state", URLEncoder.encode(callback.getState(), "UTF-8"))
				.build();
		
		URL url = new URL(uriComponents.toString());
		HttpURLConnection conn = (HttpURLConnection) url.openConnection();
		conn.setRequestMethod("GET");
		
		int responseCode = conn.getResponseCode();
		BufferedReader br;
		
		// 입력스트림작업.  
		// conn.getInputStream() : 바이트스트림
		// InputStreamReader클래스 : 바이트기반의 스트림을 문자기반스트림으로 변환하는 기능.
		// BufferedReader : 버퍼기능제공 보조스트림
		if(responseCode == 200) {
			br = new BufferedReader(new InputStreamReader(conn.getInputStream()));
		}else {
			br = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
		}
		
		String inputLine;
		StringBuffer response = new StringBuffer();
		while((inputLine = br.readLine()) != null) {
			response.append(inputLine);
		}
		
		br.close();
		log.info("응답데이터 : " + response.toString());
		
		return response.toString();
		}catch (Exception e){
			e.printStackTrace();
		}
		return null;
	}
	
	// https://openapi.naver.com/v1/nid/me
		/*
		 접근 토큰(access token)을 전달하는 헤더
	다음과 같은 형식으로 헤더 값에 접근 토큰(access token)을 포함합니다. 토큰 타입은 "Bearer"로 값이 고정되어 있습니다.
	Authorization: {토큰 타입] {접근 토큰]
		 */
		
	public String getNaverUserByToken(NaverToken naverToken) {
		String accessToken = naverToken.getAccess_token();
		String tokentype = naverToken.getToken_type();
		
		try {
			URL url = new URL("https://openapi.naver.com/v1/nid/me");
			HttpURLConnection conn = (HttpURLConnection) url.openConnection();
			conn.setRequestMethod("GET");
			conn.setRequestProperty("Authorization", tokentype + " " + accessToken);
			
			int responseCode = conn.getResponseCode();
			BufferedReader br;
			
			if(responseCode == 200) {
				br = new BufferedReader(new InputStreamReader(conn.getInputStream()));
			}else {
				br = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
			}
			
			String inputLine;
			StringBuffer response = new StringBuffer();
			while((inputLine = br.readLine()) != null) {
				response.append(inputLine);
			}
			
			br.close();
			log.info("사용자정보 응답데이터 : " + response.toString());
			
			return response.toString();
		}catch(Exception e){
			e.printStackTrace();
		}
		return null;
		
	}
	
		public void getNaverTokenDelete(String access_token) {
			
			try {
			
			
			//access token을 받기위한 요청 보내기 작업후 결과값이 json으로 응답
			UriComponents uriComponents = UriComponentsBuilder
					.fromUriString("https://nid.naver.com/oauth2.0/token")
					.queryParam("grant_type", "delete")
					.queryParam("client_id", clientId)
					.queryParam("client_secret", clientSecret)
					.queryParam("access_token", URLEncoder.encode(access_token, "UTF-8"))
					.build();
			
			URL url = new URL(uriComponents.toString());
			HttpURLConnection conn = (HttpURLConnection) url.openConnection();
			conn.setRequestMethod("GET");
			
			int responseCode = conn.getResponseCode();
			
			log.info("상태코드 : " + responseCode);
			
			}catch (Exception e){
				e.printStackTrace();
			}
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

<select id="existsUserInfo" resultType="String">
select sns_login_type
from user_t
where u_email = #{sns_email}
</select>

<!-- sns 카카오, 네이버 사용자 중복체크 -->
<select id="sns_user_check" parameterType="String" resultType="String">
select email
from sns_user_t
where email = #{sns_email}
</select>

<insert id="sns_user_insert" parameterType="SNSUserDto">
insert into sns_user_t (id, name, email, sns_type)
values (#{id}, #{name}, #{email}, #{sns_type})
</insert>
</mapper>
```
</details>
<details><summary>login.html script
</summary>

```js
<script th:inline="javascript">
	let msg = [[${msg}]]; //'${msg}'
        if(msg == "failID") {
            alert("아이디를 정확히 입력해주세요.");
            document.getElementById("u_id").focus();
        }else if(msg == "failPW") {
            alert("비밀번호를 정확히 입력해주세요.");
            document.getElementById("u_id").focus();
        }
        else if(msg == "success") {
			alert("메일로 아이디를 발송하였습니다.");
        }
</script>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<img src="https://github.com/user-attachments/assets/68e0be3a-6794-48be-87d1-66be9bf78014" width="800" height="550">
</details>

### 2. ID 찾기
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
<details><summary>idfind.html script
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

### 3. 비밀번호 찾기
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
<details><summary>pwfind.html script
</summary>

```js
<script th:inline="javascript">
	let msg =  [[${msg}]];
	 if(msg == "success") {
		alert("임시비밀번호를 메일로 발송하였습니다.");
		location.href = "/user/login";
	 }else if(msg == "failInput") {
	     alert("기본입력정보를 확인해주세요.");
	     document.getElementById("u_id").focus();
	 }else if(msg == "failAuth") {
	     alert("인증코드를 확인해주세요.");
	     document.getElementById("u_id").focus();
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
            data : {receiverMail : $("#u_email").val(), type : "emailPw"},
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

<p><img src="https://github.com/user-attachments/assets/70a645f1-01cb-4892-afce-e39be183e024" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/317bb8e3-e4bf-4d10-a576-031978bf26b1" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/2190171f-179f-48c3-af73-0db7882bc939" width="70%" height="60%"></p>
</details>

### 4. 회원가입
    - 아이디 입력 후 아이디 체크 버튼 클릭시 중복 유무 확인 후 사용가능, 사용불가능 텍스트 표시
    - 이메일 입력 후 인증코드 요청 클릭시 이메일로 인증코드 발송
    - 인증코드 입력란에 코드 입력 후 확인 버튼 클릭시 인증 확인 가능
    - 우편번호 찾기 버튼 클릭시 연동되어 있는 주소 찾기 API 모달 보여줌
    - 회원가입 완료시 메인 페이지로 리다이렉트
 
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

        @GetMapping("join")
	public void joinForm() {
		log.info("join");
	}
	
	@PostMapping("join")
	public String join(UserVO vo) throws Exception {
		
		//비밀번호 암호화
		vo.setU_password(passwordEncoder.encode(vo.getU_password()));
		
		log.info("회원정보 : " + vo);
		userService.join(vo);
		
		
		return "redirect:/user/login";
	}
	
	//아이디 중복체크
	//리턴타입 ResponseEntity 사용시 @ResponseBody 사용할 필요 x, ajax작업은 ResponseEntity 리턴타입 사용 
	@GetMapping("idCheck")
	public ResponseEntity<String> idCheck(String u_id) throws Exception{
		
		log.info("아이디 : " + u_id);
		
		ResponseEntity<String> entity = null;
		
		String idUse = "";
		if(userService.idCheck(u_id) != null) {
			idUse = "no"; //사용불가능
		}else {
			idUse = "yes"; //사용가능
		}
		
		entity = new ResponseEntity<String>(idUse, HttpStatus.OK);
		
		return entity;
	}
}
```
</details>
<details><summary>UserMapper.java
</summary>

```java
public interface UserMapper {
        //회원가입
	void join(UserVO vo);
	//아이디 중복체크
	String idCheck(String u_id);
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

        public void join(UserVO vo) {
		
		userMapper.join(vo);
	}
	
	public String idCheck(String u_id) {
		
		return userMapper.idCheck(u_id);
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
<select id="idCheck" parameterType="String" resultType="String">
select u_id 
from user_t
where u_id = #{u_id}
</select>

<insert id="join" parameterType="UserVO">
insert into user_t(u_id, u_password, u_NAME, u_EMAIL, u_zipcode, u_ADDR, u_deaddr, u_PHONE)
VALUES(#{u_id}, #{u_password}, #{u_name}, #{u_email}, #{u_zipcode}, #{u_addr}, #{u_deaddr}, #{u_phone})
</insert>
</mapper>
```
</details>
<details><summary>join.html script
</summary>

```js
<script>
    $(document).ready(function(){
        let useIDCheck = false; //아이디 중복체크 사용 유무 확인

        $("#btnIDCheck").on("click", function(){
            if($("#u_id").val() == "") {
                alert("아이디를 입력하세요.");
                $("#u_id").focus();
                return;
            }
            $.ajax({
                url : '/user/idCheck',
                type : 'get',
                data : {u_id : $("#u_id").val()},
                dataType : 'text', //text, html, xml, json 값이 사용
                success : function(result) {
                    if(result == "yes") {
                        //alert("사용가능한 아이디입니다.");
                        $("#idCheckmsg").html("사용가능")
                    }else{
                        //alert("사용불가능한 아이디입니다.")
                        $("#idCheckmsg").html("사용불가능")
                        $("#u_id").val(""); //입력한 아이디 삭제
                        $("#u_id").focus();
                    }
                }

            });
        });
        
        $("#btnMailAuthcode").on("click", function(){
            if($("#u_email").val() == "") {
                alert("메일을 입력하세요.");
                $("#u_email").focus();
                return;
            }

            $.ajax({
                url : '/email/authcode',
                type : 'get',
                data : {receiverMail : $("#u_email").val(), type : "emailJoin"},
                dataType : 'text',
                success : function(result) {
                    if(result == "success") {
                        alert("메일로 인증코드가 발급되었습니다.");
                    }
                }
            });
        });
        //인증확인
        $("#btnConfirmAuth").on("click", function(){
            if($("#u_authcode").val() == "") {
                alert("인증코드를 입력하세요.");
                $("#u_authcode").focus();
                return;
            }
            $.ajax({
                url : '/email/confirm_authcode',
                type : 'get',
                data : {authcode : $("#u_authcode").val()},
                dataType : 'text',
                success : function(result) {
                    if(result == "success") {
                        alert("인증이 확인되었습니다.");
                    }else if(result == "fail"){
                        alert("인증코드값을 확인해주세요.");
                    }else if(result == "request") {
                        alert("세션만료.\n인증요청을 다시 진행해주세요.");
                    }
                },
                error : function() {

                }
            });
        });
        //회원가입 버튼
        $("#btnJoin").on("click", function(){
            //console.log("클릭 이벤트");
			alert("회원가입이 완료되었습니다.")
            $("#joinForm").submit();
        });
    });	
    
    </script>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/aeaa654c-d99b-4e31-849a-96bb0876126e" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/bbbe705d-2a5d-444d-9e76-2124292f5fd2" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/93564d87-e4aa-4fc7-bb0d-22663ee7fba6" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/fb61d770-11d4-4e18-9587-72ce0bdc6d69" width="70%" height="60%"></p>
</details>

### 5. Mypage
    - 로그인 상태에서만 조회, 수정 가능
    - 아이디, 이름은 수정 불가능
    - 이메일, 주소, 번호 수정 가능
    - 주소 찾기 API 연동
    - 마이페이지 화면에서 비밀번호 변경과 회원 탈퇴 메뉴로 이동 가능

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

        //일반 로그인 또는 카카오 로그인 구분
	@GetMapping("mypage")
	public void mypage(HttpSession session, Model model) throws Exception {
		
		if(session.getAttribute("login_status") != null) {
			String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
		
			UserVO vo = userService.login(u_id);
			
			model.addAttribute("user", vo);
		}else if(session.getAttribute("kakao_status") != null) {
			KakaoUserInfo kakaoUserInfo = (KakaoUserInfo) session.getAttribute("kakao_status");
			
			//mypage에서 보여줄 정보를 선택적 작업
			UserVO vo = new UserVO();
			vo.setU_email(kakaoUserInfo.getEmail());
			vo.setU_name(kakaoUserInfo.getNickname());
			
			model.addAttribute("user", vo);
			model.addAttribute("msg", "kakao_login");
		}
		
	}

        @PostMapping("/modify")
	public String modify(UserVO vo, RedirectAttributes rttr, HttpSession session) throws Exception{
		
		//인터셉터
		if(session.getAttribute("login_status") == null) return "redirect:/user/login";
		
		String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
		vo.setU_id(u_id);
		
		userService.modify(vo);
		
		rttr.addFlashAttribute("msg", "success");
		
		return "redirect:/user/mypage";
	}
}
```
</details>
<details><summary>UserMapper.java
</summary>

```java
public interface UserMapper {
        //회원 정보 수정
	void modify(UserVO vo);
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

        public void modify(UserVO vo) {
		
		userMapper.modify(vo);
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
<update id="modify" parameterType="UserVO">
update user_t
set u_email = #{u_email}, u_zipcode = #{u_zipcode}, u_addr = #{u_addr}, u_deaddr = #{u_deaddr}, u_phone = #{u_phone}
where u_id = #{u_id}
</update>
</mapper>
```
</details>
<details><summary>mypage.html script
</summary>

```js
<script th:inline="javascript">
			let msg = [[${msg}]];
			if(msg == "success") {
				alert("회원정보가 수정되었습니다.");
		    }
	
			$(document).ready(function(){
		        //수정버튼 클릭시
		        $("#btnModify").on("click", function(){
					if(msg == "kakao_login") {
						alert("SNS로그인 상태이므로 회원수정이 불가능합니다.");
						return;
					}
		            $("#modifyForm").submit();
		        });
		    }); //ready 이벤트 끝
        </script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/5f0084dc-b334-47fd-b478-6ce74be7726a" width="70%" height="60%"></p>
</details>

### 6. 비밀번호 변경
    - 현재 비밀번호, 신규 비밀번호, 신규 비밀번호 확인 입력 
    - 현재 비밀번호가 DB에 저장된 값과 일치하고 신규 비밀번호와 신규 비밀번호 확인에 입력한 값이 일치하면 비밀번호 변경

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

        @GetMapping("/changepw")
	public void changepw() {
		
	}
	@PostMapping("/changepw")
	public String changepw(String cur_pwd, String new_pwd, HttpSession session, RedirectAttributes rttr) throws Exception {
		
		String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
		
		UserVO vo = userService.login(u_id);
		
		String msg = "";
		
		if(vo != null) { //아이디가 존재하는 경우
			//비밀번호 비교 
			if(passwordEncoder.matches(cur_pwd, vo.getU_password())) { //사용자가 입력한 비밀번호와 일치시
				//신규 비밀번호 변경 작업
				String u_password = passwordEncoder.encode(new_pwd);
				userService.changePw(u_id, u_password); //암호화된 패스워드 주입
				msg = "success";
				
			}else { //사용자가 입력한 비밀번호가 불일치시
				msg = "failPW";
			}
		}
		rttr.addFlashAttribute("msg", msg); //jsp에서 msg변수 출력 목적
		
		return "redirect:/user/changepw"; //메인으로 이동
	}
}
```
</details>
<details><summary>UserMapper.java
</summary>

```java
public interface UserMapper {
        //비번 변경
	void changePw(@Param("u_id") String u_id, @Param("new_pwd") String new_pwd);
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

        public void changePw(String u_id, String new_pwd) {
		
		userMapper.changePw(u_id, new_pwd);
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
<update id="changePw" parameterType="map">
update user_t
set u_password = #{new_pwd}
where u_id = #{u_id}
</update>
</mapper>
```
</details>
<details><summary>changepw.html script
</summary>

```js
<script th:inline="javascript">
			let msg = [[${msg}]];
			if(msg == "success") {
				alert("비밀번호가 변경되었습니다.");
		    }else if(msg == "failPW"){
		        alert("현재 비밀번호를 확인해주세요.");
		    }
	
			$(document).ready(function(){
	            //수정버튼 클릭시
	            $("#btnChangePw").on("click", function(){
	                if($("#cur_pwd").val() == "") {
	                    alert("현재 비밀번호를 입력하세요.");
	                    return;
	                }
	                if($("#new_pwd").val() != $("#new_pwd_2").val()) {
	                    alert("신규 비밀번호가 일치하지 않습니다.");
	                    $("#new_pwd_2").focus();
	                    $("#new_pwd_2").val("");
	                    return;
	                }
	                $("#changePwForm").submit();
	            });
	        }); //ready 이벤트 끝
</script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/aa307397-190f-4216-bddc-fbc07233517c" width="70%" height="60%"></p>
</details>

### 7. 회원탈퇴
    - 현재 로그인한 계정의 비밀번호와 사용자가 입력한 비밀번호가 일치할 시 회원탈퇴 진행
    - 회원탈퇴 성공시 메인 페이지로 리다이렉트 
 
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

        @GetMapping("/delete")
	public void delete() {
		
	}
	@PostMapping("/delete")
	public String delete(String u_password, HttpSession session, RedirectAttributes rttr) throws Exception {
		
		String u_id = ((UserVO) session.getAttribute("login_status")).getU_id();
		//비밀번호 컬럼 한개만 필요하지만 로그인정보 사용해도 기능 문제 x
		UserVO vo = userService.login(u_id);
		
		String msg = "";
		String url = "";
		
		if(vo != null) { //아이디가 존재하는 경우
			//비밀번호 비교 
			if(passwordEncoder.matches(u_password, vo.getU_password())) { //사용자가 입력한 비밀번호와 일치시
				//삭제 작업
				userService.delete(u_id);
				session.invalidate();
				msg = "success";
				url = "";
				
			}else { //사용자가 입력한 비밀번호가 불일치시
				msg = "failPW";
				url = "user/delete";
			}
		}
		rttr.addFlashAttribute("msg", msg); //jsp에서 msg변수 출력 목적
		
		return "redirect:/" + url;
	}
}
```
</details>
<details><summary>UserMapper.java
</summary>

```java
public interface UserMapper {
        //탈퇴
	void delete(String u_id);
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

        public void delete(String u_id) {
		
		userMapper.delete(u_id);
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
<delete id="delete" parameterType="String">
delete from user_t
where u_id = #{u_id}
</delete>
</mapper>
```
</details>
<details><summary>delete.html script
</summary>

```js
<script th:inline="javascript">
			let msg = [[${msg}]];
		    if(msg == "failPW"){
		        alert("비밀번호를 확인해주세요.");
		    }
	
			$(document).ready(function(){
	            //회원탈퇴 버튼 클릭시
	            $("#btnDelete").on("click", function(){
	                if($("#u_password").val() == "") {
	                    alert("비밀번호를 입력하세요.");
	                    $("#u_password").focus();
	                    return;
	                }
	                alert("회원탈퇴가 완료되었습니다.");
	                $("#deleteForm").submit();
	            });
	        }); //ready 이벤트 끝
        </script>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/9f81f62d-5db9-4466-a517-815f920ff472" width="70%" height="60%"></p>
</details>

