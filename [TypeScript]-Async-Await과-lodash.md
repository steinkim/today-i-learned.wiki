## 문제 상황

TypeORM의 ManyToMany relation을 불러와야 한다. 그런데, 그게 다음과 같이 lazy하게 정의되어 있다.

```typescript
import {Entity, PrimaryGeneratedColumn, Column, ManyToMany, JoinTable} from "typeorm";


@Entity()
export class Actor {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string;

    @ManyToMany(type => Movie, movie => movie.actors)
    @JoinTable()
    movies: Promise<Movie[]>;
}

@Entity()
export class Movie  {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    title: string;

    @ManyToMany(type => Actor, actor => actor.movies)
    @JoinTable()
    actors: Promise<Actor[]>;
    // cf. eager:
    // actors: Actor[];
}

// 다음과 같이 비동기적으로 가져온다.
const movie = new Movie();
const actors = await movie.actors
```

마블 어벤져스 1,2,3에 나오는 배우들을 모두 모아보고 싶다고 하자. 여기서 유틸 라이브러리인 [lodash](https://lodash.com/)를 사용하기로 한다.

## 돌아가지 않는 코드

자연스럽게 다음과 같이 짜보았다.

```typescript
import {getRepository} from "typeorm";
// import Movie

const avengersMovies: Movie[] = await getRepository(Movie)
    .createQueryBuilder("movie")
    .where(":title ~ movie.title", { title: 'The Avengers' })
    .getMany();

// trial 1
const actorsInAvengers = await
    _.chain(avengersMovies)
     .flatMap((movie: Movie) => movie.actors)
     .uniqBy("id")
     .map("name")
     .value();

// trial 2
const actorsInAvengers = 
    _.chain(avengersMovies)
     .flatMap(async (movie: Movie) => await movie.actors)
     .uniqBy("id")
     .map("name")
     .value();

// trial 3
const actorsInAvengers = await
    _.chain(avengersMovies)
     .flatMap(async (movie: Movie) => await movie.actors)
     .uniqBy("id")
     .map("name")
     .value();

console.log(actorsInAvengers); // always array of pending Promises
```

## 구린 해결책

for문을 돌려서 `await`하면 구리긴 하지만 돌아간다.

```typescript
const actorsInAvengersNested = []

for (const movie of avengersMovies) {
    for (const actor of await movie.actors) {
        actorsInAvengersDuplicated.push(actor)
    }
}

const actorsInAvengers =
    _.chain(actorsInAvengersDuplicated)
     .uniqBy("id")
     .map("name")
     .value();

console.log(actorsInAvengers); // array of names of actors in Avengers Movies.
```

개 구린 이유:
1. for 문이다.
2. iteration마다 await를 쳐서 매번 기다린다.

## 좀 나은 해결책

상황을 본질적으로 요약하자면, map에 비동기 함수를 넣어줌으로써 Promise들의 배열을 리턴하게 되었다.

Promise들의 배열을 어떻게 다루어야 하는가? 답은 `Promise.all(Promise<Movie>[])`이다. 이 함수 자체가 또 Promise를 리턴하므로,

```typescript
await Promise.all(Promise<Movie>[])
```

와 같이 await로 기다려주도록 해야 한다. 이러면 iteration 마다 블락되지는 않으면서 프라미스 배열의 모든 원소들이 끝날 때까지 기다린 후, 다음으로 넘어간다.

실제 코드는 다음과 같이 될 것이다.

```typescript 
// trial 4
const actorsInAvengers = 
    _.chain(await Promise.all(_.map(avengersMovies, (movie: Movie) => movie.actors)))
     .flatten()
     .uniqBy("id")
     .map("name")
     .value()

console.log(actorsInAvengers) // array of names of actors in Avengers movies.
```

## 의문점

여전히 의문점으로 남는 것은 trial 2가 왜 작동하지 않는가 하는 것이다.

lodash chaining을 이용해 함수형으로 짰지만 본질적으로 for 문 돌린 코드와 별 차이가 없는 로직이기 때문이다.

원소에 대해서 매번 await 쳐서 기다리고 그걸 모아서 flatMap 해주는 게 왜 안되는 지 모르겠다. flatMap이 아니라 map일 때도 안됐었다.

좀 더 알아볼 점.