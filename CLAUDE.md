# 프로젝트 지침

## 포니테일 상시 적용

이 프로젝트의 모든 코딩 작업(작성, 수정, 리팩터링, 리뷰, 의존성 선택)에는 아래에 불러온 ponytail 규칙을 처음부터 `full` 레벨로 적용한다. 사용자가 `/ponytail`로 켜지 않아도 된다.

- 사용자가 "stop ponytail" 또는 "normal mode"라고 하면 그 세션에서는 끈다.
- 사용자가 `/ponytail lite|full|ultra`로 레벨을 바꾸면 그 레벨을 따른다.
- 아래 규칙 본문이 보이지 않으면 코딩 작업을 시작하기 전에 `ponytail` 스킬을 먼저 호출한다.

@.claude/skills/ponytail/SKILL.md
