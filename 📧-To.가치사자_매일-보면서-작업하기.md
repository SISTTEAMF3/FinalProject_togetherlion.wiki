# 🔥 🔥 🔥 
### 아래 내용 중에 Git 코드만 정리  
### 💥 브랜치 생성+이동 후, 작업 시작하기 💥
```
git switch -c 브랜치명
git pull origin main
```
### 💥 COMMIT>PUSH 전 & PUSH 후, 💥
```
git add .
git commit -m '커밋메시지'
git push origin 브랜치명
git switch main
git pull origin main  (→ 원격에 변경사항 있을 경우)
git merge 브랜치명
git push
git branch -d 브랜치명 (→ 성공적으로 push 됐을 때)
```

### 💥 PULL 해야 될 때!! ( **내가 작업하고 있던 브랜치**!!! 기준) 💥
```
git pull origin main
git switch main
git pull
```
#
#### 🚨 commit>push 하기 전에 꼭 말해주기 (팀원들 pull 하고 작업 이어서 할 수 있도록) 
#### 🚨 로컬 내역 push 안 된다고, 절대 강제로 push 하지 말기 
#### 🚨 실수했다고 당황해서 git bash, Sourcetree에 아무거나 입력, 아무거나 클릭 XXXXXX 
#### 🚨 실수했다고 원격에 있는 파일 상의 없이 그냥 삭제 XXX 
#### 🚨 Git 부분에서 이상있으면 혼자 해결하려고 하지 말고, 바로 얘기해주기⋯ (다 꼬일 수 있음⋯💦) 
#### 🚨 아래의 _②번, ③번 작업 시작 전/COMMIT>PUSH 전 확인 사항_ 은 꼭!!! 확인하고 진행하기 

## ① 🙋 회의
> pm 2:00  → (시작) 각자 오늘 진행 계획  
> pm 6~7   → 저녁시간 🍙  
> pm 7:00  → 어느 정도 진행 중인지, 막혀있는 부분이 있는지  
> pm 11:30 → 어디까지 진행했는지. 마무리 전 push 및 pull 할 거 있으면 하기  
>
> 정한 시간에 디스코드 들어와주세요.  
> 그 외, commit>push 할 때는 채팅으로 바로바로 얘기할거니까, 채팅 잘 확인해주기~!  

## ② ⚡⚡⚡ 작업 시작 전, 확인 사항 ⚡⚡⚡
- 새로운 작업 시작하기 전, 브랜치 생성  
`ex) git branch feature/login`
- **★ 브랜치 이동 ★ 후 작업**  
`ex) git switch feature/login`  
 
+) 브랜치 생성과 동시에 위치 이동까지 하려면?
```
git switch -c 브랜치명
```
🚨 제대로 위치 이동됐는지 꼭!! 확인하고 작업 시작 🚨  
`ex) yongk@PC MINGW64 /d/FinalProject_togetherlion/FinalProject_togetherlion (feature/ad_css)`

- 원격저장소(git)의 최신 정보 PULL 해오기    
`ex) git pull origin main`  

 #### 👉 Sourcetree 로 해도 됩니다~  

## ③ ⚡⚡⚡ COMMIT>PUSH 전, 확인 사항 ⚡⚡⚡
- 내 브랜치에서 변경 사항 ADD 해주기   
```
git add .
git commit -m '커밋메시지'
git push origin 브랜치명
```
- 내 브랜치 변경 사항을 main 에 PUSH 하기   
  **★ 원격에 변경사항 있다면 push 하기 전, pull 을 먼저 진행해야 함!!!!!**
```
git switch main
(git pull origin main) → 원격에 변경사항 있을 경우에
git merge 브랜치명
git push
```
- 성공적으로 모두 진행되었다면, 해당 브랜치 삭제!
```
git branch -d 브랜치명
```
 #### 👉 Sourcetree 로 해도 됩니다~   



## ETC ⋯
- 페이지마다 로그인/비로그인 상태 잘 구분
- (전에 넘겨받은 게 있다면) 페이지 이동할 때마다 멤버코드 갖고다니게  
- view 작업이 아직 안 끝나서⋯⋯ , .jsp 파일이 WEB-INF 안에 없습니다.  
  view 작업 완료된 페이지 작업 시, webcontent에서 삭제하지 말고,   
  복붙해서 WEB-INF > view > user 또는 WEB-INF > view > admin 에 넣어서 작업해주세요~   
  view 작업 완료 후, 제가 지울 예정입니다.  
  → 🚦 작업 중/완료한 거 상황은 드라이브에 잘 올려주기 (서로 꼬이는 거 방지하기 위해서)  
- 팀 규칙 지키는 것도 공부하는 과정이니까 Git·Coding 규칙 자주 보면서 지켜주세용 👍

> ㅎㅅㅎ~~~    
> (『뷰페이지호출링크명』_파일 만들어서 드라이브 링크 공유 예정)  
> (『작업중/완료체크』_파일 만들어서 드라이브 링크 공유 예정)  
> ㄱㄷㄱㄷ⋯⋯...⋯⋯...⋯...⋯.⋯...⋯.

