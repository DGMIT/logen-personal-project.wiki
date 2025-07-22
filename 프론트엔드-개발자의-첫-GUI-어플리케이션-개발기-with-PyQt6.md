최근 온보딩 프로젝트에서 **GUI 기능이 포함된 데스크탑 애플리케이션**이 요구사항에 포함되면서, 처음으로 PyQt6를 본격적으로 사용하게 됐습니다.
웹 개발(React, Next.js, Vanilla JS)에 익숙한 상태에서 PyQt를 접하니 낯선 부분도 많았지만, **웹 개발 개념과 비교하면서 이해하니 보다 수월**했습니다.

이 글은 **웹 개발자 입장에서 PyQt6를 어떻게 해석하고 학습했는지**에 대한 정리입니다.

---

## PyQt란?

PyQt는 **C++로 만들어진 Qt 프레임워크를 Python에서 사용할 수 있게 바인딩(binding)한 라이브러리**입니다.

> 바인딩이란 다른 언어에서 기존 라이브러리를 호출할 수 있도록 연결해주는 기술입니다.

PyQt를 사용하면 Python 코드만으로도 **데스크탑 GUI 프로그램**을 만들 수 있습니다.

---

## Qt란?

Qt는 **크로스 플랫폼 GUI 프레임워크**입니다.
한 번 만들어 두면 Windows, macOS, Linux에서도 거의 동일하게 실행되며, 운영체제에 따라 UI 코드를 따로 나눌 필요가 없습니다.

> 웹에서 말하는 크로스브라우징과 비슷한 문제를, Qt는 OS 수준에서 해결합니다.

---

## GUI는 웹이랑 뭐가 다르지?

웹 개발에서도 사용자와 소통하는 시각적 인터페이스를 많이 다루지만, **PyQt의 GUI는 브라우저 없이도 돌아가는 독립 실행 프로그램**이라는 점에서 확실히 다릅니다.

웹이 `<button>`, `<input>` 같은 HTML 태그를 DOM에 추가하는 방식이라면, PyQt는 **위젯 객체를 생성하고 배치하는 방식**으로 UI를 구성합니다.

---

## 웹 개발자 시선에서 본 PyQt 주요 개념

### 1. 위젯 (Widget)

PyQt에서는 버튼, 입력창, 라벨 등 눈에 보이는 모든 UI 요소를 **위젯**이라고 합니다.

* `QPushButton`, `QLabel`, `QLineEdit` 등

> HTML의 `<button>`, `<label>`, `<input>` 태그와 매우 유사한 역할입니다.

---

### 2. 레이아웃 (Layout)

여러 위젯들을 어떻게 배치할지 결정하는 방식입니다.

* `QVBoxLayout`: 세로 정렬
* `QHBoxLayout`: 가로 정렬

> CSS의 `display: flex; flex-direction: column` 같은 구조와 유사합니다.

---

### 3. 시그널 & 슬롯 (Signal & Slot)

PyQt의 이벤트 처리 시스템입니다.

* 사용자가 버튼을 클릭하면 **시그널**이 발생하고,
* 이에 연결된 함수(슬롯)가 실행됩니다.

```python
button.clicked.connect(self.on_click)
```

> JS의 `addEventListener('click', handler)`나 React의 `onClick={handler}`와 거의 같은 구조입니다.

---

### 4. 상속 (Inheritance)

대부분의 PyQt 애플리케이션은 `QMainWindow`나 `QWidget` 같은 클래스를 **상속**받아 자신만의 윈도우 클래스를 만듭니다.

```python
class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
```

> React에서는 주로 함수형 컴포넌트를 조합(Composition)하는 방식이 익숙하지만,
> PyQt는 OOP 스타일 상속을 기본 구조로 삼습니다.

---

### 5. 메서드와 객체 지향

`setText()`, `setWindowTitle()` 등 다양한 메서드로 객체의 속성을 제어합니다.
모든 위젯이 **객체**로 존재하기 때문에, 상태 관리나 동작 제어가 JS 객체 지향 프로그래밍과도 유사합니다.

---

### 6. 이벤트 루프

PyQt 프로그램의 실행 흐름은 `app.exec()`에서 시작되는 **이벤트 루프** 안에서 돌아갑니다.

```python
app = QApplication(sys.argv)
window = MainWindow()
window.show()
app.exec()
```

> 브라우저에서 이벤트 큐와 루프가 돌며 사용자 입력에 반응하는 방식과 매우 유사합니다.

---

### 7. Qt 상수(enum, flag)

PyQt에서는 `Qt` 모듈을 통해 다양한 상수(enum, flag)를 제공합니다.
예를 들어:

```python
from PyQt6.QtCore import Qt

Qt.AlignmentFlag.AlignHCenter
Qt.CheckState.Checked
Qt.Orientation.Horizontal
```

> 웹에서는 이런 상수들을 프로젝트 단에서 직접 정의하거나 외부 라이브러리를 써야 하는 경우가 많지만,
> PyQt는 공식적으로 잘 정리된 enum 구조를 기본 제공해서 코드 가독성과 안정성이 높았습니다.

---

## PyQt 기본 구조 예시

```python
import sys
from PyQt6.QtWidgets import QApplication, QMainWindow, QPushButton

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("My App")

        button = QPushButton("Click me!")
        button.clicked.connect(self.on_click)
        self.setCentralWidget(button)

    def on_click(self):
        print("Button clicked!")

app = QApplication(sys.argv)
window = MainWindow()
window.show()
app.exec()
```

이 구조가 가장 기본적인 PyQt 앱의 형태였습니다.
**window 클래스 만들기 → 위젯 구성 → 이벤트 연결 → 실행**, 이 흐름을 익히니 이후부터는 확장하기도 쉬웠습니다.

---

## 마무리하며

웹 개발자 입장에서 PyQt는 분명 생소한 영역이었습니다. 하지만 기존에 익숙했던 HTML, CSS, JS 개념과 자연스럽게 대응시켜보니 수월하게 이해할 수 있었습니다.

PyQt는 단순히 “Python으로 GUI를 만들 수 있다”는 수준을 넘어서, **설치형 소프트웨어가 필요한 상황**에서 충분히 실용적인 선택지라는 걸 이번 프로젝트를 통해 직접 체감했습니다.
