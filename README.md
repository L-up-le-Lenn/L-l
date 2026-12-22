# Lěl le Lěnn

섬 언어 변환기입니다. 에라뉴어 입력형을 통속어와 전례어의 표기·발음·한글 표기로 바꾸고, 단어장과 단어 생성을 함께 제공합니다. 화면과 단어장·생성·저장 코드는 [Lie-l-Eclea/Levele](https://github.com/Lie-l-Eclea/Levele) 1.38.1을 바탕으로 합니다. 설정은 [섬 언어와 용언](https://github.com/Lie-l-Eclea/lie/blob/main/Language/Island.md)에 있습니다.

- `index.html`: 사이트 전체. 기본 규칙은 스크립트 앞부분의 `DEFAULTS`에 있습니다.
- `words.json`: 단어장. 단어마다 `head` 원형, `mean` 뜻, `input` 변환기 입력, `note` 메모, `tags` 태그, `con` 개념 번호, `n` 순서, `id`를 적습니다. 개념 번호는 Levele의 `data/meanings.tsv`를 따릅니다.
- `needs.json`: 아직 단어가 없는 뜻의 목록.

사이트의 단어장 탭에 토큰을 넣으면 두 JSON 파일에 자동 저장합니다. 토큰은 그 브라우저에만 보관됩니다.

## 변환 순서

1. 비음형 생성과 문법 표지 축약
2. 공통 동화 (자음군의 s)
3. 통속어: 음운 → 표기, 발음
4. 전례어: 음운 → 표기, 음절과 강세 → 독송

규칙은 사이트의 "규칙 편집"에서 고쳐 볼 수 있고, 고친 규칙은 그 브라우저에만 저장됩니다.
