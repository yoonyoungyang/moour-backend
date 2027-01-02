# Moour Backend

모아워(moour)는 개인과 팀의 계획 및 집중 시간을 관리하고 함께 집중하는 서비스입니다.

이 저장소는 백엔드 API를 관리합니다. 현재는 기본 개발 환경만 구성되어 있습니다.

## 기술 스택

- Java 25 LTS (Temurin)
- Spring Boot 4.2.1
- Gradle 9.9.4 (Wrapper)

Java 25의 Gradle 실행은 9.1 이상에서 공식 지원된다. 9.9.4는 보안 패치가 반영된 버전이며 Spring Boot 4.2.1의 공식 지원 범위에 해당한다.

## 실행 방법

```bash
./gradlew bootRun
```

## 검증

```bash
./gradlew build
```

## 개발 방식

이슈 → 작업 브랜치 → PR → 개발자 리뷰 및 머지

- [Frontend 저장소](https://github.com/yoonyoungyang/moour-frontend)
