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



