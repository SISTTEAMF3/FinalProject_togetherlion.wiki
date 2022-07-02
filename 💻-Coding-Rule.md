# 🔥 코딩규칙 
:black_medium_small_square: 필요 없는 주석 쓰지 말기  
:black_medium_small_square: 깔끔하게 작성하기 (다른 팀원이 봤을 때에도 눈에 잘 들어오게! 안 그러면 오류 찾는 것도, 코드 정리하는 것도 힘들어집니다)  
:black_medium_small_square: 정한 팀 규칙대로 코드 작성하기!
#

## ① 변수명: camelCase 🐫 
- 변수 이름 조금 길어지더라도, 이름 보고 무슨 역할을 하는 변수인지 알 수 있도록
- 의미 없는 변수명 사용 ❌   
  `ex) var a, int n, String tmp (루프 변수는 상관 없음)`
- 변수명 짓기 귀찮더라도, 대충 짓기 ❌  
  `ex) 공구 변수 → String gonggu; (✖️)`   
       view페이지, DB 할 때 사용했던 단어 사용하기
- DTO 등 예외적인 상황일 때는 해당 없음

## ② 메서드명 
- 동사형태 + 소문자로 시작  
  `ex) public void addMember()`

## ③ Coding
1. 공백 있게
2. { } 개행
3. 세미콜론 사용
```
for (int i = 0; i < 10; i++)
{
}
```
```
if (a == b)
{
}
```
```
addMember(param1, param2, param3)
c = a + b;
```

