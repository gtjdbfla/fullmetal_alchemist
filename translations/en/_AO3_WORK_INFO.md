# AO3 업로드 안내 (영어판)

AO3에 올릴 때 필요한 것을 모두 모아 둔 파일이다. 복사할 영어 문장은 `>` 인용 블록과 표에 그대로 있다.
본문은 `publish/en-ao3/*.html`, 회차 제목은 `publish/en-ao3/_titles.txt`를 쓴다. 이 파일과 번역 원문은 공개 정적 루트로 복사하지 않는다.

## 준비물 점검 (2026-11-19)

| 항목 | 상태 |
|---|---|
| 본문 HTML 44개 (프롤로그~에필로그) | 완료 — `publish/en-ao3/` |
| 회차 제목 44개 | 완료 — 아래 회차표, `_titles.txt` |
| 작품 정보 (제목·팬덤·등급·경고·인물·태그) | 완료 — 아래 1절 |
| 요약 (Summary, 1,250자 이내) | 완료 — 아래 2절 |
| 작품 머리말 (Beginning Notes) | 완료 — 아래 3절 |
| 회차별 메모 (카르사 설명, 31화 내용 경고, 마지막 인사) | 완료 — 아래 회차표 |
| 업로드 일정 | 완료 — 아래 5절 |
| 홍보 문구 | 완료 — 아래 6절 |
| AO3 계정 | **작가가 준비** — 없으면 초대 대기열 신청 |
| 번역 검토 | **작가가 확인 권장** — 머리말의 "revised by me" 문장을 넣으려면 최소한 앞 몇 화는 직접 읽어 본다 |

## 처음 올리는 날 순서 (AO3가 처음일 때)

준비물: 크롬이나 엣지, 메모장, 이 폴더의 `publish/en-ao3/` 파일. AO3 로그인은 직접 한다. AO3 FAQ도 작성 화면에서 바로 쓰지 말고 항상 따로 백업을 두라고 권하는데, 본문 파일이 이미 따로 있으니 그대로 쓰면 된다.

**첫 회차 (작품 만들기)**
1. 위쪽 메뉴 **Post → New Work**.
2. 아래 1절 표대로 칸을 채운다. 필수 칸은 Rating, Archive Warnings, Fandoms, Work Title, Language, Work Text 여섯 개다.
3. **Associations** 부분에서 **"This work has multiple chapters"**를 체크하고 전체 회차 칸에 `44`를 넣는다. 첫 회차 제목 칸이 열리면 `Prologue: The Alchemist Who Can't Use Alchemy`를 넣는다.
4. Summary 칸에는 2절, Notes 칸(작품 머리말)에는 3절을 붙여 넣는다.
5. 본문(Work Text):
   - `publish/en-ao3/000-prologue.html`을 **메모장으로** 연다(브라우저로 열면 안 된다). Ctrl+A로 전체 선택, Ctrl+C로 복사한다.
   - Work Text 칸 오른쪽 위에 **Rich Text / HTML** 버튼이 있다. 기본은 HTML이고, 반드시 **HTML**이 선택된 상태에서 Ctrl+V로 붙여 넣는다. Rich Text에서 붙여 넣으면 `<p>` 같은 코드가 글자로 그대로 나온다(AO3 FAQ).
6. 화면 아래의 **Preview**를 눌러 기울임과 장면 구분선이 제대로 나오는지 본다. 괜찮으면 **Post**, 고칠 곳이 있으면 **Edit**.

**나머지 회차 (2~10번째)**
1. 작품 페이지 위쪽의 **Add Chapter** 버튼을 누른다.
2. 아래 4절 회차표에서 그 회차의 Chapter Title을 넣는다. 제목을 안 넣으면 "Chapter 2"처럼 번호만 나온다.
3. 본문은 위 5번과 같은 방법으로 붙여 넣는다.
4. 4절 표의 "회차 메모" 칸에 문장이 있는 회차(첫날에는 AO3 10회차인 9화 하나뿐)는 Chapter Notes 칸에 붙여 넣는다. 칸 이름이 조금 달라도 같은 칸이다.
5. **Preview → Post**. 회차 순서대로 하나씩 한다.

**끝났을 때 확인**: 작품 페이지에 `Chapters: 10/44`가 보이고, 첫 화면의 제목·요약·태그가 맞는지 본다.

**자주 틀리는 곳**
- Rich Text 상태에서 붙여 넣기 (본문에 `<p>`가 보이면 이것이다. 그 회차의 Edit Chapter에서 HTML로 바꿔 다시 붙여 넣는다).
- 회차 순서가 뒤바뀌는 것 (회차 번호는 올린 순서로 매겨진다. 틀리면 Edit Chapter의 순서 칸으로 바로잡는다).
- 같은 회차를 두 번 Post하는 것 (한 번 누르고 화면이 바뀔 때까지 기다린다. 중복되면 해당 회차를 지운다).
- 저장만 하고 Post를 안 하는 것 (초안은 한 달 뒤 지워진다).

