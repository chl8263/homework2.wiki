# 1392081 최원균 과제 
## 목차
* login
* home 
* 학기별 이수 학점 조회 
* 이수 구분별 학점 조회
* 수강 신청하기
* 수강 신청 조회

### login
login 화면은 custom 을 만들었으며 security 를 사용하여 mysql에 저장되어 있는 값을 가지고 custom 된 로그인을 수행합니다
>login.jsp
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
![Alt text](C:/Users/Note/Desktop/새 폴더/login.jpg)
### home

home 화면은 학기별 이수학점 조회, 이수 구분별 학점 조회, 수강신청하기, 수강신청 조회 중 하나를 선택하여 controller 에게 넘겨 줍니다

>home.jsp
	    <div>
		    <p>
			    <a href="${pageContext.request.contextPath}/one">학기별 이수학점 조회 </a>
		    <p>
			    <a href="${pageContext.request.contextPath}/two"> 이수 구분별 학점 조회</a>
		<p>
			<a href="${pageContext.request.contextPath}/three"> 수강신청하기</a>
		<p>
			<a href="${pageContext.request.contextPath}/four"> 수강신청 조회 </a>
		</p>
	</div>


### 학기별 이수학점 조회

학기별 이수 죄회를 클릭시에 controller 는 @RequestMapping("/one") 을 받아 service에게 DAO 에서 결과를 받아 model 에 저장한 값을 요청합니다. 학기별 이수죄회 시에 상세링크를 누른다면 해당학기에 들은 과목들을 출력합니다

>controller
<pre>
@RequestMapping("/one")
	public String showhaks(Model model) {
		List<One> one = hakService.getOne();
		model.addAttribute("one", one);
		return "one";
	}
@RequestMapping("/one_link")
	public String showOne_link(Model model,@RequestParam("year") int year,@RequestParam("semester") int semester) {
		List<Hak> hak = hakService.getOne_link(year,semester);
		model.addAttribute("one_link", hak);
		return "one_link";
	}
</pre>
>service
<pre>
public List<One> getOne() {
		return hakDAO.getOne();
	}
public List<Hak> getOne_link(int year,int semester) {
		return hakDAO.getOne_link(year,semester);
	}
</pre>

>DAO
<pre>
public List<One> getOne() {
		String sqlstatement = "select year,semester ,sum(score) from hak group by year,semester";
		return jdbcTemplate.query(sqlstatement, new RowMapper<One>() {

			@Override // 레코드
			public One mapRow(ResultSet rs, int rowNum) throws SQLException { 
				One one = new One();
				one.setYear(rs.getInt("year"));
				one.setSemester(rs.getInt("semester"));
				one.setScore(rs.getInt("sum(score)"));
				return one;
			}
		});
	}
public List<Hak> getOne_link(int year , int semester) {
		String sqlstatement = "select * from hak where year='"+year+"' and semester='"+semester+"'";
		return jdbcTemplate.query(sqlstatement, new RowMapper<Hak>() {

			@Override // 레코드
			public Hak mapRow(ResultSet rs, int rowNum) throws SQLException {
				Hak hak = new Hak();
				hak.setYear(rs.getInt("year"));
				hak.setSemester(rs.getInt("semester"));
				hak.setCode(rs.getString("code"));
				hak.setName(rs.getString("name"));
				hak.setCheck(rs.getString("check"));
				hak.setScore(rs.getInt("score"));
				return hak;

			}
		});
	}
</pre>

### 이수 구분별 학점 조회
이수 구분별 학점 조회를 선택한다면 지금까지 내가 들은 과목들의 이수구분별로 학점을 나태내며 총학점까지 나타냅니다
>controller
<pre>
@RequestMapping("/two")
	public String showTwo(Model model) {
		List<Two> two = hakService.getTwo();
		Sum total = hakService.sum();
		model.addAttribute("two",two);
		model.addAttribute("sum",total);
		return "two";
	}
</pre>
>service
<pre>
public List<Two> getTwo() {
		return hakDAO.getTwo();
	}
