## Intro

```typescript
// example generic function
function identity<T>(arg: T): T {
    return arg;
}

let output = identity<string>("myString");  // type of output will be 'string'

let output = identity("myString");  // type of output will be 'string' INFERRED
```

## Working with Generic Type Variables

```typescript
function loggingIdentity<T>(arg: T): T {
    console.log(arg.length);  // Error: T doesn't have .length
    return arg;
}

function loggingIdentity<T>(arg: T[]): T[] {
    console.log(arg.length);  // Array has a .length, so no more error
    return arg;
}
```

## Generic Types

```typescript
function identity<T>(arg: T): T {
    return arg;
}

// declare variable myIdentity, which is function maps <T>(arg: T) --> T. And assign identity to the variable.
let myIdentity: <T>(arg: T) => T = identity;
// equivalent
let myIdentity: {<T>(arg: T): T} = identity;
```

```typescript
// interface that has function with generic signature
interface GenericIdentityFn {
    <T>(arg: T): T;
}

function identity<T>(arg: T): T {
    return arg;
}

let myIdentity: GenericIdentityFn = identity;
```

```typescript
// interface that has function WITHOUT generic signature. Intead, interface itself has it.
interface GenericIdentityFn<T> {
    (arg: T): T;
}

function identity<T>(arg: T): T {
    return arg;
}

let myIdentity: GenericIdentityFn<number> = identity;
```

이제 `Array<string>` 과 같은 제네릭 타입을 우리도 만들 수 있게 되었다.

## Generic Classes

```typescript
class GenericNumber<T> {
    zeroValue: T;
    add: (x: T, y: T) => T;
}

let myGenericNumber = new GenericNumber<number>();
myGenericNumber.zeroValue = 0;
myGenericNumber.add = function(x, y) { return x + y; };

let stringNumeric = new GenericNumber<string>();
stringNumeric.zeroValue = "";
stringNumeric.add = function(x, y) { return x + y; };

alert(stringNumeric.add(stringNumeric.zeroValue, "test"));
```

주의할 점은 스태틱한 멤버는 타입 파라미터를 사용할 수 없다는 것이다.

## Generic Constraints

```typescript
interface Lengthwise {
    length: number;
}

function loggingIdentity<T extends Lengthwise>(arg: T): T {
    console.log(arg.length);  // Now we know it has a .length property, so no more error
    return arg;
}
```

### Using Type Parameters in Generic Constraints

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K) {
    return obj[key];
}

let x = { a: 1, b: 2, c: 3, d: 4 };

getProperty(x, "a"); // okay
getProperty(x, "m"); // error: Argument of type 'm' isn't assignable to 'a' | 'b' | 'c' | 'd'.
```

### Using Class Types in Generics

타입스크립트에서의 팩토리 패턴이다. 제네릭으로 타입을 넘겨주면 해당 타입 오브젝트를 만드는 함수가 된다.
`{new(): T;}`는 인터페이스 리터럴인 듯하다. `new()`는 해당 인터페이스가 생성자를 가지고 있어야 함을 의미하는 Interface property다.
풀이하면 다음 함수는 타입(인터페이스)를 인수로 받아 해당 타입의 생성자를 실행하여 리턴하는 함수다.

```typescript
function create<T>(c: {new(): T; }): T {
    return new c();
}
```

createInstance 함수에 클래스 자체를 인수로 주면, 이 클래스(프로토타입)은 해당 클래스의 오브젝트를 리턴하는 함수이기 떄문에(signature를 보고 컴파일러가 알 수 있다),
createInstance에서 리턴된 오브젝트의 타입도 Infer할 수 있다. 그러므로 마지막 두 줄과 같은 타입 체크가 가능하다.

```typescript
class BeeKeeper {
    hasMask: boolean;
}

class ZooKeeper {
    nametag: string;
}

class Animal {
    numLegs: number;
}

class Bee extends Animal {
    keeper: BeeKeeper;
}

class Lion extends Animal {
    keeper: ZooKeeper;
}

function createInstance<A extends Animal>(c: new () => A): A {
    return new c();
}

createInstance(Lion).keeper.nametag;  // typechecks!
createInstance(Bee).keeper.hasMask;   // typechecks!
```