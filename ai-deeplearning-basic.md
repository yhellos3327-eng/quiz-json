# Quiz JSON API

인공지능 기초 개념에 대한 OX 퀴즈 데이터셋. 총 100문항으로 구성되어 있으며, 각 문항은 고유 ID, 질문, 정답, 해설로 이루어져 있다.

## 파일 정보

- 파일명: `quiz.json`
- 인코딩: UTF-8
- 형식: JSON 배열
- 문항 수: 100개

## 데이터 구조

각 문항은 다음과 같은 객체 형태로 구성된다.

```json
{
  "id": 1,
  "question": "RNN 모델은 텍스트 분석 및 시계열 데이터 처리에 적용 가능하다.",
  "answer": 1,
  "comment": "RNN은 데이터의 순차적 정보를 처리하는 데 특화되어 있어 텍스트와 시계열 분석에 적합합니다."
}
```

### 필드 설명

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Number | 문항 고유 번호 (1 ~ 100) |
| `question` | String | 퀴즈 질문 (OX 판단 대상 문장) |
| `answer` | Number | 정답 (1: O / 맞음, 0: X / 틀림) |
| `comment` | String | 정답에 대한 해설 |

### answer 값 규칙

- `1`: 문장의 내용이 **옳음** (정답이 O)
- `0`: 문장의 내용이 **틀림** (정답이 X)

## 주제 분포

문항은 다음과 같은 인공지능 주요 주제로 구성되어 있다.

- 인공지능 기초 개념 (강한/약한 AI, 튜링 테스트, AI의 역사 등)
- 기호주의 vs 연결주의 AI
- 전문가 시스템과 지식공학
- 머신러닝 (지도/비지도/강화 학습, 과적합, 정규화 등)
- 딥러닝 기초 (퍼셉트론, MLP, 역전파, 경사 하강법 등)
- CNN (합성곱, 풀링, 패딩, 스트라이드, 주요 모델들)
- RNN / LSTM (은닉 상태, 장기 의존성, 입출력 구조)
- 자연어 처리 (NLP, NLU, NLG, 토큰화, 워드 임베딩, 트랜스포머)
- 데이터 마이닝 (연관 규칙, 장바구니 분석, 클러스터링)
- 지능형 에이전트

## 사용 예시

### 바닐라 JS로 JSON 불러오기

```javascript
// fetch로 퀴즈 데이터 로드
fetch('./quiz.json')
  .then(res => res.json())
  .then(quizzes => {
    console.log(`총 ${quizzes.length}개 문항 로드 완료`);

    // 랜덤 문제 하나 출제
    const randomQuiz = quizzes[Math.floor(Math.random() * quizzes.length)];
    console.log(randomQuiz.question);
  })
  .catch(err => console.error('로드 실패:', err));
```

### 정답 체크 로직

```javascript
function checkAnswer(quiz, userInput) {
  // userInput: 1 (O) 또는 0 (X)
  const isCorrect = quiz.answer === userInput;
  return {
    correct: isCorrect,
    explanation: quiz.comment
  };
}
```

### ID로 문항 조회

```javascript
function findQuizById(quizzes, id) {
  return quizzes.find(q => q.id === id);
}
```

### 특정 개수만큼 랜덤 출제

```javascript
function pickRandomQuizzes(quizzes, count) {
  const shuffled = [...quizzes].sort(() => Math.random() - 0.5);
  return shuffled.slice(0, count);
}
```

## 정답 분포

- O(1) 정답 문항: 76개
- X(0) 정답 문항: 24개

## 주의사항

- `id`는 1부터 시작하며, 배열 인덱스(`quizzes[0]`)와는 1만큼 차이가 난다.
- 퀴즈를 순서대로 출제할 경우 유사 주제가 연속될 수 있으므로, 셔플 후 출제하는 것을 권장한다.
- `comment` 필드는 해설용 텍스트이므로, 문제를 맞힌 후 사용자에게 보여주는 용도로 활용하기 좋다.
- 정답 분포가 O에 편향되어 있으므로, 사용자가 모든 답을 O로 찍어도 높은 점수가 나올 수 있다. 평가 목적이라면 문항을 선별하거나 가중치를 조정하는 것을 고려해야 한다.