</pre>
>DAO
<pre>
public List<Two> getTwo() {
		String sqlstatement = "select `check` , sum(score) from hak group by `check`";
		return jdbcTemplate.query(sqlstatement, new RowMapper<Two>() {
			@Override // 레코드
			public Two mapRow(ResultSet rs, int rowNum) throws SQLException { // 레코드들을 객체로 바꿔주는 곳 우리가 직접 정의
				Two two = new Two();
				two.setName(rs.getString("check"));
				two.setValue(rs.getInt("sum(score)"));
				return two;
			}
		});
	}
</pre>
### 수강 신청하기
수강신청하기를 누르면 원하는 정보를 입력한후 신청 버튼을 누르게 됩니다 <br>
신청 버튼을 누른다면 controller 의 decreate 에 Mapping 이 되고 DB에 넣는 작업을 수행하게 됩니다.
>controller
<pre>
@RequestMapping("/three")
	public String showThree(Model model) {
		model.addAttribute("three",new Hak());
		return "three";
	}
@RequestMapping("/docreate")
	private String doCreate(Model model, @Valid Hak hak , BindingResult result) {
		
		if(result.hasErrors()) {
			System.out.println("===Form data does not validated");
			List<ObjectError> errors = result.getAllErrors();
			for(ObjectError error : errors) {
				System.out.println(error.getDefaultMessage());
			}
			return "createoffer";
		}
		hakService.insert(hak);
		System.out.println("asdsd");
		return "hak_create";
	}
</pre>
>service
<pre>
public List<Hak> getThree() {
		return hakDAO.getThree();
	}
public void insert(@Valid Hak hak) {
		hakDAO.insert(hak);		
	}
</pre>
>DAO
<pre>
public List<Hak> getThree() {
		String sqlstatement = "select * from hak ";
		return jdbcTemplate.query(sqlstatement, new RowMapper<Hak>() {

			@Override // 레코드
			public Hak mapRow(ResultSet rs, int rowNum) throws SQLException { // 레코드들을 객체로 바꿔주는 곳 우리가 직접 정의
				Hak hak = new Hak();
				hak.setYear(rs.getInt("year"));
				hak.setSemester(rs.getInt("semester"));
				hak.setCode(rs.getString("code"));
				hak.setName(rs.getString("name"));
				hak.setCheck(rs.getString("check"));
				hak.setScore(rs.getInt("score"));
				return hak;

			}
		});
	}
public boolean insert(Hak hak) {
		int year = hak.getYear();
		int semester = hak.getSemester();
		String code = hak.getCode();
		String name = hak.getName();
		String check = hak.getCheck();
		int score = hak.getScore();
		
		String sqlStatement = "insert into hak (year,semester,code,name,`check`,score) values(?,?,?,?,?,?)";
		return (jdbcTemplate.update(sqlStatement,new Object[] {year,semester,code,name,check,score}) ==1);
	}
</pre>
### 수강 신청 조회
수강신청 조회는 2018년도에 사용자가 수강신청을 한 과목들을 DB에 꺼내어 내용을 보여줍니다
>controller
<pre>
@RequestMapping("/four")
	public String showFour(Model model) {
		List<Hak> hak = hakService.getFour();
		model.addAttribute("four", hak);
		return "four";
	}
</pre>
>service
<pre>
public List<Hak> getFour() {
		return hakDAO.getFour();
	}
</pre>
>DAO
<pre>
public List<Hak> getFour() {
		String sqlstatement = "select * from hak where year='2018'";
		return jdbcTemplate.query(sqlstatement, new RowMapper<Hak>() {

			@Override // 레코드
			public Hak mapRow(ResultSet rs, int rowNum) throws SQLException { // 레코드들을 객체로 바꿔주는 곳 우리가 직접 정의
				Hak hak = new Hak();
				hak.setYear(rs.getInt("year"));
				hak.setSemester(rs.getInt("semester"));
				hak.setCode(rs.getString("code"));
				hak.setName(rs.getString("name"));
				hak.setCheck(rs.getString("check"));
				hak.setScore(rs.getInt("score"));
				return hak;
			}
		});
	}
</pre>
