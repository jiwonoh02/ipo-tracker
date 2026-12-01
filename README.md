# 공모주 밸류에이션 트래커

수요예측 전에 자체 적정가와 판단(등급)을 기록하고, 상장 후 결과로 채점하는 공모주 트랙레코드 사이트입니다.
GitHub Pages에서 `index.html`이 `data/tracker.csv`와 `data/config.json`을 읽어 화면을 그립니다.

## 파일 구성

| 파일 | 내용 |
| --- | --- |
| `index.html` | 사이트 본체 (외부 라이브러리 없음) |
| `data/tracker.csv` | 종목별 기록. Claude 시트 **공개용** 탭을 CSV로 내려받은 파일 |
| `data/config.json` | 제목, 작성자, 업데이트 날짜, 판정 기준값, 업종 그룹 기준 |
| `.nojekyll` | GitHub Pages가 파일을 그대로 서비스하도록 하는 빈 파일 |

## 처음 올리기 (한 번만)

1. GitHub에서 **New repository** → 이름 예: `ipo-tracker` → **Public** → Create.
2. 저장소 화면에서 **Add file → Upload files** → 이 폴더의 파일과 `data` 폴더를 통째로 끌어다 놓기 → **Commit changes**.
3. **Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save.
4. 1~2분 뒤 `https://<아이디>.github.io/ipo-tracker/` 에서 열립니다.
5. `data/config.json`의 `author`(작성자 이름)와 `contact`(선택)를 수정합니다.

## 업데이트 방법

1. Claude 시트 **트래커** 탭에 입력 (등급·적정가는 수요예측 전, 공모가·시초가·종가는 상장 후).
2. **공개용** 탭으로 이동 → 다운로드 → CSV.
3. 파일 이름을 `tracker.csv`로 바꿔 GitHub `data/` 폴더에 업로드(같은 이름이면 덮어쓰기) → Commit.
4. `data/config.json`의 `updated` 날짜를 바꿔 Commit.

**기록 시점이 신뢰의 핵심입니다.** 적정가와 등급은 수요예측 마감 전에 커밋해 두세요. 커밋 시각이 "결과를 보고 고친 게 아니라는" 증거가 됩니다. 판정 기준(`criteria`)을 바꿀 때는 커밋 메시지에 이유를 남기세요.

## 공개 범위

공개용 탭과 이 사이트에는 참여 여부(참여·불참·확약), 배정 주식수, 매도가, 실현손익, 복기 메모를 넣지 않습니다. 이 정보는 회사 내부 정보이므로 트래커 탭에만 둡니다.
