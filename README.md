# jasoseo-review

자기소개서를 평가하고, **본인 경험을 지키면서** 문제 문장만 고치는 Claude Code 스킬입니다. 없는 사실은 지어내지 않고 되묻습니다.

## 설치

Claude Code에서:

```
/plugin marketplace add Kimmins1k/Document-Review
/plugin install jasoseo-review@document-review
```

또는 `skills/jasoseo-review` 폴더를 `~/.claude/skills/`에 복사합니다.

## 사용

"자소서 봐줘"라고 하거나 슬래시 명령을 씁니다. 플러그인 설치는 `/jasoseo-review:jasoseo-review`, 폴더 복사 설치는 `/jasoseo-review`입니다.

자소서, 문항, 글자 수 제한, 지원 회사, 직무를 알려 주세요. 채용공고가 있으면 함께 붙여 넣으세요.

진행 순서: 기업 분석(3C, SWOT) → 평가 → 질문 → 수정안 → 선택 반영 → 제출 전 점검 → 경험 노트 저장

## 개인정보

- 자소서 전문은 파일로 저장하지 않습니다.
- 경험 노트는 동의할 때만 `~/.jasoseo/experiences.md`에 저장합니다. 암호화하지 않으니 공용 PC에서는 저장하지 마세요.
- 기업 분석 검색어에는 회사 정보만 넣도록 지시되어 있습니다.
- 입력한 내용은 Claude 사용 약관에 따라 처리됩니다.

claude.ai 웹·앱 채팅에서의 설치는 확인하지 않았습니다.
