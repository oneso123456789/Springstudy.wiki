###  9강 AOP
Aspect : 공통기능<br>
Advice : Aspect의 기능 자체<br>
Joinpoint : Advice를 적용해야 되는 부분(ex, 필드, 메소드) (스프링에서는 메소드만 해당)<br>
Weaving : Advice를 핵심 기능에 적용 하는 행위<br>

***

XML 기반의 AOP구현
작업순서 (spring_9_2_ex1_springex)
1) 의존설정(pom.xml)
2) 공통 기능의 클래스 제작 -Advice
3) XML설정 파일에 Aspect설정
의존 설정<br>
``
<!-- AOP -->

``


XML파일 설정
``<bean id="logAOP" class="com.javalec.ex.LogAop/>``
>  관점지향 : 핵심코드를 바라보면서 내가 시점에  공통 기능이 들어갈지 결정한다 가장 중요한건 핵심코드와 공통기능이 철저하게 분리되어있음 

***

aop Advice 종류<br>
`<aop:before>` : **메소드 실행 전에 advice실행**<br>
`<aop:after-returning>` : 정상적으로 메소드 실행 후에 advice실행<br>
`<aop:after:throwing>` : 메소드 실행중 exception 이 발생시 advice실행<br>
`<aop:after> ` 메소드 실행중 exception 이 발생하여도 advice실행:<br>
`<aop:around>` : **메소드 실행 전/후 및 exception 발생시 advice실행**<br>


