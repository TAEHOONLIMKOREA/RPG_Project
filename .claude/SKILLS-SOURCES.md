# 설치된 외부 스킬 출처

2026-12-25 설치. 기준 영상: "26년 전세계에서 가장 많이 쓰인 클로드 스킬 TOP 10 결산 총정리" (AI 비밀무기, https://youtu.be/ZmY8sloopsQ)

모든 스킬은 `.claude/skills/` 아래에 파일 복사로만 설치했습니다. 플러그인, 훅, 전역 설정은 건드리지 않았습니다.
각 저장소의 라이선스 원문은 `.claude/skills-licenses/`에 있습니다.

| 순위 | 이름 | 설치된 스킬 폴더 | 저장소 | 버전(커밋) | 라이선스 |
|---|---|---|---|---|---|
| 1 | 그릴미 (꺼 둠) | `grill-me`, `grilling` | mattpocock/skills | 688f28b1fffc | MIT |
| 2 | 슈퍼파워즈 | `verification-before-completion`, `systematic-debugging`, `dispatching-parallel-agents` | obra/superpowers | 522986dabe61 | MIT |
| 3 | 포니테일 | `ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`, `ponytail-review`, `ponytail-task-to-pr` | DietrichGebert/ponytail | c01848810e99 | MIT |
| 4 | 테이스트 스킬 | `design-taste-frontend`, `taste-copywriting` | Leonxlnx/taste-skill | v2.6.0 경량 패키지 / bada7b70eb0c | MIT |
| 5 | 케이브맨 | `caveman`, `ultracave`, `megacave`, `caveman-help`, `caveman-commit`, `caveman-review`, `caveman-compress` | JuliusBrussee/caveman | 95227c7c981a | Apache-2.0 |
| 6 | 하이퍼프레임 | `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `style-sampling` | heygen-com/hyperframes | 3deabdbf5b1e | Apache-2.0 |
| 7 | 휴머나이저 | `humanizer` | blader/humanizer | 772ddef05eac | MIT |
| 8 | 마케팅 스킬 | 아래 53개 | coreyhaines31/marketingskills | 52e78c716af7 | MIT |
| 9 | 하이핏 | `hypit` | hypit-ai/hypit | 11ddf34c5a5f | Apache-2.0 변형(조건부) |
| 10 | 클로드 비디오 | `watch` | bradautomates/claude-video | 03ceb42f7fa2 | MIT |

테이스트 스킬 경량 패키지: `design-taste-frontend-2.6.0.zip`, SHA-256 `9b7262eb51a2d6c08e924ccf037743f3dc72870dd9405ddf4d73c56a29e67c02` (릴리스의 SHA256SUMS.txt와 일치).

## 마케팅 스킬 53개 폴더

`ab-testing` `ad-creative` `ads` `ai-seo` `analytics` `aso` `attribution` `churn-prevention` `co-marketing` `cold-email` `community-marketing` `competitor-profiling` `competitors` `content-strategy` `conversion-tracking` `copy-editing` `copywriting` `cro` `customer-research` `directory-submissions` `emails` `events` `free-tools` `image` `influencer-marketing` `launch` `lead-magnets` `link-building` `marketing-council` `marketing-ideas` `marketing-loops` `marketing-plan` `marketing-psychology` `offers` `onboarding` `paywalls` `popups` `pricing` `product-marketing` `programmatic-seo` `prospecting` `public-relations` `referrals` `reverse-engineer-marketing` `revops` `sales-enablement` `schema` `seo-audit` `signup` `site-architecture` `sms` `social` `video`

## 일부러 설치하지 않은 것

- **훅과 플러그인**: superpowers, caveman, ponytail, claude-video 플러그인은 세션이나 프롬프트마다 자동 실행되는 훅을 포함합니다. 스킬 본체만 넣었으므로 자동 상시 적용은 되지 않고, `/caveman`처럼 불러서 씁니다. 포니테일만 아래 "설치 후 바꾼 것"의 방법으로 상시 적용했습니다.
- **superpowers 나머지 12개**: 영상에서 권한 3개만 설치했습니다. (brainstorming, writing-plans, executing-plans, test-driven-development, subagent-driven-development, requesting-code-review, receiving-code-review, using-git-worktrees, finishing-a-development-branch, writing-skills, using-superpowers, diagnosing-superpowers)
- **caveman의 프록시, CLI, Caveman Cloud 관련 스킬**과 훅이 필요한 `caveman-stats`, `cavecrew`.
- **hyperframes 선택 스킬**: `slideshow`, `remotion-to-hyperframes`, `figma`, `agent-wrapped`.
- **mattpocock/skills의 나머지 스킬**: 영상에 나온 그릴미만 설치했습니다.
- **marketingskills의 `tools/` 폴더**: 외부 서비스 연동 안내와 CLI. 일부 스킬 안의 `../../tools/...` 상대 링크는 열리지 않습니다.

## 설치 후 바꾼 것 (2026-12-25)

- **그릴미 끔**: 폴더는 `.claude/skills/`에 그대로 두고, `.claude/settings.local.json`의 `skillOverrides`에서 `grill-me`와 `grilling`을 `"off"`로 꺼 두었습니다. 다시 켜려면 그 두 줄을 지우거나 `"on"`으로 바꿉니다.
- **직접 만든 스킬 추가**: `commit` (변경을 태스크별로 나눠 커밋). 외부 출처가 없는 자체 제작 스킬이라 위 표에 없습니다. `.claude/skills`를 통째로 지우면 함께 지워집니다.
- **포니테일 상시 적용**: 프로젝트 루트의 `CLAUDE.md`가 `.claude/skills/ponytail/SKILL.md`를 매 세션 불러옵니다. 훅은 쓰지 않습니다. 끄려면 `CLAUDE.md`의 "포니테일 상시 적용" 절을 지웁니다.

## 실행에 필요한 외부 프로그램

| 스킬 | 필요한 것 |
|---|---|
| `watch` | Python 3.10 이상, ffmpeg, yt-dlp |
| `hyperframes` 계열 | Node.js, ffmpeg |
| `design-taste-frontend` | Node.js 22 이상, Chrome |
| `hypit` | hypit 실행 파일(첫 사용 때 안내), ffmpeg, 영상 생성 모델을 쓰면 해당 서비스 계정과 비용 |

## 제거와 업데이트

- 제거: `.claude/skills/` 아래 해당 폴더를 지우면 됩니다. 전부 되돌리려면 `.claude/skills`, `.claude/skills-licenses`, `.claude/settings.local.json`, 루트의 `CLAUDE.md`, 이 파일을 지웁니다.
- 지우지 않고 끄기: `.claude/settings.local.json`의 `skillOverrides`에 `"스킬이름": "off"`를 넣습니다. 지우거나 `"on"`으로 바꾸면 다시 켜집니다. Claude Code의 `/skills` 메뉴가 같은 파일을 고칩니다. 바꾼 내용은 새 대화부터 적용됩니다.
- 업데이트: 자동으로 되지 않습니다. 위 저장소에서 새 버전을 받아 폴더를 교체합니다.

## 참고

- hypit 라이선스는 다른 사람에게 호스팅 서비스로 제공하거나 유료로 재배포하는 것을 제한합니다. 본인 작업에 쓰는 것은 허용됩니다.
- 마케팅 스킬에는 제작자가 공개한 제휴 도구(Verified Partners) 추천이 함께 들어 있습니다.
