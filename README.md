# 말씀 · 찬양 플레이어

유튜브에 올라온 **말씀 설교**와 **찬양**을 링크로 모아 듣는 나만의 플레이어 (PWA).
아이폰 Safari에서 열고 **홈 화면에 추가**하면 앱처럼 쓸 수 있어요.

- 주소: https://ssnantz5aa.github.io/grace-player/

## 기능

- **링크 추가**: 유튜브 영상(`watch?v=`, `youtu.be/`, `shorts/`, `live/`)과 재생목록(`playlist?list=`, `watch?...&list=`) 링크를 붙여넣으면 제목·채널·썸네일을 유튜브 oEmbed로 자동으로 불러와요. 제목은 직접 고칠 수 있어요.
- **카테고리**: 말씀 / 찬양 (제목을 보고 자동 추천)
- **플레이어**: YouTube IFrame Player API, iOS 인라인 재생(`playsinline`), 접기/펼치기(접으면 상단 미니바처럼 고정)
- **연속 재생**: 현재 필터/검색 목록의 다음 항목으로 자동 재생
- **컨트롤**: 이전 / 재생·일시정지 / 다음, 반복(끔 · 전체 반복 · 한 곡 반복), 셔플, 배속(0.8x / 1.0x / 1.25x / 1.5x), 취침 타이머(끔 / 15분 / 30분 / 60분 / 이 영상 끝나고 정지)
- **목록**: 탭(전체 · 말씀 · 찬양 · 즐겨찾기), 검색, 즐겨찾기(★), 항목 관리(더보기 → 위로/아래로 이동 · 삭제 · 되돌리기)
- **저장**: `localStorage` 자동 저장 + 설정에서 JSON 백업 내보내기/가져오기
- **첫 화면 기본 목록**: 링크로 보내 주신 재생목록 3개를 실제 제목으로 확인해 41편을 담아 두었어요.
  - PRAISE ONE Worship | 금요기도회 (`PLXmRA0lVLio4`) · 찬양 · 14편
  - 변치 않는 생명의 말씀 (`PLUWGt8eoCJpo`) · 말씀 · 7편
  - 찬양과 기도 (`PLI_tLWVlNUb4`) · 찬양 · 20편

## 파일

- `index.html` — 앱 본체 (HTML + CSS + JS, 외부 의존은 YouTube IFrame API·oEmbed·Nanum Myeongjo 웹폰트)
- `manifest.json`, `sw.js` — PWA 매니페스트와 앱 껍데기 오프라인 캐시(네트워크 우선)
- `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-64.png` — 앱 아이콘
