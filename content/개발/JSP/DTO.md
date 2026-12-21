> **DTO**는 테이블의 한 행(학생 1명)을 담는 전용 클래스입니다. 기초02에서 `row[0]`처럼 번호로 꺼내던 값을 `getStd_no()`처럼 이름으로 꺼내는 구조로 바꾸고, 여기에 학생정보 수정 기능을 더하는 과제입니다.

```
[등록]  insert.jsp → POST /insert → InsertServlet → 입력값 → DTO → INSERT
[조회]  /list → ListServlet → DB → List<StudentDTO> → select.jsp
[수정]  select.jsp [수정] → GET /update?std_no=학번 → UpdateServlet(doGet) → DTO 1개 → update.jsp
        update.jsp [수정] → POST /update → UpdateServlet(doPost) → UPDATE → /list
```

## 0. 기초02 → 기초03 변경점

|기초02|기초03|이유|
|---|---|---|
|`String std_no = getParameter(...)`|`dto.setStd_no(getParameter(...))`|입력값을 DTO 한 덩어리로 다룸|
|`String[] row`|`StudentDTO`|번호 대신 이름(getter)으로 접근|
|`List<String[]>`|`List<StudentDTO>`|타입만 보고 항목 구조 파악|
|`<%= row[0] %>`|`<%= dto.getStd_no() %>`|화면 코드만 읽어도 의미 파악|
|(없음)|`UpdateServlet` + `update.jsp`|학생 1명을 DTO 하나로 주고받는 수정 기능|

```
src
├─ controller : InsertServlet(수정), ListServlet(수정), UpdateServlet(신규)
├─ model      : StudentDTO(신규)
└─ DBPKG      : DBConnect(그대로)
WebContent    : select.jsp(수정), update.jsp(신규), 나머지 그대로
```

## 1. StudentDTO.java

**조건**

- 패키지 `model`, 클래스 `StudentDTO`
- private 필드 2개 (`std_no`, `std_nm`)
- getter, setter 각 2개
- 생성자 2개 (기본, 학번, 성명)

```java
package model;

public class StudentDTO {
	private String std_no; // 학번 (컬럼 이름과 동일하게)
	private String std_nm; // 성명

	public StudentDTO() {} // 기본 생성자: 빈 상자 만들기

	public StudentDTO(String std_no, String std_nm) { // 학번, 성명을 받는 생성자
		this.std_no = std_no;
		this.std_nm = std_nm;
	}

	public String getStd_no() { return std_no; }
	public void setStd_no(String std_no) { this.std_no = std_no; }

	public String getStd_nm() { return std_nm; }
	public void setStd_nm(String std_nm) { this.std_nm = std_nm; }

	public String toString() { // 객체 내용을 문자열로 출력 (디버깅용)
		return "StudentDTO [std_no=" + std_no + ", std_nm=" + std_nm + "]";
	}
}
```

핵심

- 필드는 `private`, 접근은 getter, setter로만 (캡슐화)
- getter, setter 이름은 `get/set + 필드 이름(첫 글자 대문자)`: `std_no` → `getStd_no()`
- 매개변수가 있는 생성자를 만들면 기본 생성자가 자동으로 생기지 않으므로 둘 다 직접 작성
- 이클립스 자동 생성: Source › Generate Getters and Setters

DTO와 VO의 차이

||DTO|VO|
|---|---|---|
|뜻|계층 사이에 데이터를 나르는 객체|값 자체를 나타내는 객체|
|특징|getter, setter로 값을 넣고 꺼냄|만든 뒤 값이 바뀌지 않음(setter 없음)|

- 현장에서 setter가 있는 `XxxVO`는 이름만 VO이고 역할은 DTO인 경우가 대부분
- 이번 과제는 데이터를 나르는 것이 목적이라 DTO

## 2. InsertServlet.java (등록)

**조건**

- 입력값 2개를 `new StudentDTO()` + setter로 담기
- INSERT의 `?` 2개에 getter로 꺼낸 값 지정
- 나머지(주소, 인코딩, 알림, 이동)는 기초02와 동일

```java
@WebServlet("/insert")
public class InsertServlet extends HttpServlet {
	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8"); // 한글 깨짐 방지 (getParameter 전에)

		// 1) 입력값 → DTO (setter로 담기)
		StudentDTO dto = new StudentDTO();
		dto.setStd_no(request.getParameter("std_no"));
		dto.setStd_nm(request.getParameter("std_nm"));

		Connection con = null;
		PreparedStatement pstmt = null;
		String msg = "", url = "";

		try {
			con = DBConnect.getConnection();
			pstmt = con.prepareStatement(
				"INSERT INTO tmp_student_202105 (std_no, std_nm) VALUES (?, ?)");
			// 2) DTO → SQL (getter로 꺼내기)
			pstmt.setString(1, dto.getStd_no());
			pstmt.setString(2, dto.getStd_nm());
			pstmt.executeUpdate();

			msg = "학생 등록이 완료되었습니다.!";
			url = "list";
		} catch (Exception e) {
			e.printStackTrace();
			msg = "등록 실패 : 이미 등록된 학번이거나 입력값을 확인하세요.";
			url = "insert.jsp";
		} finally {
			try { if (pstmt != null) pstmt.close(); } catch (SQLException e) {}
			try { if (con != null) con.close(); } catch (SQLException e) {}
		}

		response.setContentType("text/html; charset=UTF-8");
		PrintWriter out = response.getWriter();
		out.println("<script>");
		out.println("alert('" + msg + "');");
		out.println("location.href = '" + url + "';");
		out.println("</script>");
	}
}
```

