전체적인 과정은 다음과 같다.

1. M2M으로 이어줄 두 모델 생성
2. 조인 테이블 생성

모델 이름을 One, Other 라고 하자.

# 직접 해줘야 하는 것

## M2M으로 이어줄 모델/스키마 생성

`models/one.rb`

```ruby
has_many :others, through: `one_others (또는 원하는 테이블 이름)`
has_many :one_others  # Rails does not do this for you
```

`db/migrate/create_ones.rb`

rails generate model One `attribute_name`:`attribute_type` ...

## Join table 생성

`models/one_others.rb`

```ruby
belongs_to :one
belongs_to :other
validates :one, presence: true
validates :other, presence: true
```

`db/migrate/create_one_others.rb`

```ruby
create_table :one_others do |t|
  t.references :one, index: true, foreign_key: true  # Optional: rails doesn't do this for you
  t.references :other, index: true, foreign_key: true  # Optional: rails doesn't do this for you
end
add_index :benchmark_tag_shops, [:benchmark_tag_id, :shop_id], unique: true  # Optional: rails doesn't do this for you
```

# Rails가 해주는 것

오브젝트 M2M 관계 생성/삭제 시 join table에 propagate 해준다.

`has_many :others, through: ` 대신에 `has_and_belongs_to_many :others` 를 사용하면
따로 조인 오브젝트 모델 파일 생성을 안해도 된다(has_many :one_others 도 불필요).
하지만 조인 테이블 이름을 원하는 것으로 사용할 수 없다. one_other 라는 모델도 정의할 수 없다.

**그리고 이 경우에도 그 이름에 해당하는 조인 테이블은 알아서 생성해줘야 한다.**

# 오브젝트 관계 생성 및 삭제 방법

* 생성: `one.others << other`
* 단일 삭제: `one.others.delete(other)`
* 전체 삭제: `one.others.clear`

## Update 구현에 관한 생각

### 전체 삭제 후 새롭게 추가

```ruby
one.others.clear
new_others.each do |other|
  one.others << other
end
```

그 외 방식이 생각나면 밑에 후술.

# Reference

* [Active Record Migration](http://guides.rubyonrails.org/active_record_migrations.html)
* [Active Record Association](http://guides.rubyonrails.org/association_basics.html)
* [has_many Association Reference](http://guides.rubyonrails.org/association_basics.html#has-many-association-reference)
* [How to delete a m2m association](http://neyric.com/2007/07/08/how-to-delete-a-many-to-many-association-with-rails/#.W0MyAtgzai4)
