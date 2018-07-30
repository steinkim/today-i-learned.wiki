## Structural typing (<--> nominal typing)

```typescript
interface Named {
    name: string;
}

class Person {
    name: string;
}

let p: Named;
// OK, because of structural typing
p = new Person();
```

위 코드에서는 타입스크립트에서는 OK지만, 자바 같은 곳에서는 에러가 난다(자바 syntax로 위와 같은 내용을 작성했다고 가정).
이는 타입스크립트는 멤버만 모두 포함하면 compatible 타입이라고 인정하지만, 자바에서는 extend ot implement 해야만 is-a relationship이 인정되기 때문이다.
타입스크립트의 typing: Structural typing, 자바의 typing: Nominal typing 이라고 한다.

## Basic

```typescript
interface Named {
    name: string;
}

let x: Named;
// y's inferred type is { name: string; location: string; }
let y = { name: "Alice", location: "Seattle" };
x = y; // OK.
```

```typescript
function greet(n: Named) {
    alert("Hello, " + n.name);
}
greet(y); // OK
```

## Function compatibility

```typescript
let x = (a: number) => 0;
let y = (b: number, s: string) => 0;

y = x; // OK
x = y; // Error
```

이번에는 파라미터가 더 많은 함수를 대입할 때 에러가 난다(인터페이스와는 정반대다?)
하지만 이렇게 생각해보자.

> 인터페이스에서는 멤버가 많을 수록 범용적이나, 함수에서는 파라미터가 적을 수록 범용적이다.

따라서, 범용적인 것이 우변으로 온다는 일관됨 원칙이 성립한다. 그리고 타입과 순서만 중요하고 파라미터 이름은 중요하지 않다.

```typescript
let x = () => ({name: "Alice"});
let y = () => ({name: "Alice", location: "Seattle"});

x = y; // OK
y = x; // Error because x() lacks a location property
```

> 리턴값의 인터페이스는 역시 멤버가 많을수록 범용적이다.

### Function Parameter Bivariance

```typescript
enum EventType { Mouse, Keyboard }

interface Event { timestamp: number; }
interface MouseEvent extends Event { x: number; y: number }
interface KeyEvent extends Event { keyCode: number }

function listenEvent(eventType: EventType, handler: (n: Event) => void) {
    /* ... */
}

// Unsound, but useful and common
listenEvent(EventType.Mouse, (e: MouseEvent) => console.log(e.x + "," + e.y));

// Undesirable alternatives in presence of soundness
listenEvent(EventType.Mouse, (e: Event) => console.log((<MouseEvent>e).x + "," + (<MouseEvent>e).y));
listenEvent(EventType.Mouse, <(e: Event) => void>((e: MouseEvent) => console.log(e.x + "," + e.y)));

// Still disallowed (clear error). Type safety enforced for wholly incompatible types
listenEvent(EventType.Mouse, (e: number) => console.log(e));
```

MouseEvent라는 더 specific한 function을 넘겨주었으나, listenEvent에서 받은 argument는 Event로 취급된다.
타입적으로 sound하지는 않지만, javascript에서 흔한 패턴이라 허용한다. 마지막 줄은 Event가 필요한데 number를 주었으므로 뿌뿌.

### Optional Parameters and Rest Parameters

```typescript
function invokeLater(args: any[], callback: (...args: any[]) => void) {
    /* ... Invoke callback with 'args' ... */
}

// Unsound - invokeLater "might" provide any number of arguments
invokeLater([1, 2], (x, y) => console.log(x + ", " + y));

// Confusing (x and y are actually required) and undiscoverable
invokeLater([1, 2], (x?, y?) => console.log(x + ", " + y));
```

컴파일러 입장에서는 [1,2]를 계산해야만 length를 알기 때문에 args와 callback이 compatible한지 알 수 없어서 그냥 pass를 시킨다.
즉, `invokeLater([1], (x, y) => console.log(x + ", " +_ y));` 라고 호출해도 컴파일러는 OK할 것임.
그리고 `(x?, y?) => console.log(x + ", " +_ y));` 에서 함수 body 쪽을 보면 분명히 x, y가 모두 필요함에도 불구하고 x?, y? 같이 optional parameter를 쓰고 있는데
이것 역시 컴파일러가 함수 body를 evaluate 하기 전에는 type inference 만으로 알아낼 수 없다.

### Functions with overloads



## Enums

enums, numbers 는 서로 compatible 하지만 서로 다른 종류의 enum끼리는 compatible하지 않다. 

## Classes

```typescript
class Animal {
    feet: number;
    constructor(name: string, numFeet: number) { }
}

class Size {
    feet: number;
    constructor(numFeet: number) { }
}

let a: Animal;
let s: Size;

a = s;  //OK
s = a;  //OK
```

클래스의 compatible을 따질 때, instance part만 중요하고 static part(member, method) 는 중요하지 않다. 그래서 constructor(which is static part)가 incompatible이어도 상관 없다.

### private, protected

private, protected modifier가 붙은 멤버가 있으면 nominal typing으로 변해서 그 멤버들은 상속관계가 있어야만 compatible한 것으로 취급된다.

## Generics

```typescript
interface Empty<T> {
}
let x: Empty<number>;
let y: Empty<string>;

x = y;  // okay, y matches structure of x
```

```typescript
interface NotEmpty<T> {
    data: T;
}
let x: NotEmpty<number>;
let y: NotEmpty<string>;

x = y;  // error, x and y are not compatible
```

```typescript
let identity = function<T>(x: T): T {
    // ...
}

let reverse = function<U>(y: U): U {
    // ...
}

identity = reverse;  // Okay because (x: any)=>any matches (y: any)=>any
```

