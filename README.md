# 김선범 #32230716
나의 스마트 옷장 (My Smart Closet)
AI 코디 추천 및 가상 피팅 시뮬레이션을 지원하는 옷장 관리 콘솔 애플리케이션 (Java Prototype)

1. 프로젝트 개요 (Overview)
본 프로젝트는 사용자가 소장한 의류 데이터를 객체지향적으로 관리하고, 등록된 옷을 기반으로 최적의 상/하의 매칭과 브랜드를 추천해 주는 자바(Java) 기반 콘솔 프로그램입니다.
추후 모바일 환경(Flutter + Python AI 서버)으로 확장하기 위한 사전 프로토타입 성격을 가지며, 실제 AI API 연동을 대비하여 데이터 관리 로직과 AI 추천/분석 로직(Mocking)을 완벽히 분리하여 설계하는 것을 목표로 합니다.

2. 주요 기능 (Key Features)
의류 데이터 관리 (CRUD)

상의, 하의, 아우터 등 종류별 옷 등록 및 조회

각 의류의 속성(브랜드, 색상, 사이즈, 스타일 핏) 상세 저장

AI 스타일리스트 : 양방향 코디 & 브랜드 추천 (Mocking)

하의 추천: 상의를 선택하면 그에 맞는 하의 카테고리 및 타겟 브랜드 추천

상의 추천: 하의(예: 와이드 데님, 카고 팬츠)를 먼저 선택하면, 핏과 톤을 매칭하여 최적의 상의(예: 오버핏 후드, 스트라이프 셔츠)와 브랜드 추천

AI 가상 피팅 시뮬레이션 (Text-based)

사용자의 체형 정보(키, 몸무게)와 선택한 옷의 핏 데이터를 조합

"기장은 골반을 살짝 덮으며, 품은 세미 오버핏으로 연출될 것으로 예상됩니다"와 같은 착용감 분석 결과를 텍스트로 시뮬레이션하여 제공

3. 핵심 클래스 설계 (System Architecture)
본 프로젝트는 향후 외부 서버 통신을 고려하여, 데이터를 저장하는 부분과 분석을 담당하는 엔진(Engine) 클래스를 철저히 분리합니다.

User: 사용자의 신체 정보(키, 몸무게)를 담는 데이터 객체

Clothing: 옷의 고유 정보(카테고리, 브랜드, 사이즈, 색상, 핏)를 캡슐화한 데이터 객체

WardrobeManager: 배열(또는 ArrayList)을 활용해 Clothing 객체들을 저장, 추가, 검색하는 관리자 클래스

AIEngine (핵심 분석 모듈):

recommendBottom(Clothing top): 상의 객체를 입력받아 최적의 하의/브랜드 문자열 반환

recommendTop(Clothing bottom): 하의 객체를 입력받아 핏과 색상 밸런스를 고려한 상의/브랜드 문자열 반환

simulateFitting(User user, Clothing clothes): 유저 체형과 옷의 사이즈를 계산하여 텍스트 형태의 피팅 예측 결과 반환

Main: 사용자에게 콘솔 메뉴를 렌더링하고 입력을 처리하는 실행 클래스

4. 사용 기술 및 도구 (Tech Stack)
Language: Java (JDK 17 이상 권장)

Version Control & Docs: GitHub (Git, README.md, Issues/Projects를 활용한 일정 관리)

IDE: IntelliJ IDEA (또는 Eclipse)

5. 개발 및 테스트 일정 (Milestones)
Phase 1 (설계 및 세팅): 요구사항 명세, GitHub 저장소 생성 및 README 작성, 기본 클래스 틀(Skeleton Code) 작성

Phase 2 (데이터 계층 구현): Clothing, User 객체 생성 및 WardrobeManager를 통한 의류 등록/조회 기능 구현

Phase 3 (비즈니스 로직 구현): AIEngine 클래스의 양방향 추천 알고리즘(recommendBottom, recommendTop) 및 텍스트 피팅 시뮬레이션 모킹 구현

Phase 4 (통합 테스트): Main 메뉴와 각 클래스 연동, 잘못된 사용자 입력에 대한 예외 처리(Exception Handling), 최종 코드 리팩토링 및 시연 준비xception Handling), 최종 코드 리팩토링 및 시연 준비
