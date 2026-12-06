# agent-plugins

개인용 Claude Code 플러그인 모음입니다.

## 플러그인

| 플러그인 | 내용 |
|---|---|
| `setup-advisor` | 작업 중 CLAUDE.md, rule, skill, hook에 넣을 만한 것을 찾아 범위(내 PC 전체 / 프로젝트 공유 / 프로젝트 개인)를 나눠 추천하고, 확인받은 뒤 적용 |

## 설치

```sh
claude plugin marketplace add seongbeenkim/agent-plugins
claude plugin install setup-advisor@seongbeen-plugins
```

업데이트:

```sh
claude plugin marketplace update seongbeen-plugins
```

## 선택: 더 적극적으로 추천하게 하기

스킬은 설명만 보고도 상황에 맞으면 불러집니다. 더 자주 추천받고 싶으면 `~/.claude/CLAUDE.md`에 다음을 추가합니다.

```markdown
## Claude 설정 추천
- 작업 중 Claude 설정에 넣을 만한 것이 보이면 `setup-advisor:advisor` 스킬 절차대로 추천한다.
- 추천할 때는 범위를 나눠 보여 준다: 내 PC 전체(`~/.claude/`) / 프로젝트 공유(커밋됨) / 프로젝트 개인(커밋 안 함).
- 파일은 사용자가 확인한 뒤에만 쓴다.
```
