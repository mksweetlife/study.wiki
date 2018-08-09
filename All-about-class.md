쿠키틀 = 클래스<br />
쿠키 = 인스턴스<br />
쿠키틀의 모양에 따라 서로 다른 쿠키 모양이 만들어진다.<br />
쿠키틀만 있으면 쿠키를 계속 찍어낼 수 있듯이, 클래스가 있으면 계속해서 인스턴스를 생성할 수 있다.<br />

# 1. Class
- 함수와 변수의 집합

예시. 
> class Example: <br>
> def function(self, name = "민굥", age = 26):  # 함수 호출 시 기본적으로 불러올 값을 미리 설정해둠 <br>
>  self.name = name <br>
>  self.age = age 

# 2. 필요한 이유 

# 3. instance
- 클래스에 의해 만들어진 객체 

# 4. self 
- 클래스 함수의 첫번째 인자 값
- 써주는 이유? self는 일종의 열쇠로, 클래스를 통해 함수를 호출할 때 self가 해당 함수의 인자로 입력되어 있어야한다. 
(self 없을 경우 TypeError 발생) 
- 또한, self를 통해 객체 내 정보를 저장하거나 불러올 수 있다. 

예시. 
> class Introduction:
>     def setMe(self, name, age):
>         self.name = name
>         self.age = age
>         
>     def realMe(self): 
>         print("나는 사실 %s 이고, 나이는 %d 입니다" % (self.name, self.age))
>         
>         
> a= Introduction()    인스턴스 생성
> a.setMe("민경", 26)  값 넣어주기
> a.realMe() 넣어준 값 확인

# 5. 기타 
- class 네이밍컨벤션: CamelCase (명칭 너무 귀여운듯 ㅎㅎㅎ)

