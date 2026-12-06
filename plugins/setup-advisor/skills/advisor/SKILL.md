---
name: advisor
description: Recommend where to record Claude Code setup (CLAUDE.md, CLAUDE.local.md, rules, skills, hooks, settings) with user-global vs project-shared vs project-personal scope, then apply after the user confirms. Use when a repeated correction, an undocumented command/decision/gotcha, a recurring procedure, or a must-always rule appears, or when the user asks to set up or audit Claude configuration.
---

# Claude 설정 추천

공식 문서를 기준으로 한다. 기억이 불확실하면 먼저 확인한다.
- 색인: https://code.claude.com/docs/llms.txt
- 메모리·규칙: https://code.claude.com/docs/en/memory
- 모범 사례: https://code.claude.com/docs/en/best-practices
- 스킬: https://code.claude.com/docs/en/skills
- 훅: https://code.claude.com/docs/en/hooks-guide

## 1. 넣을 만한지 판단
- 넣는다: 코드만 보고는 알 수 없는 것.
  - 빌드·테스트·린트 명령, 단일 테스트 실행법
  - 헷갈리는 코드 위치나 따라 하면 안 되는 옛 패턴
  - 저장소에 없는 결정
  - 두 번 이상 교정받은 내용
- 넣지 않는다:
  - 코드나 git 기록에서 바로 알 수 있는 것
  - 이번 대화에만 필요한 것
  - 비밀값(토큰, 비밀번호, .env 내용)

## 2. 형태 고르기
| 내용 | 형태 |
|---|---|
| 모든 세션에 필요한 짧은 사실·규칙 | CLAUDE.md (파일당 200줄 미만 유지) |
| 특정 경로·파일 종류에만 해당하는 규칙 | rule + `paths:` 프런트매터 |
| 여러 단계 절차, 가끔 필요한 지식 | skill (`SKILL.md`, 부작용 있는 절차는 `disable-model-invocation: true`) |
| 예외 없이 항상/절대 지켜야 하는 것 | hook 또는 permission deny 규칙 (settings.json) |
| 사용자 선호, 교정, 코드로 알 수 없는 맥락 | 자동 메모리 (Claude가 직접 기록. 확인 불필요) |

## 3. 범위 고르기
| 범위 | 위치 | 기준 |
|---|---|---|
| 내 PC 전체 | `~/.claude/CLAUDE.md`, `~/.claude/rules/`, `~/.claude/skills/`, `~/.claude/settings.json` | 어느 프로젝트에서나 통하는 개인 습관·선호·도구 |
| 프로젝트 공유 (커밋됨) | `CLAUDE.md` 또는 `.claude/CLAUDE.md`, `.claude/rules/`, `.claude/skills/`, `.claude/settings.json` | 이 저장소의 누구에게나 맞는 명령·규칙·절차 |
| 프로젝트 개인 (커밋 안 함) | `CLAUDE.local.md` (`.gitignore`에 추가), `.claude/settings.local.json` | 나에게만 해당하는 이 프로젝트 메모·권한 |

- 회사·팀 저장소에서는 공유 범위에 개인 선호를 넣지 않는다.
- 공유 파일 변경은 팀에 영향을 준다고 따로 알린다.
- 전체 범위 규칙과 프로젝트 규칙이 서로 충돌하지 않게 한다. 충돌하면 Claude가 아무쪽이나 따를 수 있다.
- 이미 비슷한 내용이 있으면 새로 만들지 말고 그 파일을 고친다.

## 4. 추천 형식
대화에 짧게 제시하고 확인을 받는다.
- 무엇을: 넣을 문장이나 파일 내용 초안
- 어디에: 정확한 경로와 범위 (전체 / 공유 / 개인)
- 왜: 1줄 근거 (예: 두 번째 교정, 문서 권장)

사용자가 확인하면 그 파일을 수정해 달라는 명시적 요청으로 보고 적용한다. 적용한 뒤에는 바꾼 경로를 알려 준다. 거절된 추천은 같은 대화에서 다시 하지 않는다.

## 5. 점검
- 설정이 길어지거나 오래되면 `/doctor prompt-audit`을 권한다. 이 명령은 오래된 지침, 없는 파일을 가리키는 지침, 서로 충돌하는 지침을 찾아 준다.
- `/context all`로 실제로 불러온 설정을 확인할 수 있다고 안내한다.
