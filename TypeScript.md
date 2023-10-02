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

![Untitled 1](https://github.com/cheiru94/Study/assets/146077826/bd50588c-760c-41c0-9b5a-98e7ebc08a6d)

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
    
    ![Untitled 2](https://github.com/cheiru94/Study/assets/146077826/718f19b8-7fb3-43db-99bc-8e3522c467e5)
    
- npx create-react-app {プロジェクト名} --template typescript 를 사용하면 
안에 자동으로 내용을 작성해 준다.
    
    ![Untitled 3](https://github.com/cheiru94/Study/assets/146077826/604eb8d0-a012-450c-92fb-3980d57b1fae)
    
    TypeScript에서 JS를 생성할 때 어떻게 변환할 것인지 설정하는 내용들이다. 
    
    추천되는 설정 값들로 설정되어 있기 때문에 에러가 나지 않는 이상 기본적으로 변경 없이 사용하면 된다.
    

## ||  TypeScript를 변환하기 위해서 tsc라는 커맨드를 사용한다.

### 1. npm install -g typescript 명령어로 설치한다.

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%203.png)

### 2. tsc 변환할 파일(경로)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%204.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%205.png)

                                                                               🔻

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%206.png)

typescript에서 js 파일이 생성된다.

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%207.png)

create react app으로 만든  src폴더 아래의 코드는 webpack에 의해서 자동으로 typescript가 js로 변환 시켜준다.  때문에 위에 처럼 하나 하나 변환 시켜 주지 않아도 된다.

## || 프리미티브

TypeScript가 다룰 수 있는 기본적인 값들

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%208.png)

bigint

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%209.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2010.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2011.png)

es5는 엄청 옛날 버전이다.   es2017 버전 이후는 에러 안 뜬다.  

오래된 버전을 지정하면 할수록 그만큼 보관하는데에 필요한 코드들이 많이 포함됨으로 js파일이 매우 커진다.

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2012.png)

taeget에 다른 버전을 지정했으면”lib”에도 똑같이 설정해 준다. 

## || 리터럴 *type*

지정 해 놓은 형을 특정한 리터럴 값으로 설정할 수 있다.

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2013.png)

## || *union type*

| (파이프) 를 사용해 복수의 *type* 을 조합해서 type을 지정할 수 있다.   

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2014.png)

*🚩 type 키워드*

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2015.png)

## || 객체 ( 배열, 객체 )

배열

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2016.png)

객체

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2017.png)

*객체를 품은 배열*

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2018.png)

## || *타입 추론 (type inference)*

type정보가 명확한 경우에 type을 지정해 주지 않아도 알아서  type을 지정해 준다.

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2019.png)

🚩 *const로 정의한 변수에 대해서는 리터럴 타입이 된다.*

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2020.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2021.png)

typescript를 이용하면 타입 정보를 추가할 수 있기 때문에 다른 개발자들이 어떤 코드인지 쉽게 알 수 있다는 장점이 있습니다.

## || *타입  스스로 형을 정의*

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2022.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2023.png)

- type문을 사용한다는 것은 type 정의를 조합한 것에 대해 이름을 붙이는 것
- type에 의해 작성된 타입은 *type alias라고 한다.*
- type문을 사용해 타입을 정의할 때는 `**pascal 케이스`(선두가 대문자)**를 사용한다

## || *함수형 정의*

### 인수

typescript 에서는 인수에도 type을 지정해 주어야 한다.  

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2024.png)

                                                                               🔻

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2025.png)

typescript 에서는 인수 개수도 맞춰야 한다. 아니면 에러 발생

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2026.png)

### 인수 개수를 맞추지 않고, 에러 안 나게 하려면

default 값을 지정한다.

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2027.png)

?를 붙인다 

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2028.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2029.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2030.png)

? 를 붙이면 값이 전달되지 않았을 때 undefined를 설정해 놓는다 

### 반환 값

typescript 에서는 반환 값이 타입 추론 된다. 

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2031.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2032.png)

![Untitled](TypeScript%200c3ca825d71b403694fd0bf1caa0ad7b/Untitled%2033.png)