핵심

- 입력값은 DTO 하나로 묶여 다니고, SQL은 DTO에서 값을 꺼내 사용
- Spring + MyBatis에서도 같은 모양: 입력값 → DTO는 Spring이, DTO → SQL(`#{std_no}`)은 MyBatis가 대신 처리
- 그래서 필드, getter, setter 이름 규칙 준수가 중요 (Spring과 MyBatis가 이름으로 메서드를 찾음)

## 3. ListServlet.java, select.jsp (학생현황)

**조건**

- 행마다 `StudentDTO`를 만들어 `List<StudentDTO>`에 담기
- `select.jsp`는 getter로 출력, `관리` 열에 `update?std_no=학번` 수정 링크

```java
// ListServlet.doGet
List<StudentDTO> list = new ArrayList<StudentDTO>();
// ... 연결, SELECT std_no, std_nm FROM tmp_student_202105 ORDER BY std_no ASC ...
while (rs.next()) {
	StudentDTO dto = new StudentDTO(); // 반복마다 새 객체 (밖에서 한 번만 만들면 전부 마지막 값)
	dto.setStd_no(rs.getString("std_no"));
	dto.setStd_nm(rs.getString("std_nm"));
	list.add(dto);
}
request.setAttribute("list", list);
request.getRequestDispatcher("select.jsp").forward(request, response);
```

```jsp
<%@ page import="java.util.List" %>
<%@ page import="model.StudentDTO" %>
<%
	List<StudentDTO> list = (List<StudentDTO>) request.getAttribute("list");
%>

<table class="list">
	<tr><th>학번</th><th>이름</th><th>관리</th></tr>
	<% for (StudentDTO dto : list) { %>
	<tr>
		<td><%= dto.getStd_no() %></td>
		<td><%= dto.getStd_nm() %></td>
		<td><a href="update?std_no=<%= dto.getStd_no() %>">수정</a></td>
	</tr>
	<% } %>
</table>
```

핵심

- DTO를 쓰는 JSP는 `page import`에 `model.StudentDTO` 필수
- 수정 링크는 주소 뒤 `?std_no=값`으로 학번을 전달 (GET 요청)
- Spring에서는 JSP의 `${dto.std_no}`가 `getStd_no()`를 대신 호출 → getter 이름이 틀리면 화면에 값이 안 나옴

## 4. UpdateServlet.java (수정)

**조건**

- 주소 `/update`, 한 서블릿에서 GET과 POST를 나눠 처리
- `doGet`: 학번으로 1명 조회 → DTO 하나에 담아 `update.jsp`로 forward
- `doPost`: 입력값을 DTO에 담고 학번 조건으로 성명 UPDATE → 알림 `수정되었습니다.` 후 `/list`

수정은 요청이 두 번 오가는 구조

||doGet|doPost|
|---|---|---|
|요청|select.jsp의 수정 링크|update.jsp의 [수정] 버튼 (form 전송)|
|SQL|`SELECT ... WHERE std_no = ?`|`UPDATE ... SET std_nm = ? WHERE std_no = ?`|
|DTO|조회 결과를 DTO 1개에 담아 화면으로|입력값을 DTO에 담아 SQL에 사용|
|응답|`update.jsp`로 forward|알림 후 `/list`로 이동|

```java
@WebServlet("/update")
public class UpdateServlet extends HttpServlet {

	// 수정 화면 열기 (링크 클릭 = GET)
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		String std_no = request.getParameter("std_no");
		StudentDTO dto = null;
		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;

		try {
			con = DBConnect.getConnection();
			pstmt = con.prepareStatement(
				"SELECT std_no, std_nm FROM tmp_student_202105 WHERE std_no = ?");
			pstmt.setString(1, std_no);
			rs = pstmt.executeQuery();
			if (rs.next()) { // 기본키 조건이라 0행 또는 1행 → while이 아니라 if
				dto = new StudentDTO();
				dto.setStd_no(rs.getString("std_no"));
				dto.setStd_nm(rs.getString("std_nm"));
			}
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			try { if (rs != null) rs.close(); } catch (SQLException e) {}
			try { if (pstmt != null) pstmt.close(); } catch (SQLException e) {}
			try { if (con != null) con.close(); } catch (SQLException e) {}
		}

		request.setAttribute("dto", dto); // 이름표 "dto"
		request.getRequestDispatcher("update.jsp").forward(request, response);
	}

	// 수정 저장 (form 전송 = POST)
	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");

		StudentDTO dto = new StudentDTO();
		dto.setStd_no(request.getParameter("std_no"));
		dto.setStd_nm(request.getParameter("std_nm"));

		Connection con = null;
		PreparedStatement pstmt = null;
		String msg = "", url = "";

		try {
			con = DBConnect.getConnection();
			pstmt = con.prepareStatement(
				"UPDATE tmp_student_202105 SET std_nm = ? WHERE std_no = ?");
			pstmt.setString(1, dto.getStd_nm()); // SET의 ?가 1번
			pstmt.setString(2, dto.getStd_no()); // WHERE의 ?가 2번
			pstmt.executeUpdate();

			msg = "수정되었습니다.";
			url = "list";
		} catch (Exception e) {
			e.printStackTrace();
			msg = "수정에 실패했습니다.";
			url = "list";
		} finally {
			try { if (pstmt != null) pstmt.close(); } catch (SQLException e) {}
			try { if (con != null) con.close(); } catch (SQLException e) {}
		}

		response.setContentType("text/html; charset=UTF-8");
		PrintWriter out = response.getWriter();
		out.println("<script>");
		out.println("alert('" + msg + "');");
		out.println("location.href = '" + url + "';");
		out.println("</script>");
	}
}
```

