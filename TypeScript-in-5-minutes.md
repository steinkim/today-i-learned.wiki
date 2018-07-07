js하고 다르게 새로 추가된 것 위주로 정리.

## 설치

```sh
# tsc 라는 커맨드 프로그램이 설치된다.
yarn add global typescript
```

## Type annotations

```typescript
function greeter(person: string) { // person: string
    return "Hello, " + person;
}

let user = "Jane User";

document.body.innerHTML = greeter(user);
```
파라미터 person의 타입을 string으로 강제한다.

## Interfaces

```typescript
interface Person {
    firstName: string;
    lastName: string;
}

function greeter(person: Person) {
    return "Hello, " + person.firstName + " " + person.lastName;
}

let user = { firstName: "Jane", lastName: "User" };

document.body.innerHTML = greeter(user);
```

## Classes

```typescript
class Student {
    fullName: string;
    constructor(public firstName: string, public middleInitial: string, public lastName: string) {
        this.fullName = firstName + " " + middleInitial + " " + lastName;
    }
}

interface Person {
    firstName: string;
    lastName: string;
}

function greeter(person : Person) {
    return "Hello, " + person.firstName + " " + person.lastName;
}

let user = new Student("Jane", "M.", "User");

document.body.innerHTML = greeter(user);
```
constructor의 파라미터 앞에 public 키워드를 붙이면 자동으로 그 property를 생성해준다.
즉 class Student는 fullName, **firstName**, middleInitial, **lastName** (all string) 이라는 property를 가진다.
따라서 new Student(...args)는 interface Person을 충족하므로 greeter의 argument가 될 수 있는 것이다.

## 실행 방법
```sh
tsc greeter.ts # produce greeter.js
# run js. on browser by html or use node.
```

## Reference

[TypeScript in 5 minutes - TypeScript official documentation](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)