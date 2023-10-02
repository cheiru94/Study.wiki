# **|**  TypeScript

<aside>
🌙 자바스크립트를 확장한 スーパーセット프로그래밍 언어

</aside>

- スーパーセット :   자바스크립트에서 쓸 수 없는 기법을 보완하는 형태 
ex) 클래스의 접근권 ( private , public , protected등등 )
- 리액트  ,  Vue   ,  앵귤러 js (표준언어가 TypeScript)  ,  스벨트 에서 사용할 수 있다
- JS로 변환되고 나서 브라우저에서 실행된다
( TypeScript는 브라우저 상에서 직접 실행되지 않는다 )
- **형의 정의**가 가능하다
- JS에 없는 기술을 사용할 수 있다.

![Untitled](https://github.com/cheiru94/Study/assets/146077826/93ecdb07-d7b8-494c-90ad-2e80a7ab3d2b)


TypeScript는 JS로 변환되고 나서 브라우저에서 실행된다

TypeScript 패키지를 설치하면 `**tsc커맨드**`를 사용할 수 있다. 

## TS의 메리트

- 형 정의에 의한 팀 개발의 원활함을 제공
- 공개용 라이브러리의 형 정의
- 버그의 사전 검열
- Vscode의 자동 보완

## ***||***  설치 방법

:  커맨트 창에 설치를 입력한다 

자바스크립트 用

```jsx
npm install -g typescript
```

react 用

```jsx
npx create-react-app {プロジェクト名} --template typescript
```

- TypeScript의 확장자로는 .ts 이 파일 끝에 붙는다.
- TypeScript로 컴포넌트를 만들 때는 .tsx 확장자를 사용한다.  
  ⇒  이렇게 하면 해당 파일 안에 JSX가 사용되고 있는 코드가 있다는 뜻이다.
- .tsx 가 붙어도 컴포넌트가 없는 경우도 있는데, 이는 JSX가 사용되고 있다는 뜻이다.
- TypeScript를 사용할 때는 tsconfig.json이라는 파일을 정의한다.
    
    
![Untitled 1](https://github.com/cheiru94/Study/assets/146077826/4ad2d6ad-be70-4cba-ab27-3873a0774d38)

    
- npx create-react-app {プロジェクト名} --template typescript 를 사용하면 
안에 자동으로 내용을 작성해 준다.
    
    
![Untitled 2](https://github.com/cheiru94/Study/assets/146077826/b6a030a0-c0b8-42ec-8360-ffddea890c63)

    TypeScript에서 JS를 생성할 때 어떻게 변환할 것인지 설정하는 내용들이다. 
    
    추천되는 설정 값들로 설정되어 있기 때문에 에러가 나지 않는 이상 기본적으로 변경 없이 사용하면 된다.
    

## ||  TypeScript를 변환하기 위해서 tsc라는 커맨드를 사용한다.

### 1. npm install -g typescript 명령어로 설치한다.


![Untitled 3](https://github.com/cheiru94/Study/assets/146077826/948dfd6f-5ca7-446a-83ba-02b0a4e4975c)


### 2. tsc 변환할 파일(경로)

![Untitled 4](https://github.com/cheiru94/Study/assets/146077826/81b7eb73-6641-4682-92e6-a5605592b5b8)

![Uploading Untitled 5.png…]()


                                                                               🔻

![Untitled 6](https://github.com/cheiru94/Study/assets/146077826/dfd10635-14fa-4b83-921f-d4e592ac6d41)




typescript에서 js 파일이 생성된다.

![Untitled 7](https://github.com/cheiru94/Study/assets/146077826/05a6971f-23e0-4d0f-9e82-e7d5a5ee64d7)




create react app으로 만든  src폴더 아래의 코드는 webpack에 의해서 자동으로 typescript가 js로 변환 시켜준다.  때문에 위에 처럼 하나 하나 변환 시켜 주지 않아도 된다.

## || 프리미티브

TypeScript가 다룰 수 있는 기본적인 값들

![Untitled 8](https://github.com/cheiru94/Study/assets/146077826/57835398-a07c-478a-9759-0e3b012bd52d)




bigint

![Untitled 9](https://github.com/cheiru94/Study/assets/146077826/9ae4e6a6-455c-4a06-864f-7da843e0c229)

![Untitled 10](https://github.com/cheiru94/Study/assets/146077826/8ada5a6c-bb9d-40c7-9ee9-3a086a92b1d2)

![Untitled 11](https://github.com/cheiru94/Study/assets/146077826/14c3b94b-75ef-449c-96a1-7c671a49e427)


es5는 엄청 옛날 버전이다.   es2017 버전 이후는 에러 안 뜬다.  

오래된 버전을 지정하면 할수록 그만큼 보관하는데에 필요한 코드들이 많이 포함됨으로 js파일이 매우 커진다.

![Untitled 12](https://github.com/cheiru94/Study/assets/146077826/ee331fb9-ddd7-4c62-b0f9-aa035d81d080)


taeget에 다른 버전을 지정했으면”lib”에도 똑같이 설정해 준다. 

## || 리터럴 *type*

지정 해 놓은 형을 특정한 리터럴 값으로 설정할 수 있다.

![Untitled 13](https://github.com/cheiru94/Study/assets/146077826/7d4ba527-f31a-4e0b-8b18-2db1fe88f2eb)



## || *union type*

| (파이프) 를 사용해 복수의 *type* 을 조합해서 type을 지정할 수 있다.   

![Untitled 14](https://github.com/cheiru94/Study/assets/146077826/34477c04-a670-40cb-93c1-8c1a3da1a798)



*🚩 type 키워드*


![Untitled 15](https://github.com/cheiru94/Study/assets/146077826/cc0b1241-206e-487f-962e-f7b3ca7b35c6)


## || 객체 ( 배열, 객체 )

배열

![Untitled 16](https://github.com/cheiru94/Study/assets/146077826/f8c05729-c0b9-4fbc-9b16-ad1304df2ed3)



객체


![Untitled 17](https://github.com/cheiru94/Study/assets/146077826/0aedb987-c15d-419e-94cf-d795b35c97cd)


*객체를 품은 배열*

![Untitled 18](https://github.com/cheiru94/Study/assets/146077826/64f45e12-0caa-4a56-987b-215a6a80dc74)


## || *타입 추론 (type inference)*

type정보가 명확한 경우에 type을 지정해 주지 않아도 알아서  type을 지정해 준다.

![Untitled 19](https://github.com/cheiru94/Study/assets/146077826/8306a7d7-a328-40f7-ad0d-6e44f3183512)


🚩 *const로 정의한 변수에 대해서는 리터럴 타입이 된다.*

![Untitled 20](https://github.com/cheiru94/Study/assets/146077826/b66d41fe-b7e4-4213-a9bc-6c827a7e6741)

![Untitled 21](https://github.com/cheiru94/Study/assets/146077826/dabb65bd-8703-454f-a31d-48218618a543)


typescript를 이용하면 타입 정보를 추가할 수 있기 때문에 다른 개발자들이 어떤 코드인지 쉽게 알 수 있다는 장점이 있습니다.

## || *타입  스스로 형을 정의*

![Untitled 22](https://github.com/cheiru94/Study/assets/146077826/7065fbbc-fe83-4d86-a205-5c473ff18f5b)
![Untitled 23](https://github.com/cheiru94/Study/assets/146077826/342f17ed-923d-43c5-8bd5-f95c0eb36ac9)

- type문을 사용한다는 것은 type 정의를 조합한 것에 대해 이름을 붙이는 것
- type에 의해 작성된 타입은 *type alias라고 한다.*
- type문을 사용해 타입을 정의할 때는 `**pascal 케이스`(선두가 대문자)**를 사용한다

## || *함수형 정의*

### 인수

typescript 에서는 인수에도 type을 지정해 주어야 한다.  

![Untitled 24](https://github.com/cheiru94/Study/assets/146077826/4668af7b-a632-4b73-98b1-677f4d929ec5)


                                                                               🔻

![Untitled 25](https://github.com/cheiru94/Study/assets/146077826/9ad657e2-7e4a-4877-aa6f-8c69f85aed70)



typescript 에서는 인수 개수도 맞춰야 한다. 아니면 에러 발생


![Untitled 26](https://github.com/cheiru94/Study/assets/146077826/87ca5895-d4c5-43f4-918d-3ee7a8aaa62b)


### 인수 개수를 맞추지 않고, 에러 안 나게 하려면

default 값을 지정한다.

![Untitled 27](https://github.com/cheiru94/Study/assets/146077826/c268438f-9dad-4e6a-b062-e0d6ed838f93)


?를 붙인다 

![Untitled 30](https://github.com/cheiru94/Study/assets/146077826/d53acf31-91d8-4105-a6e7-397cc7f6d0ac)
![Untitled 28](https://github.com/cheiru94/Study/assets/146077826/96ed2240-6192-44cd-bc25-ef020a436c38)
![Untitled 29](https://github.com/cheiru94/Study/assets/146077826/d16fa1bc-f29b-4a6e-8d20-e207358bde9f)



? 를 붙이면 값이 전달되지 않았을 때 undefined를 설정해 놓는다 

### 반환 값

typescript 에서는 반환 값이 타입 추론 된다. 
![Untitled 31](https://github.com/cheiru94/Study/assets/146077826/8aaf2415-5daf-429e-a2d0-1c516bda8f79)

![Untitled 32](https://github.com/cheiru94/Study/assets/146077826/f24f147c-543b-4912-932e-c9221c6fa572)
![Untitled 33](https://github.com/cheiru94/Study/assets/146077826/475ec9b4-705a-4360-926b-d0223297aea9)



