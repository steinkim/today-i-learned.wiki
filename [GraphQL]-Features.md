회사의 프로젝트에 GraphQL을 도입할 수 있는지 체크해보기 위해서, GraphQL 기술 문서를 뒤져 이 언어가 지원하는 기능이 뭔지 정리해보자.

## Filter

Argument를 줘서 필드가 해당 값을 가진 녀석들만 가지고 올 수 있다.

```
{
  human(id: "1000") {
    name
    height
  }
}
```

```json
{
  "data": {
    "human": {
      "name": "Luke Skywalker",
      "height": 1.72
    }
  }
}
```

## Variables

정의된 쿼리 자체에 파라미터를 선언할 수 있다.

```
query HeroNameAndFriends($episode: Episode) {
  hero(episode: $episode) {
    name
    friends {
      name
    }
  }
}
```

```
{
  "data": {
    "hero": {
      "name": "R2-D2",
      "friends": [
        {
          "name": "Luke Skywalker"
        },
        {
          "name": "Han Solo"
        },
        {
          "name": "Leia Organa"
        }
      ]
    }
  }
}
```

## 서로 다른 모델의 오브젝트 가져와서 합치기

