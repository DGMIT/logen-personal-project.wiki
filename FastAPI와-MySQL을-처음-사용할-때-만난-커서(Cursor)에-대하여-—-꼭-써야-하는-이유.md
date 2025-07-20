FastAPI로 백엔드 개발을 시작하며 ORM 없이 MySQL에 직접 SQL문을 작성해보았습니다.  
그 과정에서 `conn.cursor()`가 무엇인지, 왜 필요한지 처음에는 이해하기 어려웠습니다.

이번 글에서는 제가 직접 경험한 내용을 바탕으로 커서의 개념과 역할, 사용법을 정리해 보았습니다.

---

## 커서(Cursor)의 개념

- MySQL과 같은 데이터베이스와 통신하기 위해 Python에서는 **커서라는 객체를 생성해야 합니다.**  
- `conn` 객체는 데이터베이스와 연결을 담당하고,  
- `cursor` 객체는 해당 연결 내에서 SQL 문을 실행하고 결과를 받아오는 역할을 합니다.

간단히 말해,  
**`conn`이 데이터베이스와 통로를 연결하는 역할이라면, `cursor`는 그 통로 안에서 SQL을 실행하고 결과를 주고받는 창구와 같습니다.**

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
````

처음에는 `conn.cursor()`의 필요성을 잘 알지 못해 단순히 따라 썼지만, 직접 실행하며 커서가 SQL 쿼리를 보내고 결과를 받는 데 필수적이라는 점을 깨달았습니다.

---

## Python 커서와 SQL 내부 커서의 차이

학습하다 보면 ‘SQL 커서’라는 데이터베이스 내부 커서 문법을 접할 수 있습니다. 하지만 이는 Python에서 사용하는 커서와 별개의 개념입니다.

* Python 커서는 “Python 코드와 데이터베이스 간 소통을 위한 객체”이고,
* SQL 커서는 “데이터베이스 내부 저장 프로시저 등에서 사용하는 고급 기능”입니다.

따라서 처음에는 Python 커서에 집중하는 것이 좋습니다.

---

## 커서를 꼭 써야 하는 이유

* SQL 실행과 결과 수신은 커서가 담당하기 때문에 필수적입니다.
* ORM 없이 직접 SQL을 작성할 때는 반드시 `conn.cursor()`를 호출해야 합니다.
* 커서를 사용하지 않으면 쿼리를 전송하거나 결과를 받을 수 없습니다.

---

## 커서 사용 시 주의사항 및 팁

* 커서 사용 후에는 반드시 `cursor.close()`를 호출해 리소스 누수를 방지해야 합니다.
* `with` 구문을 활용하면 자동으로 커서를 닫아주어 더욱 안전하고 편리합니다.

```python
with conn.cursor() as cursor:
    cursor.execute("SELECT * FROM user")
    rows = cursor.fetchall()
```

* SQL 인젝션 예방을 위해 `execute()` 호출 시 파라미터 바인딩(`%s`와 튜플)을 반드시 사용해야 합니다.
