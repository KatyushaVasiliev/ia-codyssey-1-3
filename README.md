최종 구현 주제

Google Form 기반 게임 평가 자동 분류 시스템

플레이어가 Google Form으로 게임 평가를 제출하면, 응답이 Google Sheets에 저장되고, Make 또는 Zapier가 새 응답을 감지해서 평가 내용을 자동 분류합니다. 이후 분류 결과를 별도 시트에 저장하고, 담당자에게 Gmail 또는 팀 채널로 요약 알림을 보냅니다.

Google Forms는 응답을 Google Sheets로 내보낼 수 있으므로, 이 과제에서는 Google Forms → Google Sheets → Make/Zapier 자동화 구조가 적합합니다.

1. 전체 시스템 구조
플레이어
  ↓
Google Form 평가 제출
  ↓
Google Sheets 원본 응답 저장
  ↓
Make 또는 Zapier 자동화 실행
  ↓
조건 분기
  ├─ 긴급 이슈
  ├─ 긍정 피드백
  └─ 일반 피드백
  ↓
분류별 Google Sheets 기록
  ↓
Gmail / Email / Discord / Slack 알림 전송
2. Google Form 구성

폼 제목:

플레이테스트 게임 평가 설문

질문 구성은 아래처럼 하면 됩니다.

질문	형식	예시
플레이어 닉네임	단답형	Player01
이메일	단답형	test@email.com
테스트 빌드 버전	객관식	v0.1 / v0.2 / v0.3
플랫폼	객관식	PC / Mobile
전체 만족도	선형 배율	1~5
조작감 만족도	선형 배율	1~5
난이도 적절성	선형 배율	1~5
버그 발생 여부	객관식	없음 / 있음
버그 심각도	객관식	없음 / 낮음 / 보통 / 높음 / 치명적
버그 설명	장문형	벽에 끼임
개선 요청	장문형	튜토리얼 추가 필요
재플레이 의향	선형 배율	1~5

폼 응답은 Google Sheets와 연결합니다.

3. Google Sheets 구성

스프레드시트 안에 아래 시트를 만듭니다.

시트명	역할
Form Responses 1	Google Form 원본 응답
Processed_Reviews	모든 응답을 자동 정리한 시트
Critical_Issues	긴급 이슈 응답
Positive_Feedback	긍정 피드백 응답
Normal_Feedback	일반 피드백 응답

Processed_Reviews 열 구조는 아래처럼 잡으면 됩니다.

열 이름
접수시간
플레이어
이메일
빌드버전
플랫폼
만족도
조작감
난이도
버그발생여부
버그심각도
버그설명
개선요청
재플레이의향
자동분류
우선순위
처리상태
4. 조건 분기 설계

공통 요구 사항에 조건 분기 1개 이상과 각 분기 경로 1회 이상 실행 결과 확인이 있으므로, 최소 3개 분기로 나누는 게 좋습니다.

분기	조건	처리
긴급 이슈	만족도 ≤ 2 또는 버그 심각도 = 높음/치명적	Critical_Issues 기록 + 긴급 알림
긍정 피드백	만족도 ≥ 4 그리고 재플레이 의향 ≥ 4 그리고 버그 심각도 = 없음/낮음	Positive_Feedback 기록 + 긍정 알림
일반 피드백	위 조건에 해당하지 않음	Normal_Feedback 기록 + 일반 알림

Make의 Router는 여러 경로로 시나리오 흐름을 나누고, 각 경로마다 조건을 설정할 수 있으며, 조건에 맞지 않는 데이터를 처리하는 fallback route도 둘 수 있습니다. Zapier의 Paths도 조건에 따라 서로 다른 액션을 실행하는 분기 기능이며, Filter는 조건에 맞지 않으면 Zap을 중단하는 방식입니다.

5. 프로젝트 1: Make와 Zapier 비교 구현
프로젝트 1 목표

동일한 워크플로우를 Make와 Zapier 두 도구로 각각 구현합니다.

동일 구조는 아래처럼 맞춥니다.

Trigger:
Google Sheets에 새 응답 행 추가

Action 1:
Processed_Reviews 시트에 정리된 행 추가

Filter / Router:
만족도와 버그 심각도 기준으로 분기

Action 2:
분류별 시트에 행 추가

