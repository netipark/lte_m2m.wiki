##### [<< back] (http://10.168.30.110:8081/MCLTE/General/wikis/epc-sw) <br/>

#### 1. Serial 접속 방법

1) 장치 관리자에서 Qualcomm 모뎀 확인 후 "속성" 메뉴 진입

![1](https://user-images.githubusercontent.com/59822619/74646917-15d2e400-51be-11ea-9460-fd14cd5bf676.png)


<br/>

2) "모뎀" 탭에서 COM 포트 값 확인

![2](https://user-images.githubusercontent.com/59822619/74646970-2be0a480-51be-11ea-869c-dd99518e5e35.png)

<br/>

3) "진단" 탭에서 모뎀 쿼리 수행 후, 성공 여부 확인

![3](https://user-images.githubusercontent.com/59822619/74647009-3c911a80-51be-11ea-8c0d-1a3cea64ec1b.png)

<br/>

#### 2. AT Command 타이핑 시 입력 문자 화면에 표시

```
ate
OK
```

<br/>

#### 3. APN 값 조회 및 설정

1) 조회

```
at+cgdcont?
+CGDCONT: 1,"IP","intranet","0.0.0.0",0,0
```

2) 설정 후 재조회

```
at+CGDCONT=1,"IP",,"0.0.0.0",0,0
OK
at+cgdcont?
+CGDCONT: 1,"IP","","0.0.0.0",0,0

OK
```
<br/>