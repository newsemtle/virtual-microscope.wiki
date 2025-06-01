# Django 구조

[공식 문서](https://docs.djangoproject.com/en/5.2/)

클라이언트에 그려져 사용자와 직접 상호작용하는 부분인 frontend와,
서버 내부에서 작동하며 DB와 직접 소통하는 부분인 backend를
모두 구축할 수 있는 풀 스택 프레임워크이다.

> 사용자 <-> frontend <-> backend <-> DB

Django는 frontend와 backend가 서로 얽혀있는 부분들이 많다.
또한 프론트를 아래에서 설명할 Template 문법을 이용하여 쉽게 만들 수 있지만,
간단한 만큼 확장성과 유연성은 부족한 측면이 있다.

최신 웹개발 트렌드는 프론트와 백을 각자 다른 프레임워크를 사용하여 분리해 개발하는 경우가 많다.
백엔드는 API로 기능하며, 프론트와 이 API로 통신하는 방식으로 서버가 작동한다.

Django를 이용해 모던 웹 프레임워크를 구축하는 경우,
Django를 API 백엔드로만 사용하고, React, Next.js 등의 프론트엔드 특화 프레임워크를 사용하는 경우가 일반적이다.

우리 프로젝트는 Django만 사용하고 있기는 하나,
Django의 템플릿과 Django Rest Framework의 API를 모두 이용하는 방식으로 설계되어 있다.

## 개요

- Model: DB 구축, 관리하는 부분
- View: 사용자의 요청을 처리하는 부분
- Template: View의 데이터를 받아와 사용자에게 보여줄 HTML을 렌더링할 템플릿
- Form: View에서 사용자의 입력을 처리하는 부분. HTML `form` tag의 동작을 담당함
- URL: 기본 view를 url 과 매칭
- Django Rest Framework: API 구축
- Channels: asgi를 통한 비동기 socket 통신

## Model

django의 핵심 기능인 ORM을 가능하게 하는 기초 개념으로,
클래스 형태의 객체를 만들고 클래스 내부에 필드를 정의하여 데이터를 관리한다.
다른 클래스와 OneToOne, ForeignKey, ManyToMany 필드를 이용하여 연결을 생성할 수 있다.

예를 들어, 클래스를 만들고 이를 통해 객체를 생성하듯,
django에서는 계정 모델을 만들고 이를 통해 객체를 만들어 각각의 계정 데이터를 만든다.

모델 또한 기본적으로 클래스이므로 기본적인 구조와 사용법은 동일하다.  
필드와 메소드를 정의하고, 각 객체에서 필드와 메소드에 접근하는 방식은 동일하다.
차이점은 db에 접근하는 인터페이스의 역할을 한다는 점에서 생기는데,
필드 정의 방식, 기본 메소드, 객체를 생성하는 방식, 다른 모델과의 연결, 쿼리 등이 있다.

### 필드 타입

- Integer
- String
    - Char
    - Text
- Boolean
- File
    - Image
    - File 

### 기본 메소드

- save
- delete
- clean

### 객체 생성, 삭제, 변경

- 클래스 변수로 지정된 `objects`는 `Manager` 모델을 가리키며, 이 매니저를 통해 객체를 관리한다. 

### 관계 필드, 쿼리

[[Django ORM|Django-ORM]]

### DB와 소통 방식

## View

## Template

## Form

## URL

## Django Rest Framework

## Channels