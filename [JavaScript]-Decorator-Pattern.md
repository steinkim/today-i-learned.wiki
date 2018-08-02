## 클래스의 DRY

클래스를 여럿 작성하다보면, 중복되는 속성, 메소드가 생기기 마련이다.

DRY 원리에 따라서, 이런 반복은 가능한 줄이는 것이 좋다.

## 기존의 방법 - 상속

우선 가장 먼저 떠오르는 방식은 상속이다.

```javascript
function Espresso() {
  this.cost = 2500;
}

function Americano() {
  Espresso.call(this);
  this.cost = (new Espresso()).cost + 500;
  this.water = 250;
}

function CafeLatte() {
  Americano.call(this);
  this.cost = (new Americano()).cost + 500;
  this.milk = 100;
}

const espresso = new Espresso();
// { cost: 2500 }

const americano = new Americano();
// { cost: 3000, water: 250 }

const cafeLatte = new CafeLatte();
//{ cost: 3500, water: 250, milk: 100 }
```

상속 없이 Americano, CafeLatte 를 작성했다면, this.cost, this.water 등의 코드를 계속 중복해서 작성했을 것이다.

변경 사항이 필요하면, 일괄 변경해주어야 하는 문제가 발생할 것이다.

상속은 부모의 속성, 메소드를 `모두` 포함하는 is-a 관계에서 사용이 가능하며, 

이러한 제약 조건 때문에 유연함이 떨어진다.

> 만약 다른 클래스 속성/메소드의 일부만 물려받고 싶다면?

> 만약 서로 다른 여러 개의 클래스로 부터 속성이나 메소드를 원하는 것만 뽑아서 물려받고 싶다면?

이때, 데코레이터가 등장한다.

## 새로운 방법 - 데코레이터

```javascript
function Espresso() {
  this.cost = 2500;
}

function Americano() {
  Espresso.call(this);
  this.cost = (new Espresso()).cost + 500;
  this.water = 250;
}

function CafeLatte() {
  Americano.call(this);
  this.cost = (new Americano()).cost + 500;
  this.milk = 100;
}

function Water (espresso) {
  espresso.cost = espresso.cost + 500;
  espresso.water = 250;
  return espresso;
}

function Milk (espresso) {
  espresso.cost = espresso.cost + 500;
  espresso.milk = 100;
  return espresso;
}

const espresso = new Espresso();
// { cost: 2500 }
const americano = Water(new Espresso());
// { cost: 3000, water: 250 }
const cafeLatte = Milk(Water(new Espresso()));
// { cost: 3500, water: 250, milk: 100 }
const antoccino = Milk(new Espresso());
// { cost: 3000, milk: 100 }
```

딱딱한 계층 구조 없이, 자유롭게 공통이 아닌 추가되는 속성을 섞어서 사용할 수 있게 되었다. 

> 만약 다른 클래스 속성/메소드의 일부만 물려받고 싶다면? --> 우유를 넣기 위해 아메리카노를 거치지 않고 바로 에스프레소에 우유를 섞을 수 있었다.

> 만약 서로 다른 여러 개의 클래스로부터 속성이나 메소드를 원하는 것만 뽑아서 물려받고 싶다면? --> 에스프레소에 카페라떼의 일부인 우유만을 섞을 수 있었다.

대신에, 위 코드에는 반복이 조금 존재한다. 클래스(프로토타입)를 만들어 반복을 줄여보자. 덤으로, es6 클래스를 사용해서 재작성해보자.

```javascript
class Espresso {
    constructor() {
        this.cost = 2500;
    }
}

function Water (espresso) {
  espresso.cost = espresso.cost + 500;
  espresso.water = 250;
  return espresso;
}

function Milk (espresso) {
  espresso.cost = espresso.cost + 500;
  espresso.milk = 100;
  return espresso;
}

class Americano extends Espresso {
    constructor() {
        super();
        this = Water(this);
    }
}

function Shot (americano) {
    americano.cost += 500;
    return americano;
}

class DoubleShotAmericano extends Americano {
    constructor() {
        super();
        this = Shot(this);
    }
}

class CafeLatte extends Americano {
    constructor() {
        super();
        this = Milk(this);
    }
}

class Antoccino extends Espresso {
    constructor() {
        super();
        this = Milk(this):
    }
}

const espresso = new Espresso();
// { cost: 2500 }
const americano = new Americano();
// { cost: 3000, water: 250 }
const cafeLatte = new CafeLatte();
// { cost: 3500, water: 250, milk: 100 }
const antoccino = new Antoccino();
// { cost: 3000, milk: 100 }
const doubleShotAmericano = new DoubleShotAmericano();
// { cost: 3500, water: 250 }
```

당장은 코드가 더 길어보이겠지만, 다양한 조합의 클래스를 유연하게 만들 수 있는 잠재력을 얻었다.

## Reference

* [JavaScript Decorator Pattern](http://blog.jeonghwan.net/javascript-decorator-pattern/)