핵심

- 링크 클릭은 GET, `method="post"` form 전송은 POST → 같은 주소(`/update`)라도 `doGet`과 `doPost`가 나눠 처리
- 바인딩 변수 번호는 SQL에 `?`가 나온 순서 (SET이 1번, WHERE가 2번)
- UPDATE에 WHERE가 없으면 모든 행이 바뀜
- `setAttribute`의 이름표(`"dto"`)와 JSP의 `getAttribute("dto")`가 같아야 함
- `doGet`은 forward, 요청이 DB를 바꾸는 `doPost`는 forward 대신 목록으로 이동

Spring에서의 같은 구조

```java
@GetMapping("/update")   // 수정 화면 열기 (doGet)
public String form(@RequestParam("std_no") String std_no, Model model) { ... }

@PostMapping("/update")  // 수정 저장 (doPost)
public String update(StudentDTO dto) { ...; return "redirect:/list"; }
```

## 5. update.jsp (수정 화면)

**조건**

- 제목 `학생정보수정`, form은 POST로 `/update` 호출
- 학번 칸은 읽기 전용(`readonly`) + 안내 문구 `※ 학번은 수정할 수 없음`
- 두 칸에 현재 값 채우기 (getter), 버튼 `수정`

```jsp
<%@ page import="model.StudentDTO" %>
<%
	StudentDTO dto = (StudentDTO) request.getAttribute("dto");
%>

<h2>학생정보수정</h2>
<form name="frm" method="post" action="update" onsubmit="return checkForm();">
	<table>
		<tr>
			<th>학번</th>
			<td>
				<input readonly type="text" name="std_no" value="<%= dto.getStd_no() %>" maxlength="5">
				<br><span class="note">※ 학번은 수정할 수 없음</span>
			</td>
		</tr>
		<tr>
			<th>성명</th>
			<td><input type="text" name="std_nm" value="<%= dto.getStd_nm() %>" maxlength="10"></td>
		</tr>
		<tr>
			<td colspan="2"><input type="submit" value="수정" class="btn"></td>
		</tr>
	</table>
</form>
```

readonly vs disabled

|속성|화면|form 전송 시|
|---|---|---|
|`readonly`|일반 칸과 똑같이 보이고 글자만 고칠 수 없음|값이 전송됨 → 서버가 어느 학생인지 앎|
|`disabled`|회색으로 흐려지고 클릭도 안 됨|값이 전송되지 않음 → 학번을 받을 수 없음|

핵심

- 입력칸에 현재 값을 채우는 방법은 `value="<%= getter %>"`
- 학번은 UPDATE의 WHERE 조건에 쓰이므로 반드시 전송되어야 함 → `readonly`

## 6. 배열 vs DTO 정리

|비교|`String[]` (기초02)|DTO (기초03)|
|---|---|---|
|꺼내기|`row[0]`, 몇 번 칸인지 외워야 함|`dto.getStd_no()`, 이름만 보고 파악|
|실수 발견|실행해야 오류|오타는 이클립스가 바로 빨간 줄|
|값이 늘어날 때|칸 번호가 밀려 여러 곳 수정|필드와 getter만 추가|
|주고받기|값마다 따로 넘기거나 번호 약속 필요|객체 하나로 서블릿 ↔ JSP ↔ (기초04) DAO|

## 7. Spring Boot와 연결

|이번 과제|Spring Boot|
|---|---|
|`getParameter` + setter로 DTO에 담기|Controller 매개변수 `(StudentDTO dto)`에 자동 바인딩|
|`pstmt.setString(1, dto.getStd_no())`|MyBatis `#{std_no}`가 getter 호출|
|rs → DTO → `list.add`|`resultType="StudentDTO"`로 `List<StudentDTO>` 자동 생성|
|`if (rs.next())`로 1명 조회|매퍼가 DTO 1개 반환|
|`location.href` 이동|`return "redirect:/list";`|
|필드, getter, setter 직접 작성|Lombok `@Getter @Setter @NoArgsConstructor`|

- 기초04에서 등록, 조회, 수정 DB 코드를 DAO 클래스로 모으고 삭제 기능 추가