Action 3:
Gmail 또는 팀 채널로 요약 알림 전송
A. Make 구현 구조
Google Sheets - Watch New Rows
        ↓
Google Sheets - Add a Row / Processed_Reviews
        ↓
Router
   ├─ Route A: Critical
   │    ├─ Google Sheets - Add a Row / Critical_Issues
   │    └─ Gmail - Send an Email
   │
   ├─ Route B: Positive
   │    ├─ Google Sheets - Add a Row / Positive_Feedback
   │    └─ Gmail - Send an Email
   │
   └─ Route C: Normal / Fallback
        ├─ Google Sheets - Add a Row / Normal_Feedback
        └─ Gmail - Send an Email

Make는 Free 플랜에서도 visual workflow builder, 1,000 credits/month, 3,000+ apps, routers & filters, 15분 최소 실행 간격을 제공하므로 이 과제에 비교적 적합합니다.

B. Make 세부 설정
1단계: Trigger
Google Sheets > Watch New Rows

설정:

항목	값
Spreadsheet	플레이테스트 응답 스프레드시트
Sheet	Form Responses 1
Table contains headers	Yes
Limit	1
2단계: Action 1
Google Sheets > Add a Row

대상:

Processed_Reviews

매핑:

대상 열	값
접수시간	Timestamp
플레이어	플레이어 닉네임
빌드버전	테스트 빌드 버전
플랫폼	플랫폼
만족도	전체 만족도
버그심각도	버그 심각도
개선요청	개선 요청
처리상태	미처리
3단계: Router 추가

Router를 추가하고 3개 경로를 만듭니다.

Route A: Critical

조건:

만족도 <= 2
OR
버그심각도 = "높음"
OR
버그심각도 = "치명적"

Actions:

Google Sheets > Add a Row / Critical_Issues
Gmail > Send an Email

메일 예시:

[긴급 플레이테스트 이슈]

플레이어: {{플레이어}}
빌드 버전: {{빌드버전}}
만족도: {{만족도}} / 5
버그 심각도: {{버그심각도}}
버그 설명: {{버그설명}}
개선 요청: {{개선요청}}

우선순위: HIGH
처리상태: 미처리
Route B: Positive

조건:

만족도 >= 4
AND
재플레이 의향 >= 4
AND
버그심각도 != "높음"
AND
버그심각도 != "치명적"

Actions:

Google Sheets > Add a Row / Positive_Feedback
Gmail > Send an Email
Route C: Normal

조건:

Fallback Route

Actions:

Google Sheets > Add a Row / Normal_Feedback
Gmail > Send an Email
6. Zapier 구현 구조

Zapier도 동일 구조로 만듭니다.

Google Sheets - New Spreadsheet Row
        ↓
Google Sheets - Create Spreadsheet Row / Processed_Reviews
        ↓
Paths by Zapier
   ├─ Path A: Critical
   │    ├─ Google Sheets - Create Spreadsheet Row / Critical_Issues
   │    └─ Gmail - Send Email
   │
   ├─ Path B: Positive
   │    ├─ Google Sheets - Create Spreadsheet Row / Positive_Feedback
   │    └─ Gmail - Send Email
   │
   └─ Path C: Normal / Fallback
        ├─ Google Sheets - Create Spreadsheet Row / Normal_Feedback
        └─ Gmail - Send Email

다만 Zapier는 주의가 필요합니다. Zapier Free 플랜은 100 tasks/month, 15분 polling interval, two-step Zap, 즉 트리거 1개 + 액션 1개 중심입니다. 여러 액션을 넣는 multi-step Zap은 유료 플랜 기능으로 안내되어 있습니다. 또한 Zapier의 Paths는 Free 플랜이 아니라 Professional 이상에서 사용 가능하다고 공식 문서에 표시되어 있습니다.

따라서 보고서에는 아래처럼 적는 게 좋습니다.

Zapier는 동일 워크플로우 구현이 가능하지만, 조건 분기(Paths)와 다중 액션을 사용하기 위해 Professional 플랜 또는 체험판이 필요했다. 무료 플랜만 사용할 경우 본 과제의 Action 2개 이상, 조건 분기 포함 요구사항을 완전히 만족하기 어렵다. 무료 대안으로는 Make Free 플랜을 사용하거나, Zapier에서는 단순 2-step Zap으로 축소 구현할 수 있다.
7. Zapier 세부 설정
1단계: Trigger
Google Sheets > New Spreadsheet Row

