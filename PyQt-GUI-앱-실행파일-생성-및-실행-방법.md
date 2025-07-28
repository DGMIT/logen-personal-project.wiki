<p>PyQt로 만든 GUI 애플리케이션을 백엔드를 배포했다고 가정하고 누구나 쉽게 사용할 수 있는 실행파일로 만들어보고 싶었습니다.  <br>
단순히 <code inline="">.py</code> 파일로 실행하는 것보다, 더 직관적인 경험을 제공하고 싶었고,<br>
<strong>개발자 환경이 아닌 사용자도 더블클릭 한 번으로 실행할 수 있게</strong> 해보고 싶었습니다.</p>
<p>이를 위해 <code inline="">PyInstaller</code>를 사용했고, 그 과정에서의 시행착오와 이유까지 정리했습니다.</p>
<hr>
<h2>1. 왜 PyInstaller를 사용했나?</h2>
<p>PyInstaller는 Python으로 만든 GUI 앱을 <code inline="">.exe</code>(Windows), <code inline="">.app</code>(macOS), 실행가능 파일(Linux) 형태로 만들 수 있는 가장 널리 쓰이는 빌드 도구입니다.</p>
<p> 사용한 이유는:</p>
<ul>
<li>
<p>GUI 앱이라 콘솔창이 안 뜨는 형태로 만들 수 있음</p>
</li>
<li>
<p>의존성을 자동으로 추적해서 한 파일로 묶을 수 있음</p>
</li>
<li>
<p>간단한 명령어로 실행파일 생성이 가능함</p>
</li>
</ul>
<hr>
<h2>2. 설치 방법</h2>
<pre><code class="language-bash">pip install pyinstaller
</code></pre>
<p>별도의 설정 없이 설치만으로 사용이 가능했습니다.</p>
<hr>
<h2>3. 실행파일 생성하기</h2>
<p>다음과 같은 명령어로 실행파일을 생성했습니다:</p>
<pre><code class="language-bash">pyinstaller --noconfirm --noconsole --onefile main.py --name smarttaskmanager
</code></pre>
<h3>옵션을 이렇게 선택한 이유:</h3>
<ul>
<li>
<p><code inline="">--noconfirm</code>: 실행할 때마다 기존 빌드 덮어쓰기 자동으로 진행되도록 설정</p>
</li>
<li>
<p><code inline="">--noconsole</code>: PyQt는 GUI 앱이기 때문에 콘솔 창이 뜨지 않도록 설정</p>
</li>
<li>
<p><code inline="">--onefile</code>: 실행파일을 하나로 묶으면 배포나 전달이 훨씬 간편해짐</p>
</li>
<li>
<p><code inline="">--name smarttaskmanager</code>: 프로젝트 이름 그대로 실행파일 이름을 지정해 일관성 유지</p>
</li>
</ul>
<hr>
<h2>4. 생성된 파일 확인</h2>
<p>명령어 실행 후 폴더 구조는 다음과 같았습니다:</p>
<pre><code>.
├── build/
├── dist/
│   ├── smarttaskmanager        # macOS/Linux 실행파일
│   └── smarttaskmanager.app    # macOS GUI 앱 (더블클릭용)
├── main.py
├── smarttaskmanager.spec
</code></pre>
<p>Windows에서는 <code inline="">dist/smarttaskmanager.exe</code>가 생성됩니다.</p>
<ul>
<li>
<p><code inline="">.app</code>은 macOS에서 Finder로 실행 가능</p>
</li>
<li>
<p><code inline="">smarttaskmanager</code> (확장자 없는 파일)는 터미널에서 실행되는 CLI 앱</p>
</li>
<li>
<p><code inline="">.spec</code> 파일은 이후 커스터마이징할 때 사용되며, 자동 생성됩니다</p>
</li>
</ul>
<hr>
<h2>5. 실행 방법</h2>
<h3>macOS에서</h3>
<pre><code class="language-bash">./dist/smarttaskmanager           # 터미널에서 실행
open dist/smarttaskmanager.app    # GUI 앱으로 실행
</code></pre>
<h3>Windows에서</h3>
<pre><code class="language-cmd">.\dist\smarttaskmanager.exe       # CLI 또는 더블클릭으로 실행
</code></pre>
<blockquote>
<p>앱 형태로 배포되니 <strong>더블클릭만으로도 실행되는 것</strong>이 정말 편리했습니다.</p>
</blockquote>
<hr>
<h2>6. 공유할 땐 압축해서 보내기</h2>
<p>실행파일은 다음과 같이 공유해야 한다고 합니다.</p>
<ul>
<li>
<p><code inline="">dist/</code> 안의 실행파일만 <code inline="">.zip</code>으로 압축</p>
</li>
<li>
<p>클라우드, 메일, USB 등으로 전달</p>
</li>
</ul>
<blockquote>
<p>특히 macOS의 <code inline="">.app</code> 파일은 압축하지 않고 보내면 <strong>“손상된 앱”으로 인식</strong>되는 경우가 있어 반드시 <code inline="">.zip</code> 압축 후 전달하는게 좋다고합니다.</p>
</blockquote>
<hr>
<h2>7. <code inline="">.gitignore</code>에 추가한 이유</h2>
<pre><code class="language-gitignore"># PyInstaller 결과물
dist/
build/
*.spec
</code></pre>
<p>이렇게 설정한 이유는 다음과 같습니다:</p>
<ul>
<li>
<p><strong>운영체제마다 실행파일이 다르게 생성</strong>되므로, Git에 올려도 다른 환경에서는 실행 불가</p>
</li>
<li>
<p>실행파일은 바이너리라 Git 저장소 용량만 차지하고, <strong>코드 변경 추적 대상이 아님</strong></p>
</li>
<li>
<p>빌드된 실행파일은 언제든 다시 생성할 수 있기 때문에 굳이 버전관리할 필요가 없음</p>
</li>
</ul>
<hr>
<h2>8. 정리하며 느낀 점</h2>
<p>실행파일로 만들면서 배운 건 단순히 PyInstaller 사용법뿐 아니라:</p>
<ul>
<li>
<p><strong>배포를 고려한 프로젝트 구조가 중요</strong>하다는 점</p>
</li>
<li>
<p><strong>사용자 입장에서 앱을 실행한다는 건 어떤 의미인지</strong>를 생각하게 된 점</p>
</li>
<li>
<p><strong>Mac/Windows/Linux 환경마다 실행파일 구조와 실행 방식이 다름</strong>을 체감했다는 점</p>
</li>
</ul>

