# 덕성여자대학교 공개SW체험캠프 : Track1 - Git/uftrace
2018년 10월 4일(목) ~ 2018년 10월 5일(금)
***
### H조 ###
**김서린**(컴퓨터학과17) 921sunnyday@gmail.com

**하수경**(컴퓨터학과17) hasoo55@naver.com

**송인서**(IT미디어공학과17) songinseo0910@duksung.ac.kr



***

## 1) Git/Github PR로 README 파일에 팀원 이름쓰기 실습 ##
`mkdgit touch README`로 새 파일을 만든다. `git clone "https://github.com/<계정명>/dossh.git"`을 해주고 `git add README`를 해준다. `notepad README`로 메모장을 열어 자기이름을 입력하고 저장한다. `cat README로 README`의 내용을 읽는다. `git commit`를 해준 다음 `git push origin master`로 push해준다. 그리고 folk한 페이지에서 `new pull-request`를 해줌으로써 `pull requests`를 해준다. merge를 하기 전에 rebase를 쓰는 이유는 commit을 깔끔하게 일렬로 줄을 세워서 정리해주기 위함이다. 즉, branch가 많아 commit들이 충돌하는 문제가 생기는 것을 예방해준다. rebase쓰는 방법은 다음과 같다. folk후 clone했던 프로젝트 경로로 이동하여 upstream을 추가(`git remote add upstream "<project url>"`)한다. 그다음, fetch를 이용하여 dev 브랜치를 가져온다. git status로 현재 나의 브랜치가 develop인지 확인하고, git rebase로 rebase를 해준다. 수정이 필요한 부분이 있다면, `git commit —amend`를 이용하여 수정해주고 `git rebase —continue`로 마무리해주면 된다, rebase를 해준 후 merge를 해주어야하는데 충돌이 발생하여 merge가 활성화되지 않는다. 이 때 각 pull request해주었던 파일에 들어가서 내용을 수정해준다. 

(1)
```bash
<<<<<<< master
commit
=======
pull
>>>>>>> master
```

(2)
```bash
<<<<<<< develop
commit
=======
pull
>>>>>>> master
```
(1), (2)의 내용에 해당하는 부분을 삭제하여 충돌되는 부분이 없도록 파일을 수정해준다. 충돌 부분이 사라지면 merge 버튼이 활성화되고 그대로 merge해주어 하나의 파일로 만들어준다.

### troubleshooting1) Push/Pull-Request/Rebase 충돌 문제 ###



Local(본인 노트북 ,PC) 에 기록된 commit 들과 Github 에 먼저 push 하여 저장된 commit 들의 commit ID 가 일치하지 않아 충돌이 생긴 상태이다.

