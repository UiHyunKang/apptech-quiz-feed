# feed.json 갱신 규칙

매일 갱신하는 작업(사람이든 예약 작업이든)은 이 규칙을 따른다.

## 형식

```json
{
  "updated": "12/15 10시",
  "items": [ { "id", "appName", "title", "question", "answer", "note", "package", "url", "updated" } ],
  "events": [ { "id", "title", "desc", "code", "url", "package", "deadline", "memo" } ]
}
```

## items (퀴즈)

- 대상 앱과 패키지
  - 캐시워크 돈버는퀴즈 `com.cashwalk.cashwalk`
  - 토스 행운퀴즈 `viva.republica.toss`
  - OK캐쉬백 오퀴즈 `com.skmc.okcashbag.home_google`
  - 카카오페이 퀴즈타임 `com.kakaopay.app`
  - 신한 쏠 퀴즈 (쏠야구·출석퀴즈·퀴즈팡팡) `com.shinhan.sbanking`
- **오늘 날짜(KST, 연도까지) 기사에 나온 정답만** 넣는다. 기사 본문의 입력일이 오늘인지 확인한다.
  같은 날짜의 작년 기사가 검색에 많이 섞여 나오고, 페이지 상단 "UPDATED" 날짜는 믿지 않는다.
- 확인이 안 된 앱은 지우지 말고 `answer: ""`, `question: "오늘 정답을 아직 확인하지 못했어요"` 로 둔다.
- 정답 후보가 여러 개면 ` / ` 로 이어 적고 `note`에 "문제에 맞는 것 하나"라고 적는다.
- `note`에는 출처 매체와 기사 시각, `url`에는 기사 주소를 넣는다.
- `id`는 `앱-YYYY-MM-DD[-번호]` 형식.

## events (꿀이벤트)

- 기존 항목의 `code`(사용자 추천인 코드)는 **절대 바꾸거나 지우지 않는다.**
- 마감(`deadline`)이 지난 이벤트는 지운다. 새 이벤트는 출처가 있는 것만 추가하고 `memo`에 출처를 적는다.

## 커밋

- `main`에 바로 커밋한다. 메시지: `feed: 12/15 10시 갱신`
- JSON이 깨지면 앱이 갱신을 못 하므로, 올리기 전에 JSON 문법을 검사한다.
