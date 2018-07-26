## Basic

`let x = 3;`

x의 타입은 자명하게도 number이다.

## Best common type

배열 리터럴을 변수에 대입하면, 그 변수의 타입은 배열의 원소들의 타입 중에서 모든 원소와 compatible인 타입의 배열이 된다.
그런 타입이 없는 경우에는 그냥 원소들의 union type의 배열이 된다.

## Contextual type

```typescript
window.onmousedown = function(mouseEvent) {
    console.log(mouseEvent.button);  //<- Error
};
```

좌변의 타입(매개변수 타입, 리턴 타입)이 정해져 있기 때문에, 우변의 값이 compatible하지 않다는 것을 알 수 있다.
여태껏 봤던 우변의 리터럴로부터 좌변의 타입이 결정되는 것과 달리, 이건 좌변의 타입을 이미 알고 있기 때문에 우변의 타입이 추론되어 합불 여부를 볼 수 있다.

```typescript
window.onmousedown = function(mouseEvent: any) {
    console.log(mouseEvent.button);  //<- Now, no error is given
};
```

에러가 발생하지 않는 이유는, explicit하게 type을 명시했기 때문이다. 추론된 type은 명시된 type에 의해 override 된다.

```typescript
function createZoo(): Animal[] {
    return [new Rhino(), new Elephant(), new Snake()];
}
```

함수의 리턴 타입이 이미 Animal[]로 정해져 있으므로, 리턴되는 값의 타입은 **Animal**, Rhino, Elephant, Snake 중에서 Best common type의 배열이 된다.