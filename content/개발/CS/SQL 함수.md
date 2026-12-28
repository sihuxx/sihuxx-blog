## 1. 기본 함수

|함수|주로 쓰는 상황|실무 예|예시 → 결과|
|---|---|---|---|
|`lower`|소문자로 통일|이메일을 대소문자 구분 없이 검색|`lower('SQL')` → `sql`|
|`upper`|대문자로 통일|소문자로 입력한 쿠폰 코드를 대문자로 바꿔 비교|`upper('sql')` → `SQL`|
|`initcap`|단어 첫 글자만 대문자|영문 이름을 `Hong Gildong` 형식으로 표시|`initcap('hello SQL')` → `Hello Sql`|
|`concat`|문자열 2개 합치기|성과 이름을 합쳐 표시|`concat('Data', 'Base')` → `DataBase`|
|`length`|글자 수 세기|비밀번호·전화번호의 길이 검사|`length('SQL PLUS')` → `8`|
|`instr`|문자의 위치 찾기|이메일의 `@` 유무 확인|`instr('DATABASE', 'A')` → `2`|
|`ltrim`|왼쪽 문자 제거|`000123`의 앞 0을 제거해 `123`으로 표시|`ltrim('000123', '0')` → `123`|
|`rtrim`|오른쪽 문자 제거|고정 길이 파일에서 읽은 값의 뒤쪽 공백 제거|`rtrim('1500', '0')` → `15`|
|`replace`|문자 바꾸기|전화번호·사업자번호의 하이픈 제거|`replace('010-12', '-', '')` → `01012`|
|`nullif`|두 값이 같으면 `null`|0으로 나누는 오류 방지 `total / nullif(cnt, 0)`|`nullif(90, 85)` → `90`|
|`coalesce`|`null`이 아닌 첫 번째 값 선택|휴대전화, 집 전화, 이메일 순으로 연락처 선택|`coalesce(null, 'C', 'D')` → `C`|

## 2. SQL 예시

```sql
-- substr: 상품 분류별 매출 집계
select substr(product_code, 1, 2) as category, sum(price) as total
from orders
group by substr(product_code, 1, 2);

-- trim: 공백을 제거하고 회원 저장
insert into member (id, uname) values (trim(' java01 '), trim(' 김자바 '));

-- nvl: 할인이 없으면 0원으로 계산
select order_no, price - nvl(discount, 0) as pay_amount from orders;

-- ||: 송장에 출력할 전체 주소
select addr1 || ' ' || addr2 as full_addr from orders;

-- lpad: 6자리 주문번호
select lpad(order_no, 6, '0') as order_no from orders;

-- rpad: 이름 칸을 20자리로 맞추기
select rpad(uname, 20, ' ') as name_field from member;

-- nvl2: 배송 상태 표시
select order_no, nvl2(delivery_date, '배송완료', '배송준비') as status from orders;
```