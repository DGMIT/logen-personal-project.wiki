# PyQt6 기본 개념과 구조 — 웹 개발과 비교하며 공부한 내용

PyQt6를 공부하면서 여러 낯선 개념들이 많았는데, 웹 개발 환경과 비교하면서 이해하니 훨씬 수월했습니다. 
그래서 이번 글에서는 제가 공부한 PyQt6의 주요 개념들을 웹 개발(React, Next.js, Vanilla JS)과 비교하며 정리해 봤습니다.

---

## 1. 위젯 (Widget)

* PyQt6에서는 버튼, 입력창, 라벨 같은 화면에 보이는 요소들을 ‘위젯’이라고 부릅니다.
* 예를 들어 `QPushButton`, `QLabel`, `QLineEdit` 등이 있습니다.

> 웹에서는 HTML 태그(`<button>`, `<input>`, `<label>` 등)와 비슷한 역할이라고 생각하면 이해가 쉬웠습니다.

---

## 2. 레이아웃 (Layout)

* 위젯들을 화면에 배치하는 방식을 ‘레이아웃’이라고 합니다.
* 대표적인 레이아웃으로 `QVBoxLayout`(세로), `QHBoxLayout`(가로)이 있습니다.

> CSS의 Flexbox, Grid 같은 개념과 비슷해서 친숙했습니다.

---

## 3. 시그널과 슬롯 (Signal & Slot)

* PyQt의 이벤트 처리 시스템인데,
* 버튼 클릭 같은 이벤트가 발생하면 ‘시그널’을 보내고,
* 그 시그널에 반응하는 함수(슬롯)가 실행됩니다.

```python
button.clicked.connect(함수이름)
```

> 자바스크립트의 이벤트 리스너(`addEventListener`)나 React의 `onClick`과 거의 동일한 개념이라 금방 익혔습니다.

---

## 4. 메서드 (Method)

* 클래스 내부에 정의된 함수입니다.
* 예를 들어 `button.setText("클릭!")`은 버튼 텍스트를 바꾸는 메서드입니다.

> React 컴포넌트 함수나 자바스크립트 객체 함수와 비슷한 느낌이었습니다.

---

## 5. 상속 (Inheritance)

* PyQt에서는 보통 `QMainWindow` 같은 클래스를 상속받아 새로운 클래스를 만듭니다.

```python
class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
```

> 웹 개발에서는 컴포넌트 재사용에 조합(composition)을 더 많이 쓰는데,
> PyQt는 객체지향적으로 상속을 적극 활용하는 점이 인상적이었습니다.

---

## 6. `super()`

* 부모 클래스 메서드를 호출할 때 씁니다.
* 보통 부모 클래스의 초기화 메서드를 호출하는 데 사용합니다.

---

## 7. 이벤트 루프 (Event Loop)

* PyQt 프로그램의 핵심 실행 흐름입니다.
* `app.exec()`를 호출하면 이벤트 루프가 시작되고,
* 프로그램이 사용자 입력을 기다리면서 계속 실행됩니다.

> 브라우저 이벤트 루프와 비슷한 개념이라 이해하기 쉬웠습니다.

---

## 8. 공부하며 작성한 기본 구조 예시

```python
import sys
from PyQt6.QtWidgets import QApplication, QMainWindow, QPushButton

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("My App")

        button = QPushButton("Click me!")
        button.clicked.connect(self.button_clicked)
        self.setCentralWidget(button)

    def button_clicked(self):
        print("Button clicked!")

app = QApplication(sys.argv)
window = MainWindow()
window.show()
app.exec()
```

---

## 마무리하며

PyQt6를 공부하면서 웹 개발과 비교하며 이해하니 훨씬 쉽게 다가왔습니다.
