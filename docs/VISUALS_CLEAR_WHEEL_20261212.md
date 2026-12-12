# 캐릭터가 보이는 원형 메뉴와 소환 팝업

2026-12-12 GitHub Pages 배포용 변경.

- src/main.js, src/mobile-ui.js, src/style.css, src/renderer.js, tests/radial-menu.test.js 변경. 빌드로 play.html, lab.html, assets/ai-worker.js, assets/reference-media.js 등 재생성. 백업은 test-results/clear-wheel-before/에 저장했다.
- 원의 중심을 몸통에 맞추고 취소를 아래쪽으로 옮겼다. 가장자리에서 캐릭터와 겹치는 버튼은 주변 여유 공간으로 옮긴다. 원형 메뉴를 열면 차례 표시를 숨긴다.
- 소환창은 세로에서 위 또는 아래, 가로에서 왼쪽 또는 오른쪽을 선택한다. 배경 흐림을 없애고 MP와 필터를 고정했다. 목록 안에서만 스크롤한다.
- 전투 수치, 엔진, AI, 타이밍 변경 없음. 새 애니메이션이나 외부 자산 없음. 동작 줄이기를 켠 상태로 터치 검사했다.
- npm test 169/169, npm run check, npm run lab:test 35/35, npm run build 통과.
- npm run bench:render 모의 Canvas 1024타일에서 변경 전 0.59ms(950회), 변경 후 1.03ms(1021회), 단독 재측정 1.02ms(973회). 측정값은 증가했으며 폰 성능과 동일시할 수 없다.
- Chrome 터치 에뮬레이션 390×844, 844×390, 740×360에서 소환창 면적은 각각 38.2%, 36.1%, 37.4%였다. 초기 장면 캐릭터 노출, 필터 전환, 지도 크기 유지, 목록 복귀, 명령 취소 시 MP와 턴 유지, 이동 취소, 소환 확정을 확인했다. 콘솔 오류 0건. 실제 폰 및 최대 확대 시 모든 위치는 미확인이다.
- 동일 초기 장면 비교는 test-results/clear-wheel/preview.html, 기록은 같은 폴더의 browser.json, tests.log, lab.log에 있다.

## 배포 검사

기존 공개본 c67cf27에서 UI 소스 네 개만 교체한 결과가 배포 빌드와 일치했다. 공개 엔진용 테스트 150개, 실험실 검사 35개, 구문 검사와 빌드가 통과했다. 미승인 AI 코드는 포함하지 않았다. 배포 전 사본은 test-results/clear-wheel-release-before/에 저장했다.
