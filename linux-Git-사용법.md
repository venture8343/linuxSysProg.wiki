1. Git install 
   $ sudo apt-get install git-core

2. Git / Github 설정
   $ git config --global user.name "Your Name Here"
       [“Your Name Here”의 인용부호 안에 자신의 이름을 넣어야 한다.]
   $ git config --global user.email "your_email@youremail.com"

4. 온라인 저장소 생성
   www.github.com에 연결하여 아이디를 만들고 

4. 로컬 저장소 생성
   $ mkdir ~/linuxSysProg
   $ cd ~/linuxSysProg

5. git초기화
   $ git init
   $ touch a.txt
   $ git status

  현재 브랜치 master

  최초 커밋

  커밋할 변경 사항:
    (스테이지 해제하려면 "git rm --cached <파일>..."을 사용하십시오)

    새 파일:       a.txt

  git add a.txt
  git commit -m “Add a.txt”
  git remote add origin https://github.com/venture8343/linuxSysProg.git
  git push (git push origin master)