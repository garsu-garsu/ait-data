# ait-data

앱인토스 미니앱들이 브라우저에서 직접 읽어가는 공개 데이터 저장소예요.
데이터를 앱 번들 안에 넣으면 갱신할 때마다 재심사를 받아야 해서, 여기 GitHub Pages 로
따로 빼두고 매달 자동으로 갱신합니다.

## 화장실 격자 (급똥 화장실 지도)

- `docs/toilet/cells/{y}_{x}.json` — 0.05도 격자로 쪼갠 공중화장실 좌표
- `docs/toilet/meta.json` — 마지막 생성 시각, 총 건수, 격자 수
- `scripts/build-toilets.mjs` — 공공데이터포털 표준데이터 API에서 받아 좌표를 지오코딩하고 격자로 저장 ([toilet-near](https://github.com/garsu-garsu) 앱의 배치 스크립트를 그대로 가져왔어요)
- `.geocache.json` — VWorld 지오코딩 결과 캐시. 하루 4만 건 한도라 매달 새로 찍는 주소만 호출하려고 커밋해둡니다.
- `.github/workflows/toilet.yml` — 매달 1일(KST) 자동 실행, 수동 실행(`workflow_dispatch`)도 가능. 결과와 캐시를 저장소에 커밋합니다.

원본 CSV(16MB)는 저장소에 넣지 않아요. 스크립트가 매번 오픈API로 직접 받습니다.

## 시크릿

- `DATA_KEY` — 공공데이터포털 표준데이터 API 키
- `VWORLD_KEY` — 국토부 VWorld 지오코딩 키
