```typescript
interface LabelledValue {
    label: string;
}

// 리터럴로 { label: string } 을 LabelledValue 대신 써도 된다.
function printLabel(labelledObj: LabelledValue) {
    console.log(labelledObj.label);
}

let myObj = {size: 10, label: "Size 10 Object"};
printLabel(myObj);
```

## Optional Properties

? 을 property name 바로 뒤에 붙이면 된다.

```typescript
interface SquareConfig {
    color?: string;
    width?: number;
}

function createSquare(config: SquareConfig): { color: string; area: number } {
    let newSquare = {color: "white", area: 100};
    if (config.clor) {
        // Error: Property 'clor' does not exist on type 'SquareConfig'
        newSquare.color = config.clor;
    }
    if (config.width) {
        newSquare.area = config.width * config.width;
    }
    return newSquare;
}

let mySquare = createSquare({color: "black"});
```

## Readonly properties

readonly를 property name 앞에 붙이면 된다.

```typescript
et a: number[] = [1, 2, 3, 4];
let ro: ReadonlyArray<number> = a;
// All mutable methods are removed.
ro[0] = 12; // error!
ro.push(5); // error!
ro.length = 100; // error!
a = ro; // error!

// This works. as number[] changes ro back to normal array.
a = ro as number[];
```

## Excess Property Checks

```typescript
interface SquareConfig {
    color?: string;
    width?: number;
}

function createSquare(config: SquareConfig): { color: string; area: number } {
    // ...
}

// error: 'colour' not expected in type 'SquareConfig'
let mySquare = createSquare({ colour: "red", width: 100 });
```
`{ colour: "red", width: 100 }` 이 변수가 아니라 **object literal** 이기 때문에 excessive property check를 겪는다. 
interface에서 선언되지 않은 property가 포함되면 에러를 발생시킨다.

### Workaround 1

Type assertion을 이용하는 방법. 컴파일러에게 *I know what I am doing*이라고 말하는 패기 넘치는 방법이다.

```typescript
let mySquare = createSquare({ width: 100, opacity: 0.5 } as SquareConfig);
```

### Workaround 2 (preferred)

Interface 자체에 명시적으로 다른 프로퍼티도 허용하는 것이다. Workaround 라기보다는 이게 정도인 듯.

```typescript
interface SquareConfig {
    color?: string;
    width?: number;
    [propName: string]: any; // index signature
}
```

## Function Types

property 선언 뿐 아니라 오브젝트 내의 함수(메소드?)도 선언이 가능하다.

```typescript
interface SearchFunc {
    (source: string, subString: string): boolean; // function prototype 을 쓰면 된다.
}

let mySearch: SearchFunc;
mySearch = function(source: string, subString: string) {
    let result = source.search(subString);
    return result > -1;
}

// parameter 명이 달라도, 심지어 type 이 명시되지 않아도 상관 없다. (Type inference)
let mySearch: SearchFunc;
mySearch = function(src: string, sub: string): boolean {
    let result = src.search(sub);
    return result > -1;
}
let mySearch: SearchFunc;
mySearch = function(src, sub) {
    let result = src.search(sub);
    return result > -1;
}
```

## Indexable types

```typescript
interface StringArray {
    [index: number]: string;
}

let myArray: StringArray;
myArray = ["Bob", "Fred"];

let myStr: string = myArray[0];
```

index의 type은 string과 number가 가능하다. string --> type1, number --> type2 라고 하면
type2는 반드시 type1의 subtype이어야 한다. 왜냐면 number 인덱스도 javascript로 컴파일 되는 과정에서 결국 string 인덱스가 되기 때문이다.
dict[100] --> dict['100']

```typescript
class Animal {
    name: string;
}
class Dog extends Animal {
    breed: string;
}

// Error: indexing with a numeric string might get you a completely separate type of Animal!
interface NotOkay {
    [x: number]: Animal;
    [x: string]: Dog;
}

interface NumberDictionary {
    [index: string]: number;
    length: number;    // ok, length is a number dict['length']: number makes sense.
    name: string;      // error, the type of 'name' is not a subtype of the indexer. dict['name']: string doesn't make sense. 'name' --> should map to number, not string.
}
```
