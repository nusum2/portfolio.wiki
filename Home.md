## 🛠 Index (메인 페이지)

### 1.Header
  - 메인 페이지 최상단에 위치.
  - 비로그인 상태에서는 로그인과 회원가입 버튼 출현.
  - 로그인 후에는 로그인한 사용자의 이름과 이메일주소가 나오고 마이페이지, 주문내역, 장바구니 버튼 출현.
### 💻 Code
<details><summary>header.html
</summary>

```html
<!DOCTYPE html>
<html lang="ko" xmlns:th="http://www.thymeleaf.org" xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout">
<th:block th:fragment="headerFragment">
<div  class="d-flex flex-column flex-md-row align-items-center p-3 px-md-4 mb-3 bg-white border-bottom shadow-sm">
  <h5 class="my-0 mr-md-auto font-weight-normal"><a th:href="@{/}" class="text-muted">푸드마트</a></h5>
  <nav class="my-2 my-md-0 mr-md-3">
  	<th:block th:if="${session.login_status == null and session.kakao_status == null and session.naver_status == null}">
    <a class="p-2 text-dark" th:href="@{/user/login}">로그인</a>
    <a class="p-2 text-dark" th:href="@{/user/join}">회원가입</a>
    </th:block>
    <th:block th:if="${session.login_status != null}">
    <span th:text="${session.login_status.u_name}"></span>
    <span>[[${session.login_status.u_email}]]</span>
    <a class="p-2 text-dark" th:href="@{/user/logout}">로그아웃</a>
    </th:block>
    <th:block th:if="${session.kakao_status != null}">
    <span th:text="${session.kakao_status.nickname}"></span>
    <span>[[${session.kakao_status.email}]]</span>
    <a class="p-2 text-dark" th:href="@{/oauth2/kakaologout}">로그아웃</a>
    </th:block>
    <th:block th:if="${session.naver_status != null}">
    <span th:text="${session.naver_status.Response.name}"></span>
    <span>[[${session.naver_status.Response.email}]]</span>
    <a class="p-2 text-dark" th:href="@{/oauth2/naverlogout}">로그아웃</a>
    </th:block>
    <th:block th:if="${session.login_status != null or session.kakao_status != null or session.naver_status != null}">
    <a class="p-2 text-dark" th:href="@{/user/mypage}">마이페이지</a>
    <a class="p-2 text-dark" th:href="@{/order/order_history}">주문내역</a>
    <a class="p-2 text-dark" th:href="@{/cart/cart_list}">장바구니</a>  
    </th:block>  
  </nav>
  </div>
</th:block>
</html>
```
</details>

### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/c76b7eff-c2f5-4d2b-994e-5625f11b1de3" width="70%" height="60%"></p>
<p><img src="https://github.com/user-attachments/assets/b55a05a4-611e-4897-b295-723d3a1e5634" width="70%" height="60%"></p>
</details>