대상:

항목	값
Spreadsheet	플레이테스트 응답 시트
Worksheet	Form Responses 1
2단계: Action 1
Google Sheets > Create Spreadsheet Row

대상:

Processed_Reviews
3단계: Paths by Zapier
Path A: Critical

조건:

만족도 Less than or equal to 2
OR
버그심각도 Exactly matches 높음
OR
버그심각도 Exactly matches 치명적

Actions:

Google Sheets > Create Spreadsheet Row / Critical_Issues
Gmail > Send Email
Path B: Positive

조건:

만족도 Greater than or equal to 4
AND
재플레이 의향 Greater than or equal to 4
AND
버그심각도 Does not exactly match 높음
AND
버그심각도 Does not exactly match 치명적

Actions:

Google Sheets > Create Spreadsheet Row / Positive_Feedback
Gmail > Send Email
Path C: Normal

조건:

Fallback

Actions:

Google Sheets > Create Spreadsheet Row / Normal_Feedback
Gmail > Send Email
8. 프로젝트 2: 자유주제 자동화 설계 및 구현

프로젝트 2는 Make를 사용하는 걸 추천합니다.

자동화할 반복 업무
플레이테스트 평가 응답을 매번 직접 확인하고, 낮은 평가와 버그 제보를 따로 분류한 뒤, 팀원에게 요약해서 공유하는 반복 업무
선정 도구
Make
선정 이유
Make는 무료 플랜에서도 Router와 Filter를 사용할 수 있고, 시각적 캔버스에서 워크플로우 흐름을 확인하기 쉽다. 본 프로젝트는 단순히 응답을 저장하는 것이 아니라, 만족도와 버그 심각도에 따라 긴급 이슈, 긍정 피드백, 일반 피드백으로 나누는 조건 분기 구조가 핵심이다. 따라서 Router 기반 분기 구성이 명확한 Make가 프로젝트 2에 적합하다.
프로젝트 2 워크플로우
Google Sheets - Watch New Rows
        ↓
Google Sheets - Add a Row / Processed_Reviews
        ↓
Router
   ├─ Critical Route
   │    ├─ Critical_Issues 시트 기록
   │    └─ 긴급 알림 발송
   │
   ├─ Positive Route
   │    ├─ Positive_Feedback 시트 기록
   │    └─ 긍정 피드백 알림 발송
   │
   └─ Normal Route
        ├─ Normal_Feedback 시트 기록
        └─ 일반 피드백 알림 발송

이 구조는 프로젝트 2의 요구사항인 자동화할 반복 업무 정의, 도구 선정 및 이유, 자동 실행 구조, 워크플로우 흐름 설명을 모두 충족합니다.

9. 분기별 테스트 데이터

조건 분기 경로가 실제로 1회 이상 실행되어야 하므로, 테스트 응답을 최소 3개 제출합니다.

테스트	만족도	버그 심각도	재플레이 의향	예상 분기
Test 1	1	치명적	1	Critical
Test 2	5	없음	5	Positive
Test 3	3	보통	3	Normal

10. 보안 / 제출물 마스킹 처리

항목	처리 방식
Google 계정 이메일	cks****@gmail.com처럼 일부 가림
Zapier / Make 연결 계정명	이름, 이메일 일부 가림
Webhook URL	전체 마스킹
API Key / Token	절대 노출 금지
Gmail 수신자 이메일	일부 마스킹
Slack / Discord 채널 URL	필요 시 마스킹
실행 로그의 개인 이메일	일부 가림

11. 과금 리스크 정리

항목	Make	Zapier
무료 사용 가능성	높음	낮음
이유	Free 플랜에서 Router & Filters 제공	Free 플랜은 two-step Zap 중심
과제 요구사항 충족	가능	Paths / Multi-step 사용 시 유료 또는 체험판 필요
무료 대안	Make Free 사용	Zapier는 단순 2-step으로 축소하거나 Make로 대체
유료 사용 시 설명	불필요할 가능성 높음	조건 분기와 Action 2개 이상 구현을 위해 필요

최종 구조 정리

Google Form 응답
→ Google Sheets 저장
→ Make / Zapier 자동 실행
→ 조건 분기
→ 분류별 시트 기록
→ Gmail 또는 팀 채널 요약 공유
