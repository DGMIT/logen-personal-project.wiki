## FastAPI + MySQL 실습에서 배운 커서(Cursor)와 안전한 SQL 실행 방식

온보딩 프로젝트를 진행하며 FastAPI를 사용한 백엔드 개발을 처음으로 본격적으로 경험하게 되었습니다.

이전까지는 백엔드의 구조나 흐름이 낯설었기에, ORM을 사용하지 않고 MySQL에 직접 SQL문을 작성하며 데이터베이스와의 통신 방식을 하나씩 익혀보았습니다.

그 과정에서 `conn.cursor()`라는 코드가 자주 등장했지만, 처음에는 이것이 정확히 무엇을 의미하며 왜 필요한지 이해하기 어려웠습니다.

이번 글에서는 제가 실습하며 느낀 내용을 바탕으로, **커서(Cursor)의 개념과 역할**, 그리고 **SQL을 안전하게 실행하는 방법**까지 정리해보았습니다.

---

## 커서(Cursor)의 개념

* MySQL과 같은 데이터베이스와 통신하기 위해 Python에서는 **커서(Cursor)라는 객체를 생성해야 합니다.**
* `conn` 객체는 데이터베이스와의 연결을 담당하고,
* `cursor` 객체는 해당 연결 내에서 **SQL 문을 실행하고 결과를 받아오는 역할**을 합니다.

간단히 말해,
`conn`이 데이터베이스와 연결된 통로라면,
`cursor`는 그 통로를 통해 SQL을 실행하고 결과를 주고받는 창구라고 할 수 있습니다.

---

## 실제 코드 예시

```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    user="root",
    password="1234",
    database="mydb"
)

cursor = conn.cursor()
cursor.execute("SELECT * FROM user WHERE id = %s", (1,))
result = cursor.fetchone()
print(result)

cursor.close()
conn.close()
```

처음에는 `conn.cursor()`의 필요성을 잘 알지 못해 단순히 따라 썼지만, 직접 실행해보며 **커서가 SQL 쿼리를 보내고 결과를 받는 데 필수적이라는 점**을 깨달았습니다.

---

## Python 커서 vs SQL 커서

학습 중에 ‘SQL 커서’라는 용어를 접할 수 있는데, 이는 데이터베이스 내부에서 사용하는 커서 문법입니다.

* **Python 커서**는 Python 코드와 데이터베이스 간의 소통을 위한 객체이고,
* **SQL 커서**는 데이터베이스 내부에서 저장 프로시저 등에서 사용하는 고급 기능입니다.

처음 학습할 때는 Python 커서에 집중하는 것이 좋습니다. 두 개념은 사용 목적과 환경이 다릅니다.

---

## 커서를 꼭 써야 하는 이유

* SQL 실행과 결과 수신은 커서가 담당하기 때문에 필수적입니다.
* ORM 없이 SQL문을 직접 작성할 경우, 반드시 `conn.cursor()`를 호출해야 합니다.
* 커서를 사용하지 않으면 SQL 쿼리를 전송하거나 결과를 받을 수 없습니다.

---

## 커서 사용 시 주의사항 및 팁

* 커서 사용이 끝난 후에는 `cursor.close()`를 호출해 리소스를 해제해야 합니다.
* `with` 구문을 활용하면 커서를 자동으로 닫을 수 있어 더욱 안전하고 편리합니다.

```python
with conn.cursor() as cursor:
    cursor.execute("SELECT * FROM user")
    rows = cursor.fetchall()
```

Python에서 `with` 구문은 주로 자원을 획득하고 사용한 뒤 자동으로 정리할 때 사용됩니다.
예를 들어 파일을 열거나 DB 세션을 사용할 때 직접 자원 해제 코드를 작성할 수도 있지만,
예외 상황을 포함해 다양한 종료 조건을 모두 처리해야 하므로 번거롭습니다.

파이썬의 컨텍스트 매니저는 이러한 리소스를 `with` 문법으로 감싸서,
블록을 벗어나는 순간 어떤 상황에서도 자동으로 정리해주므로 더욱 안정적인 코드를 작성할 수 있게 해줍니다.
([[with 문 관련 공식 문서 보기](https://peps.python.org/pep-0343)](https://peps.python.org/pep-0343))

---

## SQL 인젝션을 막기 위한 안전한 SQL 작성법

SQL문을 문자열로 직접 조합하는 경우, 사용자의 입력값이 SQL문 구조에 영향을 줄 수 있어 보안 문제가 발생할 수 있습니다. 이를 \*\*SQL 인젝션(SQL Injection)\*\*이라고 합니다.

### 잘못된 예시 (SQL 인젝션에 취약)

```python
name = input("이름을 입력하세요: ")  # 예: "홍길동' OR 1=1 --"
query = f"SELECT * FROM user WHERE name = '{name}'"
cursor.execute(query)
```

**입력값 예시:**

```
홍길동' OR 1=1 --
```

**실제로 실행되는 쿼리:**

```sql
SELECT * FROM user WHERE name = '홍길동' OR 1=1 --'
```

이처럼 조건이 항상 참이 되면서, 데이터베이스에 있는 모든 사용자 정보를 조회할 수 있게 됩니다. 이는 명백한 보안 취약점입니다.

---

### 안전한 예시 (파라미터 바인딩 사용)

```python
name = input("이름을 입력하세요: ")
query = "SELECT * FROM user WHERE name = %s"
cursor.execute(query, (name,))
```

이 방식은 사용자의 입력값을 쿼리 구조와 분리해 처리합니다.
입력값에 특수문자나 SQL 구문이 포함되어 있어도 단순 문자열로 인식되기 때문에,
SQL 인젝션을 효과적으로 예방할 수 있습니다.

---

## 정리

* `cursor`는 Python 코드에서 SQL을 실행하고 결과를 받아오기 위한 필수 객체입니다.
* SQL문을 직접 작성할 경우, `conn.cursor()`를 통해 커서를 생성하고, 사용이 끝나면 반드시 닫아야 합니다.