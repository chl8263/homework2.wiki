# 1392081 최원균 과제 
## 목차
* login
* 학기별 이수 학점 조회 
* 이수 구분별 학점 조회
* 수강 신청하기
* 수강 신청 조회

### login
login 화면은 custom 을 만들었으며 security 를 사용하여 mysql에 저장되어 있는 값을 가지고 custom 된 로그인을 수행합니다
>코드
<body onload='document.loginForm.username.focus();'>

	<div id="login-box">

		<h2>Login with Username and Password</h2>

		<form 
			action="<c:url value="/login"/>" method='POST'>
			<c:if test ="${not empty errorMsg}">
				<div style="color:#ff0000">
					<h3> 로그인 에러 </h3>
				</div>
			</c:if>
			<table>
				<tr>
					<td>User:</td>
					<td><input type='text' name='username' value=''></td>
				</tr>
				<tr>
					<td>Password:</td>
					<td><input type='password' name='password' /></td>
				</tr>
				<tr>
					<td colspan='2'><input name="submit" type="submit"
						value="submit" /></td>
				</tr>
			</table>

			<input type="hidden" name="${_csrf.parameterName}"
				value="${_csrf.token}" />

		</form>
	</div>

</body>
>내용
