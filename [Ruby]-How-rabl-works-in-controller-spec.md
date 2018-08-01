## 문제 상황

1. 컨트롤러를 작성함
2. postman을 이용해서 테스트했을 때는 잘 작동함
3. controller spec을 돌렸을 때만 empty response가 발생하여 test fail

controller spec의 문제라고 결론지었다.

## controller spec 분석

`rake routes` 을 보고 작성한 `get :action_name ...`(http request를 날리는 부분) 부분에는 전혀 문제가 없다.

경로 뿐 아니라 파라미터까지 완벽하게 날려줬음. 즉 리퀘스트 자체는 postman에서 날린 것과 동일하다.

심지어 controller action에서 request url을 찍어도 봤음. 정확히 url path가 일치한다.

## render_views

`render_views` 에서 views가 erb같은 template 이라고 생각해서 필요없다고 판단하고 쓰지 않았는데 이게 원인이었다.

추가해주니 정상적으로 작동함

## Reference

* [Rabl - Testing with RSpec](https://github.com/nesquena/rabl/wiki/Testing-with-rspec)