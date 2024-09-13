
'올클' 서비스가 앱으로 출시 예정입니다!!(언젠가..)

이에 React Native를 도입하여 앱 환경을 만들고, WebView를 통해 서비스할 계획입니다.🙂

## Monorepo 형태로 관리하기

```php
Monorepo(모노레포)는 "monolithic repository"의 줄임말로, 여러 개의 앱이나 패키지를 단일 저장소에 포함하는 것을 말합니다.

대규모 프로젝트의 개발 속도를 높이고, 코드 공유를 용이하게 하며, 단일 진실 공급원(single source of truth) 역할을 할 수 있습니다.
```


### Monorepo의 장점
* Visibility : 리포지터리가 하나이기 때문에 모든 프로젝트의 코드와 자원(assets) 간의 관계와 의존성을 한눈에 확인할 수 있습니다.

* Collaboration : 모든 커밋 히스토리가 한 리포지터리에 남기 때문에 히스토리를 추적하거나 전체 리포지터리의 개발 방향을 이해하는 게 쉬워집니다.

* Speed : 배포와 빌드, 테스트와 같은 작업을 병렬로 한 번에 처리할 수 있으므로 한 번의 명령으로 여러 개의 리포지터리에서 작업을 진행할 수 있습니다.

<br />

🔥 **개발의 생산성을 향상시키기 위해 React Native 프로젝트와 React프로젝트를 모노레포로 구성하여 관리하도록 하겠습니다.**


### Monorepo 환경 구성

* Package Manager : **yarn**
* Build Tool : **Turborepo**
  * `turbo.json` 을 통해 각 프로젝트의 빌드 및 실행 명령을 정의



***


## `apps` 폴더 내부 구조 살펴보기

### 🧗🏻‍♀️ allclimb-web

#### ⛱️ 설명

* React로 구성된 올클 웹뷰 FE 서비스

#### ⛱️ 구성
* Language : **Typescript**
* Framework : **React**
* Build Tool : **Vite**
* State Management : **Zustand**
* Query : **Tanstack-query**


#### ⛱️ 폴더구조

```
📦 src
 ┣ 📂 apis         📍(api 호출 및 데이터 처리)
 ┣ 📂 assets       📍
 ┣ 📂 components   📍(공통 컴포넌트 정의)
 ┣ 📂 hooks        📍(재사용 가능한 hooks 정의)
 ┣ 📂 models       📍(type 정의)
 ┣ 📂 pages        📍(각 도메인 별 페이지 정의)
 ┣ 📂 providers    📍(기본 provider component)
 ┣ 📂 resources    📍(공통 폰트 및 이미지 저장)
 ┣ 📂 router       📍(페이지 router 정의)
 ┣ 📂 store        📍(상태 관리)
 ┣ 📂 styles       📍(기본 스타일 정의)
 ┣ 📂 utils
 ┣ 📜 App.tsx
 ┣ 📜 global.d.tsx
 ┣ 📜 main.tsx
 ┗ 📜 vite.env.d.ts

```

#### ⛱️ 로컬 실행

``` shell
$ cd apps/allclimb-web
$ yarn dev
```


***


### 🧗🏻‍♀️ AllClimbApp

#### ⛱️ 설명

* React Native 

#### ⛱️ 구성
* Framework : **React Native**

#### ⛱️ 프로젝트 로컬환경 세팅

``` php
⚠️ React Native CLI 사용해서 세팅을 진행했습니다.

-> 다양한 라이브러리 사용, 네이티브 파일 컨트롤, 네이티브 모듈 사용이 가능하다는 장점이 있다. 하지만 개발 초기 단계에서 셋팅해줘야 할 것들이 많다는 단점이 있습니다.

```

* Node.js, Homebrew, Watchman 설치하기
* React Native CLI 설치
* Xcode 설치
* Cocoapods 설치


[로컬세팅](https://velog.io/@chloedev/React-Native-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0Mac)

위 링크 참고해서 세팅하시면 됩니다!


웹뷰로 React Navite에서 올클 서비스를 사용 할 수 있도록 연결할 예정입니다.😇


***


## 모노레포 로컬환경 세팅

``` shell
$ git clone https://github.com/o-oruda/allclimb-orange.git
$ yarn
```

#### ⛱️ allclimb-web 실행

``` shell
$ cd apps/allclimb-web
$ yarn dev
```


혹시 문제가 있으면 알려주세요! 