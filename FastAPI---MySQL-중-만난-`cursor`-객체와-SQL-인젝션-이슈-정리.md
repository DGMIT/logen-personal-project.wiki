온보딩 프로젝트를 진행하며 FastAPI를 사용한 백엔드 개발을 처음으로 본격적으로 경험하게 되었습니다.

이전까지는 백엔드 구조나 흐름이 낯설었기에, ORM을 사용하지 않고 MySQL에 직접 SQL문을 작성하며 데이터베이스와의 통신 방식을 하나씩 익혀보았습니다.

그 과정에서 conn.cursor()라는 코드가 자주 등장했지만, 처음에는 이게 정확히 무엇을 의미하고 왜 필요한지 이해하기 어려웠습니다.

이번 글에서는 제가 실습하며 느꼈던 내용을 바탕으로, 커서(Cursor)의 개념과 역할, 그리고 SQL을 안전하게 실행하는 방법까지 정리해보았습니다.
---

## 커서(Cursor)의 개념

* MySQL과 같은 데이터베이스와 통신하기 위해 Python에서는 **커서라는 객체를 생성해야 합니다.**
* `conn` 객체는 데이터베이스와의 연결을 담당하고,
* `cursor` 객체는 해당 연결 내에서 **SQL 문을 실행하고 결과를 받아오는 역할**을 합니다.

간단히 말해,
`conn`이 데이터베이스와 통로를 연결하는 역할이라면,
`cursor`는 그 통로 안에서 SQL을 실행하고 결과를 주고받는 창구라고 할 수 있습니다.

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

처음에는 `conn.cursor()`의 필요성을 잘 몰라 단순히 따라 썼지만, 직접 실행하면서 커서가 없으면 SQL을 실행하거나 결과를 가져올 수 없다는 점을 분명히 알게 되었습니다.

---

## Python 커서 vs SQL 커서

학습 중에 ‘SQL 커서’라는 용어를 접할 수 있는데, 이는 DB 내부에서 사용하는 커서입니다.

* **Python 커서:** Python 코드에서 DB와 통신할 때 사용하는 객체 (`conn.cursor()`)
* **SQL 커서:** 저장 프로시저나 복잡한 트랜잭션에서 DB 내부적으로 사용하는 커서

초보자라면 Python 커서에 먼저 집중하는 것이 좋습니다.

---

## 커서를 꼭 써야 하는 이유

* SQL 실행과 결과 조회는 커서를 통해서만 가능합니다.
* ORM 없이 SQL문을 직접 작성할 때는 반드시 `conn.cursor()`를 사용해야 합니다.
* 커서를 사용하지 않으면 SQL문을 전송하거나, 결과를 가져올 수 없습니다.

---

## 커서 사용 시 주의사항 및 팁

* 사용 후 `cursor.close()`를 반드시 호출해 리소스를 해제해야 합니다.
* `with` 구문을 사용하면 커서를 자동으로 닫을 수 있어 더 안전합니다.
  - python에서 with절은 주로 자원을 획득하고, 사용하고, 반납할때 주로 사용됩니다.
  - 예를들어 파일을 여는경우, 디비 세션을 사용하는 경우 다른 프로세스들을 위해 반납해야하는데 이러한 코드를 직접 구현은 가능하지만 예외 케이스 및 탈출 조건을 만족하는 케이스에 대해서 리소스를 정리하는 코드까지 중복으로 작성해야하기에 불필요한 작업이 매우 많아진다.
  - 파이썬의 컨텍스트 매니저는 이러한 리소스를 with 문법을 통해 with절 내에서만 액세스를 가능하게 하고 블록을 나가는 경우 어떤 이유든간에 리소스를 해제하게 해줍니다.
  - [with문 정보 출처](https://peps.python.org/pep-0343)

```python
with conn.cursor() as cursor:
    cursor.execute("SELECT * FROM user")
    rows = cursor.fetchall()
```

---

## SQL 인젝션을 막기 위한 안전한 SQL 작성법

SQL문을 문자열로 직접 조합하는 경우, 사용자의 입력값이 SQL문 자체에 영향을 미쳐 보안 문제가 발생할 수 있습니다. 이를 \*\*SQL 인젝션(SQL Injection)\*\*이라고 합니다.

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

위 쿼리는 조건이 항상 참이 되기 때문에, 모든 사용자 정보를 가져오게 됩니다. 이는 명백한 보안 취약점입니다.

---

### 안전한 예시 (파라미터 바인딩 사용)

```python
name = input("이름을 입력하세요: ")
query = "SELECT * FROM user WHERE name = %s"
cursor.execute(query, (name,))
```

이 방식은 입력값을 쿼리 구조와 분리해서 처리하기 때문에, 입력값에 특수문자나 SQL 구문이 포함되어 있어도 단순 문자열로만 인식됩니다. 즉, SQL 인젝션이 얘방됩니다.

---

## 정리

* `cursor`는 Python 코드에서 SQL을 실행하고 결과를 받아오기 위한 필수 객체입니다.
* 직접 SQL을 작성할 때는 `conn.cursor()`를 통해 커서를 생성해야 하며, 사용 후 반드시 닫아야 합니다.
* 사용자 입력이 포함된 SQL문은 반드시 **파라미터 바인딩 (`%s`, `(값,)`)** 형식을 사용해 SQL 인젝션을 예방해야 합니다.