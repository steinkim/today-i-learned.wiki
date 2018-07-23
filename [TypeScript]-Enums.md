## Numeric enums

```typescript
enum E {
    A = getSomeValue(),
    B, // error! 'A' is not constant-initialized, so 'B' needs an initializer
}
```

## String enums

```typescript
enum Direction {
    Up = "UP",
    Down = "DOWN",
    Left = "LEFT",
    Right = "RIGHT",
}
```

auto increment가 없으므로, 각각 초기화해주어야 한다.

## 끔찍한 혼종

```typescript
enum BooleanLikeHeterogeneousEnum {
    No = 0,
    Yes = "YES",
}
```

가능하면 사용하지 않기를 추천함.

## Computed and constant members

Constant member: 컴파일 시간에 값을 알 수 있는 녀석들. literal과 그들의 (basic) unary, binary operator 결과값을 포함한다. 그 외에 method call이 있는 경우 등은 constant가 아니다.

```typescript
enum FileAccess {
    // constant members
    None,
    Read    = 1 << 1,
    Write   = 1 << 2,
    ReadWrite  = Read | Write,
    // computed member
    G = "123".length
}
```

## Union enums and enum member types

enum의 멤버들이 모두 literal이면,

1. enum 멤버 또한 타입으로 취급된다.

```typescript
enum ShapeKind {
    Circle,
    Square,
}

interface Circle {
    kind: ShapeKind.Circle;
    radius: number;
}

interface Square {
    kind: ShapeKind.Square;
    sideLength: number;
}

let c: Circle = {
    kind: ShapeKind.Square,
    //    ~~~~~~~~~~~~~~~~ Error!
    radius: 100,
}
```

2. enum 자체는 멤버들(타입으로 취급되는)의 union type으로 취급된다.

다음 조건문은 따져보면 이상하다(항상 참이기 때문). 이런 실수를 typescript 컴파일러가 잡아줌.

```typescript
enum E {
    Foo,
    Bar,
}

function f(x: E) {
    if (x !== E.Foo || x !== E.Bar) {
        //             ~~~~~~~~~~~
        // Error! Operator '!==' cannot be applied to types 'E.Foo' and 'E.Bar'.
    }
}
```

## Enums at runtime

enum 은 자체로 오브젝트다.

```typescript
enum E {
    X, Y, Z
}

function f(obj: { X: number }) {
    return obj.X;
}

// Works, since 'E' has a property named 'X' which is a number.
f(E);
```

### Reverse mappings

```typescript
enum Enum {
    A
}
let a = Enum.A;
let nameOfA = Enum[a]; // "A"
```

컴파일 시에 enum 오브젝트는 forward mapping(key --> value), reverse mapping(value --> key)을 모두 갖는 오브젝트로 컴파일 된다.
enum member 중에서 enum member를 참조하는 경우가 있는데, 그 경우는 컴파일 시 inlined(`#define` 문의 효과처럼 리터럴이 그대로 소스코드로 들어가는 것)되지 않고 레퍼런스로 남는다.
주의할 것은 string enum 멤버는 reverse mapping을 생성하지 않는다는 것이다.

### `const` enums

const enums 는 컴파일 후 완전히 사라지며 대신 참조하는 모든 곳에 inlined 된다(`#define` 문으로 정의한 enum이라고 생각하면 될 듯). 컴파일 타임에 모든 값을 알 수 있어야 하므로, computed 멤버가 올 수 없다.

```typescript
const enum Directions {
    Up,
    Down,
    Left,
    Right
}

let directions = [Directions.Up, Directions.Down, Directions.Left, Directions.Right]
```

```javascript
var directions = [0 /* Up */, 1 /* Down */, 2 /* Left */, 3 /* Right */];
```

## Ambient enums

```typescript
declare enum Enum {
    A = 1,
    B,
    C = 2
}
```

보통 enum과의 차이점은 이 녀석은 초기화되지 않은 모든 멤버들을 computed로 간주한다는 것이다.
그리고 이 녀석은 컴파일 시 자바스크립트로 변환되지 않기 때문에, 이미 존재하는 enum type을 나타낼 때에만 써야 한다. 
보통 사용 예시는 기존의 자바스크립트 라이브러리를 타입스크립트 형태로 선언하는 것이다. @types 를 말하는 것인듯?

[더 알아봐야 한다.](https://basarat.gitbooks.io/typescript/docs/types/ambient/intro.html)
