## 문제 상황

스트림을 이용하여 오브젝트의 리스트가 주어지면, 오브젝트의 특정 필드의 평균을 구하는 함수를 작성하고 싶다.,
특정 필드의 Type은 Double, Integer, Long이 올 수 있다(null이 올 수도 있기에 primitive가 아니라 wrapper 클래스를 사용한다). 

```java
@Getter
class MyClass {
    Integer field1;
    Double field2;
    Long field3;
}

class MyClassExample {

    private static Double meanOfInteger(List<MyClass> list, Function<MyClass, Integer> f) {
        // some sort of thing 
    } 
    private static Double meanOfDouble(List<MyClass> list, Function<MyClass, Double> f) {
        // the same sort of thing
    }
    private static Double meanOfLong(List<MyClass> list, Function<MyClass, Long> f) {
        // the very same sort of thing
    }

    public static void main(String[] args) {
        List<MyClass> list = new ArrayList<>();
        list.add(myObject1)
        list.add(myObject2)
        list.add(myObject3)
        meanOfInteger(list, MyClass::getField1);
        meanOfDouble(list, MyClass::getField2);
        meanOfLong(list, MyClass::getField3);
    }
}
```

개 구리다.

## 1차 시도 - 오버로딩

함수 이름이라도 같은 걸 써서 간결하게 만들어보자.

```java
class MyClassExample {

    private static Double meanOf(List<MyClass> list, Function<MyClass, Integer> f) {
        // some sort of thing 
    } 
    // ERROR: duplicate function signature.
    private static Double meanOf(List<MyClass> list, Function<MyClass, Double> f) {
        // the same sort of thing
    }
    private static Double meanOf(List<MyClass> list, Function<MyClass, Long> f) {
        // the very same sort of thing
    }

    public static void main(String[] args) {
        List<MyClass> list = new ArrayList<>();
        list.add(myObject1)
        list.add(myObject2)
        list.add(myObject3)
        meanOf(list, MyClass::getField1);
        meanOf(list, MyClass::getField2);
        meanOf(list, MyClass::getField3);
    }
}
```

왜인지 `Function<MyClass, Integer>`와 `Function<MyClass, Double>` 등은 다른 타입으로 취급되지 않는다. 따라서 오버로딩이 불가하다.\
그리고 여전히 똑같은 코드를 세번이나 반복해야 하는 개구린 상황 그대로다.

## 2차 시도 - 제네릭 메소드

```java
class MyClassExample {

    private static <T> Double meanOf(List<MyClass> list, Function<MyClass, T> f) {
        return list.stream()
                   .map(f)
                   .filter(Objects::nonNull)
                   // ERROR: cannot convert T to double
                   .mapToDouble(v -> v)
                   .average()
                   .getAsDouble()
    } 

    public static void main(String[] args) {
        List<MyClass> list = new ArrayList<>();
        list.add(myObject1)
        list.add(myObject2)
        list.add(myObject3)
        meanOf(list, MyClass::getField1);
        meanOf(list, MyClass::getField2);
        meanOf(list, MyClass::getField3);
    }
}
```

여기서 안되는 꼼수들:

1. `mapToDouble(v -> (double) v`: cannot cast T to double
2. `mapToDouble(v -> (Double) v`: 컴파일은 됐는데 실제로 돌려보면 값이 다 날아갔던 것으로 기억

## 일단 내린 해결책 - Bounded type parameter

[Integer, Double, Long은 모두 Number의 Subclass](https://docs.oracle.com/javase/8/docs/api/java/lang/Number.html)이므로,

```java
class MyClassExample {

    private static <T extends Number> Double meanOf(List<MyClass> list, Function<MyClass, T> f) {
        return list.stream()
                   .map(f)
                   .filter(Objects::nonNull)
                   // ERROR: cannot convert T to double
                   .mapToDouble(Number::doubleValue)
                   .average()
                   .getAsDouble()
    } 

    public static void main(String[] args) {
        List<MyClass> list = new ArrayList<>();
        list.add(myObject1)
        list.add(myObject2)
        list.add(myObject3)
        meanOf(list, MyClass::getField1);
        meanOf(list, MyClass::getField2);
        meanOf(list, MyClass::getField3);
    }
}
```

작동하긴 하지만 뭔가 더 나은 방법이 없었나 찜찜하다.

## 보너스: instanceof를 이용한 제네릭 메소드로 오버로딩 안되는 상황 극복하기

```java
    private static <T> void genericMethodExample(T t) throws Exception {
        if t instanceof int {
            // do int specific behavior
        } else if t instanceof double {
            // do double specific behavior
        } else if t instanceof long {
            // do long specific behavior
        } else {
            throw new Exception('Unexpected type')
        }
    }
```

예쁜 방법인지는 모르겠지만 굳이 하고 싶다면 이런 방법도 있다... 오버로드로 해결이 안될 때 사용할만한 workaround
