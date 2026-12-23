# 클립 스튜디오 (clip-studio) — v1.0 실동작 MVP

네이버 클립 제작·멀티 플랫폼 발행 체크를 돕는 수강생용 PWA입니다. 로그인 확장·자동 게시 없이, **0원 구조(Google Sheet + Apps Script Web App)**로 제작 요청 큐와 발행 현황을 기록합니다.

- **학생 앱**: `index.html` → https://apoco211.github.io/clip-studio/
- **코칭 보드(대표님·박팀장님)**: `admin.html` → https://apoco211.github.io/clip-studio/admin.html
- **0원 백엔드**: `backend/Code.gs` + 5분 세팅 가이드 `backend/README.md`
- **합성 워커(사무실 PC)**: `worker/compose_clip.py` (edge-tts + FFmpeg 9.1)

## 동작 흐름

1. **최초 1회** 학생 앱에서 닉네임 입력 + `발행 현황 코칭 보드 공유 동의` 체크(옵트인).
   - 체크하지 않으면 서버로 아무것도 보내지 않고 이 기기(`localStorage`)에만 기록합니다.
2. **② 내 이야기 상단 모드 스위치 1탭**으로 제작 모드를 고릅니다.
   - `마케팅 모드` — 블로그·인스타·유튜브·클립 (브랜드 기둥 철학)
   - `브랜드 커넥트·제휴 모드` — 쇼핑커넥트 태그 / 쿠팡·스레드 댓글 링크 분리 + `공정위 대가성 문구 자동 삽입 체크`
   - 선택값은 `mode` (`"marketing"` | `"affiliate"`)와 `disclosureAuto` (`true` | `false`)로 요청에 함께 들어갑니다.
3. **제작 시작** → `endpoint`가 설정돼 있으면 `POST { action:"enqueue", ..., mode, disclosureAuto }` 로 제작 요청을 큐(`requests`)에 넣습니다.
   - `endpoint`가 비어 있으면 **데모 모드**로 안내하고 로컬 저장만 합니다.
4. **선택 플랫폼 발행 + 클립 체크** → `POST { action:"log_publish", ..., mode, disclosureAuto }` 로 발행 로그(`logs`)를 남기고, 오늘/누적 발행 수를 로컬에도 쌓습니다.
5. **코칭 보드(`admin.html`)** → `GET ?action=summary` 로 수강생별 이번 주 발행 수 · 누적 발행 수 · 마지막 발행일 · 3일 미발행 경고 배지를 표시합니다.
   - 상단 1줄 필터: `전체 / 마케팅 / 브랜드 커넥트·제휴` (모드별 수강생 수·이번 주 건수 표시, 선택한 모드 기준으로 카드 숫자 재계산)
   - `endpoint`가 비어 있으면 깔끔한 샘플 데이터와 `샘플 데이터 · 서버 미연결` 배지를 보여 줍니다.
6. 사무실 PC 워커가 `GET ?action=queue` 로 요청을 받아 `worker/compose_clip.py`로 합성하고 `POST { action:"update_status", status:"done", mp4Url, caption }` 로 결과를 채웁니다.

## 설정 (한 곳)

`index.html`과 `admin.html` 상단에 있는 아래 값에 Apps Script 웹 앱 URL(`/exec`)을 넣으면 됩니다.

```html
<script>
  window.CLIP_STUDIO_CONFIG = { endpoint: "", version: "v1.0" };
</script>
```

- 비워 두면 데모/샘플 모드로 안전하게 동작합니다.
- 세팅 방법은 [`backend/README.md`](backend/README.md)를 보세요.

## 파일 목록

| 경로 | 설명 |
|---|---|
| `index.html` | 학생 앱 v1.0 — 기존 시안 디자인(Pretendard, 4탭, 멀티 플랫폼 발행 패널) 유지 + 실동작 연결 |
| `admin.html` | 대표님·박팀장님용 발행 현황 코칭 보드 |
| `backend/Code.gs` | Google Sheet + Apps Script 0원 백엔드 (`enqueue` / `log_publish` / `update_status` / `summary` / `queue` / `status`) |
| `backend/README.md` | 5분 세팅 가이드 · API 레퍼런스 · 문제 해결 |
| `worker/compose_clip.py` | 무음 9:16 MP4 + 대본 → edge-tts 음성 + FFmpeg `loudnorm=I=-16` 합성 스크립트 |

## 원칙

- 유료 서비스·서버 없음 (Google Sheet + Apps Script 무료 패턴).
- 외부 자동 게시·알림 없음. 네이버 클립 발행은 사람의 수동 1탭을 유지합니다.
- 공유 동의(consent)가 `true`인 닉네임·발행 기록만 서버에 저장합니다. 실명·전화번호는 수집하지 않습니다.
