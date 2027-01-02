# AI 개발 환경 운영

## 개발 작업 흐름

[AGENTS.md](../AGENTS.md)는 공통 가드레일과 스킬·문서 선택 기준이다. 이 문서는 개발 환경과 검증 자동화 변경 시 참조한다.

Superpowers의 작은 작업 계획, 테스트 우선, 실패 원인 분석, 독립 리뷰, 완료 전 검증을 참고했으며 외부 패키지를 설치하지 않고 역할별 프로젝트 전용 스킬 8개로 구성했다. 설계·검증은 작업 위험에 비례해 수행하고 멀티 에이전트·워크트리 자동화는 필요성이 확인될 때 도입한다.

## 검증과 기록

- 이 저장소의 Gradle 테스트가 기본 검증이다. 중요 도메인은 단위·통합·동시성 테스트를 추가한다.
- 이슈·PR은 moour-issue와 [moour-pr](../.agents/skills/moour-pr/SKILL.md)를 따른다. PR 본문은 변경 사항·변경 이유·검증 결과 중심으로 작성하고, 상세 로그와 성과 측정은 원본 근거와 [ai-evaluation.md](ai-evaluation.md)에 따라 분리하여 기록한다.
- main은 PR 필수, 강제 푸시·삭제 금지, GitHub Actions의 `backend` 검사 필수로 설정되어 있다. 우회 권한은 없으며 개발자가 최종 리뷰·머지한다.
- CI는 PR 및 main push에서 실행한다. 같은 ref의 이전 실행은 취소하고 새 실행에서 전체 기본 검증을 수행한다. 작업 중 CI 완료를 반복 조회하지 않고 다른 작업을 진행하며 최종 머지 전 실제 결과를 확인한다.
- Gradle 의존성 캐시를 사용하고 `./gradlew build jacocoTestReport`로 빌드·테스트·JaCoCo 보고서를 한 번에 실행한다. Actions Summary에서 테스트 수·라인 커버리지를 확인하고 리포트는 7일 보관한다. 커버리지 기준은 충분한 표본을 확보한 뒤 정한다.
- 자동 머지·자동 배포 및 CI 권한 확대는 적용하지 않는다. 필수 검사 이름을 변경하려면 저장소 설정과 함께 변경해야 한다.

## 참고

- [Superpowers](https://github.com/obra/superpowers) — 개발 단계별 스킬과 검증 흐름
- [OpenAI Harness Engineering](https://openai.com/index/harness-engineering/) — 저장소 기반 맥락 및 검증 환경
- [Anthropic Claude Code Best Practices](https://www.anthropic.com/research/claude-code-best-practices) — 테스트·계획 기반 반복 개발
- [KT 하네스 엔지니어링](https://kode.kt.com/blog/article/15510) — API 규격과 디자인을 기준으로 구현·검증

## 안전장치의 역할

지침은 실제 권한, 브랜치 보호, CI, 비밀정보 탐지 및 운영 권한 제한을 대체하지 않는다. 설정 변경 후 실제 동작을 확인하고, 결과는 PR과 Notion에 기록한다.