## 1. 작품 정보 (Post → New Work 화면)

| 칸 | 값 |
|---|---|
| Rating | `Teen And Up Audiences` |
| Archive Warnings | `Creator Chose Not To Use Archive Warnings` (31화에 아이의 죽음이 있어 "No Archive Warnings Apply"는 쓰지 않는다. 대신 머리말과 31화 메모에 내용 경고를 적는다) |
| Fandoms | `Fullmetal Alchemist: Brotherhood & Manga` (입력 후 자동완성에서 고른다) |
| Categories | `Gen` |
| Relationships | 비워 둔다 |
| Characters | `Edward Elric`, `Alphonse Elric`, `Scar (Fullmetal Alchemist)`, `Miles (Fullmetal Alchemist)`, `Roy Mustang`, `Riza Hawkeye`, `Ling Yao`, `Lan Fan (Fullmetal Alchemist)`, `Olivier Mira Armstrong`, `May Chang`, `Van Hohenheim`, `Original Characters` |
| Additional Tags | `Post-Canon`, `Post-Promised Day`, `Edward Elric Can't Use Alchemy`, `Mystery`, `Worldbuilding`, `Alkahestry`, `Xing (Fullmetal Alchemist)`, `Ishval (Fullmetal Alchemist)`, `Politics`, `Emperor Ling Yao`, `Fuhrer Roy Mustang`, `Hohenheim's Past`, `Lore Speculation`, `Original Characters`, `Translation` |
| Work Title | `Fullmetal Alchemist: Eastward` |
| Language | `English` |
| Chapters | "This work has multiple chapters" 체크, 첫 화 번호 1, 전체 `44` |
| Privacy | 체크하지 않는다(누구나 볼 수 있게 해야 노출이 된다) |

태그는 입력하면 AO3가 기존 태그를 자동완성으로 보여 준다. 자동완성에 같은 뜻의 태그가 뜨면 그것을 고르고, 없으면 위 문구를 그대로 쓴다.

## 2. Summary

> Two years after the Promised Day, Edward Elric can't use alchemy anymore. He can still ask questions.
>
> A dead Ishvalan scholar's notebook sends him and Scar across the desert to a hidden village that moves stone and water without a single transmutation circle, and to four-hundred-year-old records of a golden-eyed traveler from the west.
>
> In Xing, Emperor Ling is learning what one man's good decisions can't fix. In Ishval, Fuhrer Mustang is about to find out who wants a war, and why.
>
> A complete post-canon mystery about where alchemy came from, who gets to decide, and what you do when no one has the whole answer.

## 3. Beginning Notes (작품 머리말 — "Notes" 칸, 맨 처음 Post할 때 넣는다)

> This story is complete (44 chapters). I'll post it in batches over the next few weeks.
>
> It is set about two years after the Promised Day. Places and people that don't appear in canon, such as the village of Karsa, the An and Bai clans, and the name of Scar's brother, are my own inventions. The theories Ed forms along the way are speculation, and several of them turn out to be wrong.
>
> Content note: later chapters include war, political violence, and the deaths of civilians, including a child. None of it is graphic, but please read with care.
>
> The English text is a translation of my Korean original, drafted with AI assistance and revised by me.

마지막 문단(번역 방식)은 작가 선택이다. AO3는 AI 보조 번역을 금지하지 않지만 표기를 기대하는 독자가 많아 넣는 쪽을 권한다. 넣지 않으려면 그 문단만 지운다.

## 4. 회차표 (Add Chapter할 때 보는 표)

AO3는 프롤로그를 1회차로 세므로 AO3 번호가 원고 회차보다 하나 크다. 본문 HTML에는 번호를 넣지 않았다.
"회차 메모" 칸이 비어 있지 않은 회차는 Add Chapter 화면의 **Chapter Notes → Beginning Notes**(마지막 회는 End Notes)에 붙여 넣는다.

