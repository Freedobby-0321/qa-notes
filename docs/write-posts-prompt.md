# 새 글 초안 만들기 지시문

어떤 AI 도구에도 그대로 붙여 넣거나, 그 도구의 예약 작업에 등록해 씁니다. 규칙 자체는 `AGENTS.md`에 있습니다.

## 저장소를 읽고 명령을 실행할 수 있는 도구 (Codex, Cursor, Gemini CLI, Claude Code 등)

```
QA 실무노트 저장소에 새 글 초안 7개를 만들어 줘. AGENTS.md와 README.md의 규칙을 따른다.
1. 작업 브랜치를 origin/main 최신으로 맞춘다. main에서 직접 작업하지 않는다.
2. content/posts의 모든 글과 content/history.json을 전부 읽고, 주제·설명·예시가 겹치지 않게 한다.
3. 번호는 마지막 번호 다음부터, 공개일은 history.json의 가장 늦은 공개일 다음 날부터 하루 1개씩 정한다. topicId와 제목은 새 값이다.
4. 형식은 schema/post.schema.json을 따르고, 모두 "draft": true로 만든다.
5. 가상 예시만 쓰고, 숫자나 계산이 있으면 tests/facts.test.ts에 확인을 추가한다.
6. content/history.json에 active로 추가한다.
7. npm run validate와 npm test를 통과시킨다.
8. 변경한 파일만 커밋한다. push는 나에게 확인받고 작업 브랜치에만 한다. PR 생성과 병합은 하지 않는다.
9. 번호·제목·공개일·topicId와 브랜치 이름을 알려 준다.
```

## 저장소에 접근하지 못하는 채팅형 AI (웹 채팅)

1. 아래를 함께 붙여 넣습니다: `AGENTS.md`, `schema/post.schema.json`, `content/history.json`, `content/posts/`의 모든 글.
2. 이렇게 요청합니다: "규칙과 형식을 지켜 새 글 7개를 JSON 파일 하나씩으로 써 줘. draft는 true로 하고, history.json에 추가할 줄도 함께 줘."
3. 받은 내용을 `content/posts/번호.json`(세 자리, 예: `044.json`)과 `content/history.json`에 저장합니다.
4. `npm run validate`와 `npm test`를 직접 실행하고, 실패하면 오류 메시지를 다시 붙여 넣어 고치게 합니다.

## 주의

- 두 도구를 동시에 돌리지 않습니다. 번호와 공개일이 겹칩니다.
- 검사는 형식, 유사도, 등록된 계산만 확인합니다. 설명이 맞는지는 사람이 검토한 뒤에 `draft: false`로 바꿉니다.
