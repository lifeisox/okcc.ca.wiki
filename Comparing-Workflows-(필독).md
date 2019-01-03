I tried to write a document of essential Git commands and workflows, but I decided to share the web pages that I searched for because the web pages include almost the same document I was trying to write.

* English Version: [Git Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
* 한글 버전: [Git을 이용한 협업 워크플로우](https://lhy.kr/git-workflow)

***

### OKCC team is going to select <**2. Feature Branch Workflow**> for our collaboration.

프로그램이 설치된 폴더에서 Git Bash를 실행 (마우스 오른쪽 버튼 -> Git Bash 선택)

1. 새로운 기능을 개발하려고 할 때 (Create new local branch)
```
lifei@DESKTOP-GA582NC MINGW64 /c/xampp/htdocs/okcc (master)
$ git branch bs-design
```
   이때 새 브랜치 이름에 처음 두글짜를 이름의 이니셜로 정하는 것도 좋은 방법인 것 같음.

2. 새로 만든 로컬 브랜치로 이동 (Move to new local branch)
```
lifei@DESKTOP-GA582NC MINGW64 /c/xampp/htdocs/okcc (master)
$ git checkout bs-design
Switched to branch 'bs-design'

lifei@DESKTOP-GA582NC MINGW64 /c/xampp/htdocs/okcc (bs-design)
$
```
   프롬프트를 보면 새로운 브랜치로 이동되었음을 알 수 있다.
3. 변경된 작업 내용을 Git에 반영(추가)하려면 git add {filename}을 사용하고 의미있는 추가, 수정, 삭제가 있을 때마다 git commit 명령과 함께 보통 사용합니다. {filename}에 . 은 현재 폴더의 모든 것 
```
$ git add .
$ git commit -m "Create Contect menu"
```
   의미 있는 변화가 있을 때마다 commit을 자주 하는 것이 정석이라고 합니다.

4. 현재 commit된 작업을 원격 저장소에 저장(백업, 업무확인)합니다. 
```
$ git push -u origin bs-design
```

5. 브랜치에 해당되는 작업이 완료되면 master 브랜치로 병합(merge)하기 위해 pull request를 요청합니다.
6. 팀장와 다른 팀원들이 개발 내용이 정상적으로 동작하는지 확인한 후 팀장이 master 브랜치로 merge 합니다.

