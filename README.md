# jewelry-catalog

다공쥬 보석함 미니앱 상품 DB — 부쉐론·불가리·반클리프 아펠·까르띠에·쇼메·다미아니 공식몰의 반지·목걸이 카탈로그 (2026-12-26~27 조사, 2,002종).
공식몰 공개 목록 페이지에서 수집한 상품명·품번·가격·공식 URL·공식 이미지 URL만 담았습니다. 개인정보는 없습니다.

- `catalog.json` — 배열 2,002건 (부쉐론 345 · 불가리 244 · 반클리프 아펠 423 · 까르띠에 656 · 쇼메 286 · 다미아니 48)
  - 쇼메(2026-12-27): `chaumet.com` Shopify products.json 8개 로케일(ko-kr·ja-jp·zh-hk·zh-tw·fr-fr·en-us·en-gb·en-sg)에서 수집. 반지 164 · 목걸이(펜던트·네크리스) 122. 가격이 0으로 표시된 123종은 `krPrice`/`jpPrice`가 `null`.
  - 다미아니(2026-12-27): `damiani.com` 반지·목걸이 목록 페이지 1~2페이지(12종/페이지)에서 수집한 반지 24 · 목걸이 24. 전체 카테고리는 반지 13페이지·목걸이 14페이지 규모로, 접근 제약(Cloudflare) 때문에 일부만 수집. 일부 가격은 "부터 시작(최저 옵션가)" 기준(`fromPrice: true`).
- 갱신: `catalog.json`을 교체하면 미니앱 백엔드가 24시간 안에 다시 받아갑니다.

## 필드

| 필드 | 설명 |
|---|---|
| `brand` | `boucheron` / `bvlgari` / `vca` / `cartier` / `chaumet` / `damiani` |
| `category` | `ring` / `necklace` |
| `line` | 컬렉션(라인) 이름 |
| `name` | 상품명(한국 공식몰 표기) |
| `code` | 품번 |
| `krPrice` | 한국 공식몰 가격(원). 가격 미표시 품목은 `null` (140건) |
| `jpPrice` | 일본 공식몰 가격(엔, 세금 포함). 미확인 품목은 `null` (226건) |
| `officialUrl` | 공식 상품 페이지 |
| `imageUrl` | 공식 이미지 URL |
| `material` | 소재(있을 때) |
| `alreadyInApp` / `appId` | 미니앱 기존 등재 23종 표시와 연결 id |
| `source` / `jpSource` / `fetchedAt` | 출처·조사 시각 |

가격은 조사 시점(2026-12-26 KST) 공식몰 표시가이며, 실제 구매 가격·재고는 달라질 수 있습니다.