| AO3 | 파일 | Chapter Title | 회차 메모 |
|---|---|---|---|
| 1 | 000-prologue.html | Prologue: The Alchemist Who Can't Use Alchemy | |
| 2 | 001-chapter-01.html | The Road East | |
| 3 | 002-chapter-02.html | His Brother's Notebook | |
| 4 | 003-chapter-03.html | The One Who Saw God | |
| 5 | 004-chapter-04.html | The God Beyond the Gate | |
| 6 | 005-chapter-05.html | The Stone at the Crossings | |
| 7 | 006-chapter-06.html | Good Intentions | |
| 8 | 007-chapter-07.html | The Good Fuhrer | |
| 9 | 008-chapter-08.html | Records from the East | |
| 10 | 009-chapter-09.html | Into the Desert | Beginning: `Karsa and its people are my own invention; they don't appear in canon.` |
| 11 | 010-chapter-10.html | The People Who Erased the Road | |
| 12 | 011-chapter-11.html | The Road His Brother Walked | |
| 13 | 012-chapter-12.html | The Flowing Earth | |
| 14 | 013-chapter-13.html | The Man from the West | |
| 15 | 014-chapter-14.html | What His Brother Wanted | |
| 16 | 015-chapter-15.html | The City at the Western Edge | |
| 17 | 016-chapter-16.html | The Price of Information | |
| 18 | 017-chapter-17.html | Show Me the Instability | |
| 19 | 018-chapter-18.html | Lieutenant Graus | |
| 20 | 019-chapter-19.html | The Emperor's People | Beginning: `The An and Bai clans of Xing are my own invention.` |
| 21 | 020-chapter-20.html | How to Become an Emperor | |
| 22 | 021-chapter-21.html | The Second Ling | |
| 23 | 022-chapter-22.html | A Road Opens Both Ways | |
| 24 | 023-chapter-23.html | A Good Material | |
| 25 | 024-chapter-24.html | Two Futures | |
| 26 | 025-chapter-25.html | The Man Who Would Kill the Emperor | |
| 27 | 026-chapter-26.html | Footsteps | |
| 28 | 027-chapter-27.html | The One Who Crosses the Line | |
| 29 | 028-chapter-28.html | A War Without Fire | |
| 30 | 029-chapter-29.html | How to Move a Fuhrer | |
| 31 | 030-chapter-30.html | Son of the Bai | |
| 32 | 031-chapter-31.html | Three Shots | Beginning: `Content note: this chapter includes the deaths of civilians, including a child.` |
| 33 | 032-chapter-32.html | The War That Started Again | |
| 34 | 033-chapter-33.html | The One Who Isn't Emperor | |
| 35 | 034-chapter-34.html | One Person | |
| 36 | 035-chapter-35.html | A Reason to Draw a Sword | |
| 37 | 036-chapter-36.html | The Last Shot | |
| 38 | 037-chapter-37.html | What the War Left Behind | |
| 39 | 038-chapter-38.html | The Trial | |
| 40 | 039-chapter-39.html | A Country Without an Emperor | |
| 41 | 040-chapter-40.html | The Last Fuhrer | |
| 42 | 041-chapter-41.html | Who Decides | |
| 43 | 042-chapter-42.html | The Questions That Remain | |
| 44 | 043-epilogue.html | Epilogue: Eastward | End: `Thank you for reading to the end. Ishvala stays a mystery on purpose. Ed isn't done asking, and neither am I. Comments are always welcome.` |

## 5. 업로드 일정

이미 완결된 작품이라 길게 늘이지 않고 이야기 덩어리 단위로 3주 안에 끝낸다. AO3 검색에는 "완결작만 보기" 필터가 있는데, 44회차가 모두 올라가기 전에는 연재 중으로 분류되어 그 필터에 잡히지 않는다.

| 순서 | 원고 회차 | AO3 회차 | 분량 | 끝맺는 지점 |
|---|---|---|---|---|
| 1 (첫날) | 프롤로그~9화 | 1~10 | 약 20,200단어 | 카르사 도착 |
| 2 | 10~15화 | 11~16 | 약 14,600단어 | 란시에서 정보가 퍼짐 |
| 3 | 16~24화 | 17~25 | 약 18,700단어 | 무란허 사람들이 란시로 향함 |
| 4 | 25~30화 | 26~31 | 약 14,800단어 | 루한의 "내가 황제였다면" |
| 5 | 31~36화 | 32~37 | 약 13,400단어 | 이슈발 전쟁의 절정 |
| 6 | 37화~에필로그 | 38~44 | 약 16,800단어 | 완결 |

- 간격은 3~4일이 적당하다. 3번(9회차)이 부담되면 17~21화와 22~25화 두 번으로 나눈다.
- AO3에는 예약 게시가 없다. 초안(Draft)은 만든 지 한 달이 지나면 자동 삭제되므로(AO3 FAQ) 미리 쌓아 두지 말고 올리는 날 바로 Post한다.
- 한국어 원고를 고치면 해당 화의 영어판도 고치고 빌드한 뒤, AO3에서 그 회차의 **Edit Chapter**(회차 제목 위에 있는 버튼)로 본문을 다시 붙여 넣는다.

## 6. 홍보 문구 (선택, Tumblr·Reddit·X용)

> Ed Elric can't use alchemy anymore, so he goes looking for where it came from. A complete post-canon FMA mystery: a hidden desert village, Hohenheim's four-hundred-year-old trail, Emperor Ling's clan politics, and a war someone in Ishval wants Mustang to lose. Posting in batches on AO3 over the next few weeks.

Reddit r/FullmetalAlchemist는 자작 홍보 규칙이 있으므로 올리기 전에 규칙을 확인한다.