물론입니다! 아이콘 설정 방법을 앞에 추가하고, 그 뒤에 Pillow 트러블슈팅 내용을 이어 붙인 최종 벨로그용 글을 아래와 같이 구성해드렸습니다:

---

## PyInstaller 아이콘 설정 및 Pillow 관련 빌드 오류 해결 후기

### 아이콘 설정 방법

PyInstaller로 실행 파일을 만들 때, 앱 아이콘을 설정하려면 `--icon` 옵션을 사용합니다.

예시:

```bash
pyinstaller --noconfirm --noconsole --onefile --name smarttaskmanager --icon=./app_image.png main.py
```

주의할 점:

* macOS는 `.icns` 포맷의 아이콘만 지원합니다.
* `.png` 이미지를 그대로 넣으면 자동 변환을 시도하지만, 이 기능을 사용하려면 `Pillow` 패키지가 설치되어 있어야 합니다.

---
# 추가

## PyInstaller 빌드 오류: Pillow가 없어서 아이콘 처리 실패한 문제 해결 후기

### 상황

FastAPI + PyQt 프로젝트를 PyInstaller로 `.app` 또는 `.exe`로 패키징하려고 했는데, 아래와 같은 오류가 발생했다:

```
ModuleNotFoundError: No module named 'PIL'
...
ValueError: Received icon image './app_image.png' which exists but is not in the correct format.
...
If Pillow is installed, automatic conversion will be attempted. Please install Pillow or convert your 'png' file to one of ('icns',) and try again.
```

### 원인

* PyInstaller가 `.png` 아이콘을 macOS 앱 아이콘으로 변환하려면 `Pillow`(PIL 패키지)가 필요함
* 하지만 가상환경에 Pillow가 설치되어 있지 않아, 변환에 실패하면서 빌드도 실패함

### 해결 방법

1. 가상환경에서 Pillow 설치:

```bash
pip install Pillow
```

2. 다시 빌드 시도:

```bash
pyinstaller --noconfirm --noconsole --onefile --name smarttaskmanager --icon=./app_image.png main.py
```

### 결과

* Pillow 설치 후 아이콘 자동 변환이 성공적으로 진행되었고, 빌드도 문제없이 완료됨

### 참고

* macOS에서는 아이콘 포맷이 `.icns`만 지원되기 때문에, Pillow 없이 `.png`를 사용하면 에러 발생 가능
* 아이콘을 직접 `.icns`로 변환해도 되지만, Pillow 설치가 훨씬 간단하고 빠른 해결 방법임


### 참조
- https://coding-kindergarten.tistory.com/84
- https://jiwift.tistory.com/entry/PyInstaller-%ED%8C%8C%EC%9D%B4%EC%8D%ACPython-%EB%B0%B0%ED%8F%AC%EB%A5%BC-%EC%9C%84%ED%95%9C-exe-%EC%8B%A4%ED%96%89-%ED%8C%8C%EC%9D%BC%EC%9D%84-%EB%A7%8C%EB%93%9C%EB%8A%94-%EB%B0%A9%EB%B2%95