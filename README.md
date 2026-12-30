# claude-skills

pigmalion-studio 팀이 함께 쓰는 Claude Code 스킬 모음이다. 플러그인 `pig` 하나에 담겨 있다.

## 들어 있는 스킬

| 스킬 | 부르는 법 | 하는 일 |
|---|---|---|
| grill | `/pig:grill`, "그릴해줘", "집요하게 물어봐" | 계획, 결정, 아이디어를 라운드 단위로 집요하게 인터뷰해 합의에 이른다. 질문은 선택 카드로 나오고, plan 모드에서는 결정을 plan 파일에 쌓는다. |

## 설치

Claude Code 안에서 두 줄을 차례로 친다.

```
/plugin marketplace add pigmalion-studio/claude-skills
/plugin install pig@pigmalion
```

설치 범위를 묻는 창에서 유저(user)를 고르면 어느 폴더에서나 쓸 수 있다.

터미널에서 하려면 다음과 같다.

```
claude plugin marketplace add pigmalion-studio/claude-skills
claude plugin install pig@pigmalion
```

## 업데이트

```
/plugin marketplace update pigmalion
```

매번 치지 않으려면 `/plugin` 의 Marketplaces 탭에서 `pigmalion` 을 골라 자동 업데이트를 켠다.

## 스킬을 더할 때

`plugins/pig/skills/<이름>/SKILL.md` 를 더하고 위의 표에 한 줄을 적는다. 이 레포는 공개이므로 회사 내부의 정보(운영 절차, 계정, 주소, 키)가 든 스킬은 넣지 않는다.

올리기 전에 형식을 검사한다.

```
claude plugin validate .
```

## 라이선스

MIT
