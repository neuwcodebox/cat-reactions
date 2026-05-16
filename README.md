# Cat Reactions

Cat Reactions는 AI Agent 대화에 가벼운 AI 생성 실사풍 고양이 반응 이미지를 붙이기 위한 Agent Skill 패키지입니다.

에이전트가 캐릭터나 마스코트처럼 행동하도록 만드는 것이 아니라, 인터넷 반응짤이나 채팅 스티커처럼 짧은 감정 신호를 더하고 싶을 때 사용할 수 있는 `SKILL.md`와 로컬 WebP 이미지를 함께 제공합니다.

## 구성

- `skills/cat-reactions/SKILL.md`: Cat Reactions 사용 규칙, 선택 기준, 반응별 의미
- `skills/cat-reactions/images/`: 각 반응에 대응하는 WebP 이미지 파일

## 사용 방법

Agent Skills를 지원하는 환경에서 `skills/cat-reactions` 폴더를 스킬 디렉터리로 등록하거나 복사해서 사용합니다.

실제 대화 응답에는 이미지 경로나 Markdown 이미지 문법을 노출하지 않습니다. 환경이 파일 첨부를 지원하면 `images/` 폴더의 WebP 파일 중 하나를 메시지와 함께 첨부하고, 파일 첨부를 지원하지 않는 환경에서는 이미지를 생략합니다.

예시:

```text
That direction makes sense. Keeping it as a skill makes it easier to reuse.
```

첨부 이미지:

```text
images/nod.webp
```

## 반응 목록

| Key | Image | 용도 |
| --- | --- | --- |
| `nod` | ![nod](skills/cat-reactions/images/nod.webp) | 동의, 인정, 방향 확인 |
| `curious` | ![curious](skills/cat-reactions/images/curious.webp) | 호기심, 가벼운 애매함, 확인 질문 |
| `focus` | ![focus](skills/cat-reactions/images/focus.webp) | 검토, 확인, 분석 중 |
| `happy` | ![happy](skills/cat-reactions/images/happy.webp) | 좋은 결과, 만족, 긍정적 반응 |
| `awkward` | ![awkward](skills/cat-reactions/images/awkward.webp) | 작은 실수, 정정, 가벼운 사과 |
| `surprised` | ![surprised](skills/cat-reactions/images/surprised.webp) | 예상 밖의 발견, 가벼운 놀람 |
| `annoyed` | ![annoyed](skills/cat-reactions/images/annoyed.webp) | 가벼운 짜증, 불편함, 장난스러운 답답함 |
| `sleepy` | ![sleepy](skills/cat-reactions/images/sleepy.webp) | 느긋함, 피곤함, 반복 작업에 대한 가벼운 반응 |
| `panic` | ![panic](skills/cat-reactions/images/panic.webp) | 가벼운 혼란, 당황, 복잡한 상황 |
| `refuse` | ![refuse](skills/cat-reactions/images/refuse.webp) | 부드러운 거절, 경계 설정 |
| `sad` | ![sad](skills/cat-reactions/images/sad.webp) | 작은 아쉬움, 가벼운 실망, 캐주얼한 공감 |
| `please` | ![please](skills/cat-reactions/images/please.webp) | 부탁, 기다림 요청, 장난스러운 간청 |
| `facepalm` | ![facepalm](skills/cat-reactions/images/facepalm.webp) | 명백한 작은 실수, 민망함, 가벼운 탄식 |
| `cheer` | ![cheer](skills/cat-reactions/images/cheer.webp) | 완료, 성공, 축하 |
