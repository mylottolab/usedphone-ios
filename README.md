# 🌱 중고폰 부활 - Used Phone Revival · iOS 앱 껍데기 (2026-12-25)

- 와파 iOS 껍데기(wafa-ios)를 그대로 복사해 이름 · 주소 · 아이콘만 바꿨습니다.
- 화면은 https://wafa.kr/up/index.html 에서 불러옵니다. 화면 수정은 wafa 저장소만 고치면 앱에도 반영됩니다.
- 계정 · 번호 · 통화 · 요금은 와파와 같습니다(같은 로그인, 같은 번호판, 와파 ↔ 중고폰 부활 바로 통화).
- 앱 아이디 `com.weaveapp.usedphone` · 홈 화면 이름 `중고폰 부활` · 주소 `usedphone://` · 언어 16개.
- 앱 표시: 화면에 `window.UPR_APP=1`, 사용자 에이전트 끝에 `UsedPhoneRevival/1` → 서버가 이 앱의 결제인지 압니다.

## 저장소에 직접 올릴 것 (⚠ 채팅에 붙이지 마세요)
- `GoogleService-Info.plist` — Firebase(alias-nextgen) → 앱 추가 → iOS → 번들 ID `com.weaveapp.usedphone` 로 받은 파일

## Apple Developer · App Store Connect 에서 할 일
1. Identifiers → App ID `com.weaveapp.usedphone` 만들기 — Push Notifications 켜기
2. App Store Connect → 새 앱: 이름 「중고폰 부활 - Used Phone Revival」, 번들 ID `com.weaveapp.usedphone`
3. 상품 (값은 와파와 같음 — 애플은 상품 번호가 계정 전체에서 겹치면 안 되므로 `up_` 로 시작)
   - 구독 그룹 「중고폰 부활 요금제」(자동 갱신): `up_1m` 1,500 · `up_3m` 3,300 · `up_6m` 5,500 · `up_12m` 9,900
   - 소모품: `up_addon` 1,100 · `up_number_5` 110,000 · `up_number_4` 55,000 · `up_number_3` 11,000 · `up_number_extra` 3,300
4. App Store 서버 알림(v2) 주소: 와파와 같은 wafa-store-notify 주소를 그대로 넣습니다(키도 같음).
5. Codemagic: 이 저장소를 새 앱으로 연결 → 워크플로 「중고폰 부활 iOS → TestFlight」

## 서버 (이미 준비됨)
- wafa-verify · wafa-store-notify: 두 앱 모두 확인(up_ 상품 → 와파 상품으로 읽음)
- alias-push-call: `com.weaveapp.usedphone` 앱에도 전화 알림

## ⚠ 심사 메모 (4.3 비슷한 앱)
- 와파와 계정을 같이 쓰지만, 이 앱은 「서랍 속 옛 폰을 다시 쓰기」 전용: 큰 다이얼 첫 화면 · 16개 언어 · 나라 고르기 · 지구 살리기 화면.
- 심사 메모에 이 차이를 적어 주세요.
