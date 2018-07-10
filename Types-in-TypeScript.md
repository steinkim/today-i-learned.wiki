# Types in TypeScript

## 타입 선언

```typescript
let isDone: boolean = false
```

와 같이 선언.

Boolean, Number, String은 trivial하니까 넘어간다. 특이한 점은 lowercase라는 것.

## Array

```typescript
let list: number[] = [1,2,3]
let list: Array<number> = [1,2,3]
```

## Tuple

```typescript
let tuple: [number, string];
tuple = [1, 'hello'] // OK
tuple = ['hello', 1] // Error
```
인덱스 2부터도 set, get이 모두 가능하다. 가능한 type은 number | string ([union type]())이다.

## Enum

```typescript
// enum Color {Red, Green, Blue}
// enum Color {Red = 1, Green, Blue}
enum Color {Red = 1, Green = 2, Blue = 4}

Color.Green // returns number
Color[2] // returns string 'Green'
```

## Any

```typescript
let notSure: any = 4;
notSure = "maybe a string instead";
notSure = false; // okay, definitely a boolean
```

### Object 와의 차이점

```typescript
let notSure: any = 4;
notSure.ifItExists(); // okay, ifItExists might exist at runtime
notSure.toFixed(); // okay, toFixed exists (but the compiler doesn't check)

let prettySure: Object = 4;
prettySure.toFixed(); // Error: Property 'toFixed' doesn't exist on type 'Object'.
```

### 여러 타입이 섞인 원소를 갖는 배열

```typescript
let list: any[] = [1, true, "free"];
```

## Void

```typescript
// function that returns nothing
function warnUser(): void {
    alert("This is my warning message");
}
```

undefined, null만 할당이 가능하다.

### Null, Undefined

각각은 자체로도 타입이며, 모든 타입의 subtype이다. (어떤 타입의 변수든지 간에 null, undefined는 항상 할당이 가능하다)

하지만 `--strictNullChecks` 옵션을 붙이면(**붙이는 것을 추천한다**), void와 각각의 exact한 타입을 제외한 변수들에 할당이 불가능해진다 (오직 void의 subtype이 된다)


## Never

항상 예외를 던지거나, 절대 리턴하지 않는 함수의 리턴 타입으로 사용됨. 모든 타입의 subtype이나, never는 자기 자신 이외에 어떤 subtype(**심지어 any**)도 가지지 않는다.


## Object

number, string, boolean, symbol, null, or undefined는 할당 불가능하다.

## Type assertion

컴파일러에게 값의 타입을 구체적으로 알려주는 개념. 캐스트와 유사하나, runtime effect가 없고, 컴파일러에만 영향을 끼친다.

*정확히 무슨 쓸모가 있는지는 [좀 더 알아보자]().*

```typescript
// these two styles are equivalent (matter of preference)
// but first one is NOT allowed in JSX
let someValue: any = "this is a string";
let strLength: number = (<string>someValue).length;

let someValue: any = "this is a string";
let strLength: number = (someValue as string).length;
```

## Reference

* [Basic Types - TypeScript](https://www.typescriptlang.org/docs/handbook/basic-types.html)\

---

[Advanced types in TypeScript]()에서 계속.
