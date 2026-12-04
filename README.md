# MSGA (My Starcraft Graphics & Audio engine)
<div align="right">
  <b>한국어</b> | <a href="./README_en.md">English</a>
</div> <br>

> *Make Starcraft Great Again — 당신의 유즈맵에 MSG를 더해 보세요.* <br>

| ![1](demo_gif/1.gif) | ![2](demo_gif/2.gif) | ![3](demo_gif/3.gif) |
| :---: | :---: | :---: |
| ![1](demo_gif/4.gif) | ![2](demo_gif/5.gif) | ![3](demo_gif/6.gif) |

<br>MSGA는 기존 스타크래프트의 그래픽, 오디오, UI 한계를 뛰어넘어, 유즈맵 제작자가 스타크래프트 안에서 완전히 새로운 게임을 만들고 플레이할 수 있도록 만들어주는 전용 엔진입니다.<br>

이 프로그램을 사용하기위해선 스타크래프트 리마스터를 구매하셔야하며, 64비트 실행, HD 옵션이 활성화되어 있어야합니다.<br><br>


**1\. 각 파일의 구성**<br><br>

MSGA.exe : MSGA CLI 실행기.<br>
MSGA.dll : 스타크래프트 리마스터에 주입되어 동작하는 엔진.<br>
MSGA_worker.exe : MSGA 스크립트를 실행하는 독립 워커. 샌드박스 환경에서 실행됩니다. (AppContainer + Job object를 사용하기때문에 임시폴더로 복사되어 실행됩니다.)<br><br>


**2\. 사용법**<br><br>

Release 페이지에 들어가서 최신버전을 다운로드 받은뒤 압축을 풀고, MSGA.exe를 더블클릭하여 실행하면 됩니다. <br>
스타크래프트를 여러개 켜두어 별도 pid를 지정하여 실행해야된다면 --pid (PID) 커맨드를 쓰십시오.<br>
MSGA 버전을 확인하고 싶다면 --version 커맨드를 쓰십시오.<br>
본인이 제작한 런처에 MSGA 기능을 가져오는 것도 가능합니다. CREATE_NO_WINDOW 옵션을 주어 실행하고, WriteConsoleInput + stdout으로 텍스트 입출력을 별도로 구현하면 됩니다.<br>

MSGA 사용중 입력가능한 명령어는 이렇습니다.<br><br>

status : 현재 상태를 출력<br>

log : 기록된 각종 로그 출력<br>

sync : MSGA 세이브 데이터 클라우드 동기화<br>

quit : 종료<br>

record arm, record stop, record status : 맵 제작자들이 MSGA 맵을 디버깅할때 사용하는 명령어입니다.<br><br>


**3\. MSGA는 어떻게 작동되나요?** <br><br>

MSGA_Studio로 패키징된 맵에서만 MSGA 기능이 활성화되며 게임의 로직은 여전히 EUD 트리거가 사용됩니다. <br>
MSGA는 그래픽 연출과, 사운드 등 사용자 화면에만 영향을 주기 때문에 MSGA 사용자와 미사용자간의 데이터 불일치가 일어나지 않습니다.<br>
맵 제작자가 호환성을 갖춘 맵을 만든다면 MSGA 사용자와 미사용자가 같은 방에서 같이 게임을 즐길 수 있습니다.<br><br>

<img src="demo_gif/7.gif" width="400" alt="1"> <br>
<sub>호환 맵 : 기존 스타맵에서 그래픽, 사운드 효과만 추가된 맵.</sub> <br><br>
<img src="demo_gif/3.gif" width="400" alt="1"> <br>
<sub>MSGA 전용 맵 : 스타 유닛을 사용하지 않는, MSGA와 순수 EUD 로직으로 돌아가는 맵.</sub> <br><br>


**4\. 사용상 주의할점?** <br><br>

스타크래프트 리마스터의 코드를 패치하여 작동되는 프로그램입니다. <br>
블리자드의 감지 시스템에 감지되어 계정이 밴될 수 있습니다. <br>
MSGA를 사용하여 발생된 문제의 모든 책임은 사용자 본인에게 있으니 동의하지 않으시면 사용하지 마세요.<br><br>


**5\. 악성코드가 들어있는것 아닌지?** <br><br>

MSGA는 스타크래프트 내부 함수를 호출하여 블리자드의 클라우드 서버에 세이브 파일을 동기화하는 것 외엔 외부 서버와 직접 통신을 하지 않습니다.<br>
1번에서 안내한 샌드박스 격리를 위한 MSGA_worker.exe 임시 폴더 복사 실행 외에는, 다른 프로그램을 몰래 생성하거나 실행하지 않습니다.<br>
이를 확인할 방법은 매우 간단하기에 (패킷 스니퍼 사용, 프로세스 모니터링 프로그램 사용 등) 의심되면 직접 확인하시면 됩니다.<br><br>

작동 방식(메모리 주입 및 맵 에셋 보호용 패커 적용)상 안티 바이러스가 오진을 할 가능성이 높습니다.<br>
릴리즈 페이지의 SHA-256 해시값으로 무결성을 확인하신 뒤 예외 처리하여 사용하시면 되고, **불안하면 쓰지 마세요.** <br><br><br>
