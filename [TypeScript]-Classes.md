## Inheritance

```typescript
class Animal {
    name: string;
    constructor(theName: string) { this.name = theName; }
    move(distanceInMeters: number = 0) {
        console.log(`${this.name} moved ${distanceInMeters}m.`);
    }
}

class Snake extends Animal {
    constructor(name: string) { super(name); }
    move(distanceInMeters = 5) {
        console.log("Slithering...");
        super.move(distanceInMeters);
    }
}

class Horse extends Animal {
    constructor(name: string) { super(name); }
    move(distanceInMeters = 45) {
        console.log("Galloping...");
        super.move(distanceInMeters);
    }
}

let sam = new Snake("Sammy the Python");
let tom: Animal = new Horse("Tommy the Palomino");

sam.move();
tom.move(34);
```

```
Slithering...
Sammy the Python moved 5m.
Galloping...
Tommy the Palomino moved 34m
```

subclass constructor는 반드시 super() 호출을 해야한다. this를 통해 property에 접근하기 전에도 super() 호출이 필요하다.

## Public, protected, private

private 변수는 이름과 타입이 같다고 해서 타입 호환되는 것은 아니다. 반드시 origin이 같아야 한다(상속 등으로).

```typescript
class Animal {
    private name: string;
    constructor(theName: string) { this.name = theName; }
}

class Rhino extends Animal {
    constructor() { super("Rhino"); }
}

class Employee {
    private name: string;
    constructor(theName: string) { this.name = theName; }
}

let animal = new Animal("Goat");
let rhino = new Rhino();
let employee = new Employee("Bob");

animal = rhino;
animal = employee; // Error: 'Animal' and 'Employee' are not compatible
```

## Readonly modifier

```typescript
class Octopus {
    readonly name: string;
    readonly numberOfLegs: number = 8;
    constructor (theName: string) {
        this.name = theName;
    }
}
let dad = new Octopus("Man with the 8 strong legs");
dad.name = "Man with the 3-piece suit"; // error! name is readonly

class Octopus {
    readonly numberOfLegs: number = 8;
    constructor(readonly name: string) {
    }
}
```

### Parameter properties

constructor에 modifier를 붙여서 파라미터 선언하는 것 만으로 프로퍼티 선언도 되고, constructor에서 value를 셋한다는 내용도 넣을 수 있다.
modifier 종류에 상관없이 public, protected, private, readonly 모두 가능한 수법.

```typescript
class Octopus {
    readonly numberOfLegs: number = 8;
    constructor(readonly name: string) {
        // 암시된 코드: 
        // this.name = name;
    }
}
```

## Accessors

```typescript
let passcode = "secret passcode";

class Employee {
    private _fullName: string;

    get fullName(): string {
        return this._fullName;
    }

    set fullName(newName: string) {
        if (passcode && passcode == "secret passcode") {
            this._fullName = newName;
        }
        else {
            console.log("Error: Unauthorized update of employee!");
        }
    }
}

let employee = new Employee();
employee.fullName = "Bob Smith";
if (employee.fullName) {
    console.log(employee.fullName);
}
```

주의할 점은 ECMA 5 이상으로 컴파일된다는 것이다. 그리고 accessor가 설정된 변수는 readonly가 된다.

## Abstract Classes

추상 클래스, 인터페이스 모두 오브젝트로 만들 수 없다는 게 같지만, 추상 클래스는 implementation detail을 가질 수 있다.

다만, 추상 메소드는 인터페이스처럼 세부 구현이 없다. 그러니까 추상 메소드가 아닌 메소드가 없는 추상 클래스는 인터페이스와 거의 같다.

## Constructor functions

In JavaScript,

```javascript
let Greeter = (function () {
    function Greeter(message) {
        this.greeting = message;
    }
    Greeter.prototype.greet = function () {
        return "Hello, " + this.greeting;
    };
    return Greeter;
})();

let greeter;
greeter = new Greeter("world");
console.log(greeter.greet());
```

In TypeScript,

```typescript
class Greeter {
    static standardGreeting = "Hello, there";
    greeting: string;
    greet() {
        if (this.greeting) {
            return "Hello, " + this.greeting;
        }
        else {
            return Greeter.standardGreeting;
        }
    }
}

let greeter1: Greeter;
greeter1 = new Greeter();
console.log(greeter1.greet());

let greeterMaker: typeof Greeter = Greeter;
greeterMaker.standardGreeting = "Hey there!";

let greeter2: Greeter = new greeterMaker();
console.log(greeter2.greet());
```

클래스에서 오브젝트를 만든 것이 아니라, 클래스의 타입(메타 클래스)으로 부터 클래스 자체를 만들어서 변수에 저장했다.

## Using a class as an interface

인터페이스는 클래스를 상속할 수 있다.

