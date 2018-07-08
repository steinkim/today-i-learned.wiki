[Learn Kubernetes in Under 3 Hours: A Detailed Guide to Orchestrating Containers](https://medium.freecodecamp.org/learn-kubernetes-in-under-3-hours-a-detailed-guide-to-orchestrating-containers-114ff420e882)

위 링크의 설명을 요약하며 따라가보자.

## About demo app

![엑박](https://cdn-images-1.medium.com/max/1600/1*f-BD5CUxm6a_XPKRGH54gw.gif)

* SA-Frontend: a Nginx web server that serves our ReactJS static files. (port 8000)
* SA-WebApp: a Java Web Application that handles requests from the frontend. (port 8080)
* SA-Logic: a python application that performs Sentiment Analysis. (port 5000)

![엑박](https://cdn-images-1.medium.com/max/1600/1*oH9lP-4GWT8eQHh_X5obsw.gif)

## 로컬에서 실행하기

[여기](https://github.com/rinormaloku/k8s-mastery)에서 코드를 받을 수 있다.

### SA-Frontend

```sh
# at sa-frontend directory
npm install && npm run build
```

로 빌드하면 index.html이 나오는데, 이걸 nginx로 static file serving하면 된다.
nginx 설치 및 프로젝트 배포 방법은 다음과 같다.

```sh
brew install nginx
# nginx commands:
# 서버 시작 : $ nginx
# 서버 종료 : $ nginx -s stop
# 서버 재시작 : $ nginx -s reload
cp -r /path/to/sa-frontend/build/* /usr/local/Cellar/nginx/1.15.0/html
brew services restart nginx
```

설정 파일 위치: /usr/local/etc/nginx/nginx.conf
포트를 8000으로 변경해주자.
이제 localhost:8000 으로 접속하면 된다. 페이지만 뜰거고, 문장 분석은 다른 마이크로서비스들이 안 떠있어서 작동 안 한다.

#### Troubleshooting

nginx를 종료를 하고, 특정 포트를 닫아도 한번 열었던 frontend 앱이 계속 작동하는 문제가 있는데
이는 ServiceWorker라는 캐시 비슷한 것에서 소스를 가져오기 때문에 생기는 문제이다.
[How to Uninstall, Unregister or Remove a Service Worker](https://love2dev.com/blog/how-to-uninstall-a-service-worker/) 를 참조하여 localhost 도메인의 ServiceWorker를 uninstall 해주면 된다.

### SA-WebApp

```sh
brew install mvn
brew install java8
# at sa-webapp directory
mvn install
java -jar target/sentiment-analysis-web-0.0.1-SNAPSHOT.jar --sa.logic.api.url=http://localhost:5000
```

--sa.logic.api.url=http://localhost:5000 을 안 해주면 어떤 url로 sa-logic과 통신할 지 모르기 때문에 에러가 난다.

### SA-Logic

```sh
brew install python3
# at sa-logic/sa directory
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python -m textblob.download_corpora
python sentiment_analysis.py
```

## Dockerize

[도커 설치](https://store.docker.com/search?type=edition&offering=community)
설치하고, 실행한 뒤에 로그인하자.

### SA-Frontend

Dockerfile을 읽어서 이해한 후 다음 커맨드를 실행하자.

```sh
# at sa-frontend directory.
# npm install && npm run build
docker build -f Dockerfile -t $DOCKER_USER_ID/sentiment-analysis-frontend .
docker push $DOCKER_USER_ID/sentiment-analysis-frontend
docker pull $DOCKER_USER_ID/sentiment-analysis-frontend
docker run -d -p 8000:80 $DOCKER_USER_ID/sentiment-analysis-frontend
```

호스트 측 포트는 원하는 포트를 써주면 되지만, 도커 측 포트는 80번이어야 한다.
nginx docker 이미지에 nginx.conf가 그렇게 설정되어 있는 듯하다.

#### .dockerignore

Dockerfile과 같은 디렉터리에 다음과 같이 .dockerignore 을 작성하여 저장한다.

```
node_modules
src
public
```

### SA-WebApp

```
FROM openjdk:8-jdk-alpine
# Environment Variable that defines the endpoint of sentiment-analysis python api.
# use container ip of sa-logic instead
ENV SA_LOGIC_API_URL http://localhost:5000
# Add file from context to container path
ADD target/sentiment-analysis-web-0.0.1-SNAPSHOT.jar /
# This command below has no effect: just for doc purpose
EXPOSE 8080
CMD ["java", "-jar", "sentiment-analysis-web-0.0.1-SNAPSHOT.jar", "--sa.logic.api.url=${SA_LOGIC_API_URL}"]
```

container ip는 `docker inspect $CONTAINER_ID` 에서 볼 수 있다.

```sh
# at sa-webapp directory
# mvn install
docker build -f Dockerfile -t $DOCKER_USER_ID/sentiment-analysis-webapp .
docker push $DOCKER_USER_ID/sentiment-analysis-webapp
docker pull $DOCKER_USER_ID/sentiment-analysis-webapp
docker run -d -p 8080:8080 $DOCKER_USER_ID/sentiment-analysis-webapp
```

사실은 SA-Logic을 먼저 띄우고, `docker run -d -p 8080:8080 -e SA_LOGIC_API_URL='http://<container_ip or docker machine ip>:5000' $DOCKER_USER_ID/sentiment-analysis-webapp` 를 맨 마지막에 실행해야 한다 원래 마지막 줄 대신에. 이유는 `주의` 참조.

### SA-Logic

```
FROM ubuntu:latest
RUN apt-get update -y && \
    apt-get install -y python3-pip python-dev build-essential
COPY sa /app
WORKDIR /app
RUN pip3 install -r requirements.txt && \
    python3 -m textblob.download_corpora
EXPOSE 5000
ENTRYPOINT ["python3"]
CMD ["sentiment_analysis.py"]
```

ENTRYPOINT는 CMD와 유사하게 docker run 할 때 실행되는 커맨드를 지정한다.
차이점은 [여기](http://pyrasis.com/book/DockerForTheReallyImpatient/Chapter07/06) 를 참고.


```sh
# at sa-logic directory
docker build -f Dockerfile -t $DOCKER_USER_ID/sentiment-analysis-logic .
docker push $DOCKER_USER_ID/sentiment-analysis-logic
docker pull $DOCKER_USER_ID/sentiment-analysis-logic
docker run -d -p 5000:5000 $DOCKER_USER_ID/sentiment-analysis-logic
```

### 주의

sa-frontend <--> sa-webapp의 통신은 되지만, sa-webapp <--> sa-logic 은 되지 않는다.
그 이유는 전자는 외부에서 컨테이너롤 리퀘스트를 날리지만, 후자는 컨테이너에서 컨테이너로 리퀘스트를 날리기 때문이다.

그래서 정리하면, 컨테이너를 띄우는 순서는 logic --> webapp --> frontend 이다.
이런 dependency 따지고 일일이 ip 주소 환경변수에 넣어서 도커 실행시켜주는 게 얼마나 귀찮은가(ip나 포트가 바뀌면??).
그래서 k8s가 나온 듯하다.

## K8s getting started

[minikube 설치](https://kubernetes.io/docs/tasks/tools/install-minikube/)
minikube는 개발용 single-node k8s 클러스터라고 생각하면 될 듯.

```sh
minikube start
kubectl get nodes # you'll see minikube only (one node)
kubectl get pods # no resource
```

파일은 resource-manifest 디렉터리에 작성되어 있다.

## Pods

### 생성하기

resource-manifest 디렉터리에서: `kubectl create -f sa-frontend-pod.yaml`

### yaml 변경사항 적용

`kubectl apply -f sa-frontend-pod.yaml`

### 포트포워딩

`kubectl port-forward sa-frontend 80:80`

## Services

### Labeling

yaml 주석 참고. 이제 `kubectl get pods -l app=sa-frontend` 로 sa-frontend 에 속한 pods만 가져올 수 있다.

### 생성

pod와 동일한 방법으로 생성/적용해주면 된다.

`kubectl get svc`로 리스팅한다.

### Open service

`minikube service sa-frontend-lb` 로 service 를 브라우저에서 열 수 있다.

## Deployment

생성/적용법은 pod과 같다.

deployment 생성 후 남아도는 pod(직접 생성한)은 `kubectl delete pod <pod-name>`으로 삭제해주자.

### 새로운 버전 배포

yaml 파일에서 새로 빌드해서 푸시해둔 이미지로 수정하고 적용하면 된다. rollUpdate 세팅을 해놓으면 zero-downtime.
`kubectl rollout status deployment sa-frontend` 로 롤링 업데이트 되는 과정을 볼 수 있다.

### 롤백하기

```sh
# see deployment history
kubectl rollout history deployment sa-frontend
# go back to first revision
kubectl rollout undo deployment sa-frontend --to-revision=1
```

## k8s-structure

![엑박](https://cdn-images-1.medium.com/max/1600/1*TYp53OHX7D0Ull5INe6QIA.png)

*궁금증: 같은 서비스인데 왜 sa-web-app, sa-frontend는 LoadBalancer고, sa-logic은 그냥 Service(without such type)인가?*

## Kube-DNS

sa-web-app-deployment.yaml 을 보면, ip 주소나 일반적인 도메인이 아니라 `http://sa-logic` 을 환경변수로 넣어주고 있다.
sa-logic 과 그 서비스에 해당하는 ip 주소의 mapping이 kube-dns에 저장되어 있기 때문에 가능하다.
모든 pod들은 디폴트로 kube-dns를 사용한다.

## 마지막 이슈

sa-frontend 를 npm run build 할 당시에 sa-web-app을 향한 url을 localhost:8080으로 해뒀는데
이걸 80번 포트, sa-web-app-lb의 ip 주소로 바꿔야 한다. 컨테이너에서 컨테이너를 접근하는 것이 아니라,
브라우저(외부)에서 컨테이너로 접근하는 거라서 kube-dns를 활용할 수 없다.
**좀 구려서 해결방안이 있으면 좋겠다. 도메인을 따는 게 답??**

서비스의 ip는 `minikube service list` 명령어로 알아내면 된다.

## 마지막의 마지막 이슈

registerWorker.js 가 작동하지 않는데, 192.168. ... 은 secure origin이 아니어서 그렇다(개나소나 워커 프로세스를 등록하면 안되니까).

## 더 알아볼 것들

* Service의 Type
