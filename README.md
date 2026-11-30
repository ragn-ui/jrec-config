# jrec-config

REC 앱이 실행할 때 읽는 원격 설정입니다.

- 주소: https://ragn-ui.github.io/jrec-config/config.json
- 모델 이름, 무료 한도, 공지, 환각 문구 필터를 앱 업데이트 없이 바꿉니다.
- 무료 모델만 넣습니다. 앱은 값이 이상하면 무시하고 이전 값이나 내장 기본값을 씁니다.
- `watch/`: 주 1회 Groq·Gemini 한도·요금 안내 페이지를 확인해, 바뀌면 Issue를 엽니다(.github/workflows/policy-watch.yml).

- 설정 항목 설명: [GUIDE.md](GUIDE.md)
