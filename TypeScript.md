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



## ||  제네릭

*「 string 타입을 return 」*

```tsx
const repeatStr = (value: string, times: number): string[] => {
    return new Array(times).fill(value);
}
```

![Untitled 34](https://github.com/cheiru94/Study/assets/146077826/bfefed8e-fd62-4c8f-9e7b-275b103a925d)



*「 number 타입을 return 」*

```tsx
const repeatNum = (value: number, times: number): number[] => {
    return new Array(times).fill(value);
}
```

2개의 함수는 처리 방법은 같은데, 인수의 type과 return 값의 type이 다르다. 

typescript는 type이 다른 경우 위처럼 다른 2개의 함수를 작성해야 한다.

이렇게 들어오는 인수의 자료형에 따라 함수를 작성하는 건 넘 귀찮다…;;;

       ⇒ 이럴 때 사용하는 것이 자료형 파라미터를 가진 ***제네릭***을 사용하면 된다.

                                                                               🔻

***제네릭***

![Untitled 35](https://github.com/cheiru94/Study/assets/146077826/d5b2f560-1cc1-4630-860b-ccefe2aa7052)



```tsx
/*                     인수를 T로         반환 값도 T로*/              
const repeat = <**T**>(value: **T**, times: number): **T**[] => {
	return new Array(times).fill(value);
}

/*           T부분이 **number**라고 알려준다.*/ 
const numArry = repeat<**number**>(**10**, 3); 
```

- repeat 를 실행시킬 때 T로 불리는 인수에 대해서 사용하고 싶은 type을 정의할 수 있다.
- *<T> 를 타입 매개변수 (type parameters ) 라고 한다.*
- 제네릭으로 정의한 함수의 type부분은 함수 실행될 때 정해진다. 
그전까지는 어떤 type이 들어올지 모른다.
- 제네릭으로 type을 지정할 때는 대문자 1개로 지정하는 것이 일반적이다.

*복수의 type을 전하고 싶은 경우* 

![Untitled 36](https://github.com/cheiru94/Study/assets/146077826/18e81ffb-eaf8-428d-bebb-647adbcc4751)


*type 추론이 가능*

![Untitled 37](https://github.com/cheiru94/Study/assets/146077826/1a5661cb-a32e-4666-9754-92d22f39ca56)


## ||  함수형 컴포넌트의 type 정의

<aside>
🌙 컴포넌트 우측에 `**: React.FC`** 를 붙임

</aside>

함수형 컴포넌트에 대한 type 정의는 react 라이브러리 안에서 이미 실행되고 있다.

그래서 적용 시키기만 하면 된다. 

컴포넌트 옆에 `**: React.FC**` 를 붙인다     ⇒     **FC** : **F**untion **C**omponenet

![Untitled 38](https://github.com/cheiru94/Study/assets/146077826/f590f177-a717-4829-818b-c4b130aad582)


그런데 이런 에러가 발생한다

![Untitled 39](https://github.com/cheiru94/Study/assets/146077826/b3b5a707-3373-40ea-8cbd-2fca877d682b)


TypeScript가 `Example` 함수의 반환 타입을 `ReactNode`로 예상하는데, 현재의 구현에서는 아무것도 반환하지 않고 있기 때문에(`void`) 발생한다.

⇒  React 컴포넌트는 반드시 `ReactNode` 타입을 반환해야 한다

                                                     🔻

![Untitled 40](https://github.com/cheiru94/Study/assets/146077826/2300541e-489c-403a-9274-594b52a45913)


함수 컴포넌트로 타입 지정한 후 불러오기

![Untitled 41](https://github.com/cheiru94/Study/assets/146077826/327b9730-e75b-439b-832e-4a1bc0282f64)

## ||  props의 type 정의

### |||  일반적인 패턴

![Untitled 42](https://github.com/cheiru94/Study/assets/146077826/43bd57b5-b139-42be-bd52-a97b90e00862)

자바스크립트의 경우 문제 없이 작동이 되지만,  TypeScript의 경우 type을 지정해줘야 한다.

props를 받아오는 쪽에서 props의 type을 설정한다.

1. type으로 props 타입을 객체 리터럴로 정의한다.

![Untitled 43](https://github.com/cheiru94/Study/assets/146077826/9b6e9fcc-37d7-4ff2-befa-cb34cc22ec82)

2. 제네릭으로 React.FC 오른쪽에 타입 파라미터 형식으로 전달한다.

![Untitled 44](https://github.com/cheiru94/Study/assets/146077826/827b2a21-7123-4340-ace1-cc8425200cc5)

에러가 사라지고 정상 작동된다.

![Untitled 45](https://github.com/cheiru94/Study/assets/146077826/b5d5b7c7-dd98-4585-a738-1561db64e5a7)


FC안을 확인해 보자  : FC 부분을 커맨드키(컨트롤) 누르면서 클릭

![Untitled 46](https://github.com/cheiru94/Study/assets/146077826/d9b05ff7-3ebd-41f3-b77d-97e9a1db5953)


{ } 텅빈 객체는 초기값이 되는 파라미터의 틀이다. 이 제네릭이 전달되지 않는 경우의 초기 값의 틀로써 텅빈 객체가 전달되게 된다. 

제네릭이 전달되는 경우에 p로 전달되어 FC자체인 FunctionComponent의 p가 전달된 제네릭 props가 된다.

interface는 입출력 부분만을 정의하는 키워드이다.

![Untitled 47](https://github.com/cheiru94/Study/assets/146077826/9057469a-942f-40ef-9d8f-8077d4e66c21)


Hello 컴포넌트의 props를 삭제하고 t 한 글자만 입력해보면, 자동으로 text라고 뜬다.

type의 정보를 Hello 컴포넌트의 type에서 정의하고 있기 때문에 t로 시작하는  props는 text구나 하고 vscode가 인식하게 된다. 

text라는 props가 없는 경우에는 에러가 발생한다.  


![Untitled 48](https://github.com/cheiru94/Study/assets/146077826/ac0ac6c6-4028-4c0e-bf4a-f440158dfc70)



최종적으로 전달된 p로 props의 type이 정의되어 있어서, 객체안에 text라는 props를 포함할 필요가 있다. 그래서  text라는 props를 생략할 경우에는 에러가 발생한다.


![Untitled 49](https://github.com/cheiru94/Study/assets/146077826/e4a096fe-1abf-441b-af3d-f6f399ada68d)


? 를 붙이면 전달되든 안되든 에러가 발생하지 않는다.

### |||  children을 포함하는 패턴

![Untitled 50](https://github.com/cheiru94/Study/assets/146077826/ac01a0db-7da3-455d-88fb-5700761d2d17)
![Untitled 51](https://github.com/cheiru94/Study/assets/146077826/a4c30719-af2b-493e-901b-010c8a097e9a)


### |||  함수가 전달되는 패턴

![Untitled 52](https://github.com/cheiru94/Study/assets/146077826/c8cfa161-8b27-4a8b-acd5-b4f7fe9597b5)




## ||  Event 타입

타입스크립트를 사용하다보면 각종 event를 받아서 사용해야할 경우가 많다.

tag에 직접 붙는 `onClick`, `onChange`, `onKeyPress`같은 기능은 쉽게

```jsx
const DivButton = () => {
    const clickHandler = (event /*error*/) => {
        // code ....
    }

    return (
        <div onClick={clickHandler}>Mouse Click</div>
    )
}
```

clickHandler 함수 부분에서 event 라는 파라미터를 받게되는데 ( 다들 아시다시피 그겁니다. )

type 지정을 하지 않으면 오류가 난다. 뭐로 지정하면 되노 ??

onclick의 경우 React.MouseEvent가 전달되어 온다.

![Untitled 53](https://github.com/cheiru94/Study/assets/146077826/0ff9c4f5-a359-4721-8993-904993b8dee0)


마우스로 onClick 같은 마우스 조작을 했을 때 전달되는 이벤트 type이다. 

onChange 같은 경우는 React.ChangeEvent가 전달되어 온다.


![Untitled 54](https://github.com/cheiru94/Study/assets/146077826/3510fc61-cedb-45c8-8ead-d907a0c14201)


이벤트의 종류에 따라서 자동으로 적용되는 type이 달라진다. 왜 이렇게 이벤트 type을 나눠서 사용할까? 

⇒ 리액트에서 코드를 정리하는데 있어 각각의 이벤트에 따라서 명시적으로 type을 지정할 경우 코드를 정리하기 쉬워진다.

근데 종류에 따라 있는 저 많은 tpye들을 어째 다 외우노??….;;;;;;

외울 필요 없다!!! 

예를 들어 onClick에 직접적으로 함수를 등록한 경우에 event에 마우스를 올리면 type정보가 나온다, 이 내용을 type으로 복붙 해주면 된다

![Untitled 55](https://github.com/cheiru94/Study/assets/146077826/875e3149-334e-48b4-b784-e3d7c77c0a9b)
![Untitled 56](https://github.com/cheiru94/Study/assets/146077826/5b2ae566-640d-4515-aa11-e08d27cd0393)
![Untitled 57](https://github.com/cheiru94/Study/assets/146077826/d850fff9-7f29-42b9-b2cc-4fe83db9c352)



이렇게 복붙 조차도 귀찮으면 type을 그냥 **any**로 설정하면 된다 

![Untitled 58](https://github.com/cheiru94/Study/assets/146077826/5f2de7cd-358c-471e-9908-0feda88ca3b4)


명시적으로 any라고 지정해 주면 된다.

전체적으로 이런 느낌

![Untitled 59](https://github.com/cheiru94/Study/assets/146077826/db738aa2-e224-4e4b-b6d0-ea343d765c9a)


## ||  useState타입
![Untitled 60](https://github.com/cheiru94/Study/assets/146077826/65f1c1ea-9ba5-443a-b094-5dec826d46d0)


암묵적으로 인수로 전달된 type을 인지하고, string이구나 하고 형에 맞게 제네릭을 저장해 놓는다.

![Untitled 61](https://github.com/cheiru94/Study/assets/146077826/0b8ecbd7-d49c-4a47-a212-c80559117ba9)


숫자인 경우도 마찬가지

명시적으로 직접 표기해 줘도 된다.

![Untitled 62](https://github.com/cheiru94/Study/assets/146077826/a2f23c69-7e55-486c-984c-8c091a26fafa)


type 키워드를 사용해 ( type alias ) 지정할 수도 있다.

![Untitled 63](https://github.com/cheiru94/Study/assets/146077826/f42ef8ab-0f67-4306-9818-464156b1de44)
![Untitled 64](https://github.com/cheiru94/Study/assets/146077826/94956dab-d6c9-470a-bb4b-30252a0d020a)

