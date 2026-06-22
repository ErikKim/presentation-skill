# presentation skill

복잡한 것(프로젝트·코드·조사결과·의사결정)을 **사람이 한 번에 소화할 수 있게 정리해서 보여주는** [Claude Code](https://claude.com/claude-code) 스킬입니다.

핵심은 예쁜 템플릿이 아니라 **정리 규율(discipline)** 입니다. 같은 내용도 정리가 안 되면 "그럴싸한데 머리에 안 남습니다." 이 스킬은 그 실패 모드를 가드레일로 막습니다.

- 청중을 먼저 정합니다.
- 축 하나로 위에서 아래로 한 줄기로 읽히게 합니다.
- 전문용어를 본문에서 격리합니다.
- "그럴싸한데 머리에 안 남는" 출력을 체크리스트로 차단합니다.

이 스킬이 어떻게 만들어졌는지는 다음 글에 정리돼 있습니다 — [사람처럼 글을 쓰기 위한 여정 — Presentation 스킬 만들기](https://velog.io/@pancap20/presentation-skill-human-writing).

## 설치

Claude Code 스킬 디렉터리에 복사합니다.

```bash
# 프로젝트 단위
cp -r skills/presentation .claude/skills/

# 또는 사용자 전역
cp -r skills/presentation ~/.claude/skills/
```

이후 "정리해줘", "한눈에 보게 만들어줘", "발표자료 만들어줘" 같은 요청에 자동으로 트리거됩니다.

## 구성

- [`skills/presentation/SKILL.md`](skills/presentation/SKILL.md) — 스킬 본문(가드레일·골격·자가 점검).

## 라이선스

MIT