![image01](https://user-images.githubusercontent.com/41552919/46532424-b54e4a00-c8db-11e8-887e-5083c2d760e3.png)


**해결**
`--force` 옵션을 이용하여 강제로 push해주면 된다.

### troubleshooting2) 계정 정보 삭제 ###
계정 변경을 하기 전 계정 정보를 삭제하기 위해 `git config --global --unset credential.helper`, `git config --system --unset credential.helper`를 실행했으나 권한 없음으로 인해 오류가 난다.

![2](https://user-images.githubusercontent.com/41552919/46532534-30affb80-c8dc-11e8-8834-5e0fde46c3f9.PNG)

**해결**
git-bash를 관리자 모드로 실행한 후 `git config --system --unset credential.helper`를 실행하면 정상적으로 실행된다.
***

## 2) uftrace 프로젝트 소개 ##
### uftrace란? ###

uftrace는 c/c++로 작성된 프로그램의 실행을 추적하고 분석하는 도구이다. 
printf의 장점에서 +⍺되는 개념이라 생각하면 된다. library와 kernal 함수를 같이 추적 가능하다는 점이다. git을 사용한다면, review와 discussion이 진행되면서도 오픈소스에 걸맞은 구조가 된다는 점이라는 강점이 생긴다. uftrace만의 장점이 많은데, 트레이싱하는 것이 언제 얼마나 어떤 함수가 래핑되어 도는지 알 수 있다. 각 함수를 추적하고 시간 간격을 표시한다. 이 점은 모르는 소스를 사용할 때에 문제점을 추적할 때, 비효율적인 부분, 즉 비효율적인 함수를 찾아 최적화를 쉽게 할 수 있다.
더 나아가, 캐시 미스가 나면 활용도가 떨어지게 되는데, 자세한 실행 흐름을 보여주며, 실행 환경과 관련된 다양한 정보를 보여준다.


### virtualbox + ubuntu server 세팅법 ###

수업시간에 권장한 것을 기반으로 하면, 
-Oracle VM VirtualBox를 설치한 후 새로 만들기
-이름 : linux, 버전 : Ubuntu (64-bit)→메모리 크기 4096MB→(기본값으로 설정)→파일 위치 및 크기 20.00GB로 설정 후, IDE컨트롤러 옵션에 `ubuntu- 18.04.1-live-server-amd64.iso`를 지정한다.

사용자 이름과 암호를 설정하고 ubuntu설치가 완료되면 로그인 한 후 아래의 커맨드를 입력한다.
```console
$ sudo apt-get install build-essential git libelf-dev
$ sudo apt-get update
$ sudo apt-get -y upgrade
```

### uftrace 설치방법 ###

virtualbox가 세팅이 완료된 후, 아래의 명령어로 uftrace를 설치할 수 있다.
```console
$ git clone https://github.com/namhyung/uftrace.git
$ cd uftrace
$ make
$ sudo make install
```


### uftrace 사용법 ###

강의 때 다룬 몇 가지 명령어를 간략히 적어보자면

· **record** 프로그램을 실행하고 추적 데이터를 저장하여 가장 많이 호출된 함수를 찾을 수 있다.

· **replay** 추적 데이터에서 프로그램 실행을 보여준다.

· **report** 추적 데이터의 실적 통계를 보여준다.

· **info** 추적 데이터의 시스템 및 프로그램 정보를 보여준다.

· **graph** 추적 데이터에서 함수 호출 그래프를 보여준다.

· 이외에도, uftrace에서 데이터를 생성하고, Chrome tracing tool(`chrome://tracing`)을 사용하면 소스코드를 시각적으로 이해하기에 좋다.

![chrome_tracing](https://user-images.githubusercontent.com/41552919/46533870-2b08e480-c8e1-11e8-8175-ba4318d4f5e3.PNG)

_`chrome://tracing`에서 `clang_internal.json`을 로드한 화면._

***

## 3) uftrace osseu17 실습 설명 ##
_*실습을 위해 가상머신에 [예제 파일](https://github.com/Taeung/uftrace-osseu17)을 clone한다.(`git clone "https://github.com/Taeung/uftrace-osseu17"`)_

### `$ uftrace info` ###

![virtualbox_linux_05_10_2018_11_09_59](https://user-images.githubusercontent.com/41552919/46534567-8d62e480-c8e3-11e8-9a03-166d04c23468.png)

프로그램 실행 환경, 프로세스 정보를 확인할 수 있다.


### `$ uftrace graph` ###

![virtualbox_linux_05_10_2018_11_10_578](https://user-images.githubusercontent.com/41552919/46534682-06fad280-c8e4-11e8-87aa-9462cc41c5dd.png)

함수가 호출되는 과정과 실행 시간을 그래프로 보여준다.

### `$ uftrace replay` ###

![virtualbox_linux_05_10_2018_11_10_22](https://user-images.githubusercontent.com/41552919/46534881-a029e900-c8e4-11e8-8fd8-a22e108b4261.png)

함수가 호출되는 과정을 출력한다. 위 화면은 `main`부터 depth를 3으로 지정(`uftrace replay -D 3 -F main`)한 출력이다.


### `$ uftrace report` ###

![d](https://user-images.githubusercontent.com/41552919/46535275-d6b43380-c8e5-11e8-8952-5ebc5f6f33ad.PNG)

각 함수별로 총 실행시간(total time), 코드 실행 시간(self time), 호출 횟수(calls)를 요약해서 보여준다. `graph`나 `replay`보다는 좀 더 직관적으로 프로세스를 확인할 수 있다.

원하는 항목을 기준으로 sorting도 가능하다. 아래 화면은 self time으로 정렬(`$ uftrace report -s self`)한 출력이다.

![s](https://user-images.githubusercontent.com/41552919/46535490-812c5680-c8e6-11e8-8b1c-3144be386d52.PNG)

***

## 참여후기 ###
**`김서린`** 캠프 첫날에는 Github 개념을 처음으로 접하게 되어 다소 생소하고 어렵게 느껴졌다. 하지만, 개발자님께서 직접 실습해보면서 익히는 것이 가장 좋은 방법이라고 설명해주시면서, 기본적인 add-commit-push과정에 대하여 반복적으로 연습시켜주셨다. 둘째 날, 팀을 구성하여 Git/Github PR로 이름 쓰기 실습을 해보면서, Github의 가장 기본인 add-commit-push의 과정을 정확하게 이해할 수 있게 되었다. rebase와 merge과정 중, 충돌문제 해결에 어려움을 겪기도 했으나 팀원 전원이 직접 다양한 방법을 제시하여 충돌문제를 해결해보면서, Github를 더 깊이 있게 배워보고 싶다는 생각을 하게 되었다. 

**`하수경`** 개발자님께서 첫날 강연에서 git/git hub에 대해서 간략히 설명해주셨을 때, 코드와 함께 게시글을
올리는 것으로 밖에 보이지 않았다. 사실 잘 받아들이지 못했던 개념이 직접 가입하여 이것저것 해보고 나니 자연스럽게 받아들일 수 있었다. 첫 실습 날에 간단한 이론 소개 후에 바로 실습 위주로 진행되어 약간의 혼동이 있었지만, 반복하다 보니 맥락이 이해되는 동시에 그다음 스텝도 스스로 시도해볼 수 있어 좋았다. 두 번째 실습 날에 팀을 구성하여 각각의 이름 채우기 실습을 하면서 무작정 따라 하던 실습에서 벗어나 이것저것 찾아보며 팀원들과 해결해나갈 수 있었다. 개인의 역량도 중요하지만, 협업과 다양성이 중요해진 시대의 흐름 변화에 따라 협업을 위한 커뮤니케이션이 중요한 것을 느꼈고, 기회가 된다면 git/git hub를 더 공부해보면 좋겠다는 생각이 들었다.

**`송인서`** 처음에는 막연하게 리눅스를 접해보고 싶어 신청했다. 개회 및 프로그램 안내에서 갑자기 다른 내용을 준비하셨다는 말씀에 처음엔 당황했지만 결과적으로 더 실용적인 강의가 되었던 것 같다. 인터넷 상에서 불특정 다수가 함께하는 오픈 소스 개발이 어떻게 질서정연하게 관리되는지 궁금하기도 했고, 여름방학에 git 사용법을 익히고 싶어 이것저것 찾아보다가 너무 방대한 자료에 질려 결국 미루고 말았던 기억이 있기 때문이다. 물론 이틀만에 특강 하나로 git을 능숙하게 사용할 수는 없겠지만 어떻게 시작해야 할지 막막하던 차에 좋은 기초를 쌓을 수 있는 기회가 된 것 같아 유익했다. 익숙하지 않은 내용을 급하게 따라가려니 조금 힘든 느낌은 있었지만 고생한 만큼 나중에 꼭 도움이 되리라고 생각한다.