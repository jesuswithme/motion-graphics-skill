---
name: motion-graphics
description: 어느 작업 폴더에서든 제품·서비스·채널·주제를 소개하는 모션그래픽 영상(1920×1080 30fps MP4)을 만든다. HTML seek(t) 한 파일을 Chrome 으로 프레임 촬영하고 ffmpeg 로 소리와 합친다. 레퍼런스 후보 6개(또는 카탈로그 전체)에서 사용자가 화면으로 고르고, 스토리보드를 확인 화면에서 승인받은 뒤 만든다. 결과는 현재 프로젝트의 output/ 폴더에 저장한다. "모션그래픽 만들어줘", "소개 영상", "홍보 영상", "이 링크로 영상", "카탈로그 보여줘", "스타일부터 고를게", /motion-graphics 요청과 output/<id> 영상의 수정·재렌더에 쓴다.
---

# motion-graphics (전역 스킬)

모션그래픽 제작 하네스(원본 저장소 https://github.com/byungjunjang/motion-graphic-video)를 이 폴더 안의 `engine/` 에 통째로 복사해 두었다. 레퍼런스·템플릿·스크립트·제작 절차는 원본 그대로다. 이 문서는 **어느 작업 폴더에서 불러도 같은 절차가 돌도록 경로만 바꿔 읽는 법**을 정한다.

## 0. 시작할 때 반드시 할 일

1. 아래 두 변수를 정한다. 모든 Bash 명령의 맨 앞에 붙인다(셸 상태는 명령 사이에 남지 않는다).
   ```bash
   E="$HOME/.claude/skills/motion-graphics/engine"   # 엔진 (스크립트·레퍼런스·템플릿·문서)
   P="$(pwd)"                                         # 현재 작업 프로젝트 (명령은 늘 여기서 실행)
   ```
   - Windows 절대 경로 · 엔진 `C:\Users\<사용자>\.claude\skills\motion-graphics\engine`
   - 작업 폴더는 사용자가 Claude Code 를 연 폴더다. `cd "$E"` 로 옮겨 가서 작업하지 않는다.
2. 엔진의 고정 규칙 문서 `$E/CLAUDE.md` 를 **전부** 읽는다. `## 고정 규칙` 과 `## 환경` 을 그대로 지킨다(확인 지점 두 곳, ElevenLabs 는 승인 뒤에만, 원문에서 확인한 사실만, 실존 브랜드 로고 금지, 레퍼런스 문장 베끼기 금지, 결과 보고에 확인한 것/못 한 것 구분 등).
   단, `## 카탈로그 배포` 와 "공개 저장소" 관련 줄은 원본 저장소를 관리할 때의 규칙이다. 영상 제작에는 쓰지 않는다.
3. 요청에 맞는 절차 문서를 **전부** 읽고 그 단계대로 진행한다. 단계를 건너뛰거나 순서를 바꾸지 않는다.
   - 대상만 주고 후보 추천을 원함 (기본) → `$E/.claude/skills/motion-video/SKILL.md`
   - 카탈로그에서 스타일부터 고름 → `$E/.claude/skills/motion-catalog/SKILL.md` (이어서 motion-video 의 단계를 쓴다)
   - 절차 문서가 가리키는 `references/*.md`(setup·tone-catalog·motion-rules·storyboard-template·seek-pattern·audio-*·ai-image·technique-refs)는 `$E/.claude/skills/motion-video/references/` 에 있다.

## 1. 경로 바꿔 읽기 (가장 중요)

절차 문서의 경로는 원본 저장소 루트 기준 상대 경로다. 아래 표대로 바꿔 쓴다.

| 문서에 적힌 것 | 실제로 쓰는 것 |
|---|---|
| `videos/<id>/` (영상 작업 폴더) | `output/<id>/` (현재 프로젝트 안, 상대 경로 그대로 써도 된다) |
| `scripts/…` | `"$E/scripts/…"` |
| `templates/…`, `vendor/…` | `"$E/templates/…"`, `"$E/vendor/…"` |
| `references/ref-index.json`, `references/tone-labels.json` 등 데이터 | `"$E/references/…"` (스크립트는 스스로 엔진에서 찾는다. 직접 읽을 때만 바꾼다) |
| 문서의 `references/*.md` | `"$E/.claude/skills/motion-video/references/*.md"` |
| `.claude/skills/codex-image` | 전역 `codex-image` 스킬 또는 `"$E/.claude/skills/codex-image"` |
| `python3` | Windows 에서는 `python` (Mac·Linux 는 `python3`) |
| `open <파일>` | Windows 에서는 `cmd //c start "" "<파일>"` |
| `npm i` (의존성) | `cd "$E" && npm i` — 엔진 안에 이미 설치돼 있다. 없을 때만 |
| `videos/.catalog-choice.json` (카탈로그 답) | `"$E/videos/.catalog-choice.json"` — 카탈로그 서버가 엔진 폴더에 쓴다. 받은 뒤 `output/<id>/refs/choice.json` 으로 옮긴다 |
| `videos/exp-…` 같은 실험 기록 | 원본 저장소의 과거 실험 이름이다. 찾지 않는다 |

스크립트는 모두 자기 위치로 엔진을 찾고, 영상 폴더는 인자로 받아 현재 폴더 기준으로 푼다. 그래서 **명령은 늘 `$P` 에서 실행하고, 영상 폴더 인자는 `output/<id>` 로 준다.**

```bash
# 예 (motion-video 의 명령을 바꿔 쓴 모습)
E="$HOME/.claude/skills/motion-graphics/engine"
mkdir -p output/<id>/{src,refs,renders,assets/{fonts,voice,bgm,sfx}}
cp "$E"/templates/starter/assets/fonts/* output/<id>/assets/fonts/
node "$E/scripts/run-log.mjs" output/<id> stage 1
node "$E/scripts/refs.mjs" search --tone kinetic-type 소개         # 검색·show 는 영상 폴더 인자가 없다
node "$E/scripts/refs.mjs" board output/<id>                        # 백그라운드로
node "$E/scripts/lint-storyboard.mjs" output/<id>
node "$E/scripts/storyboard.mjs" output/<id> --keyframes           # 백그라운드로
python "$E/scripts/synth.py" music output/<id> --mood tech --peak 8
node "$E/scripts/render.mjs" output/<id> --snap 1,3,5
node "$E/scripts/render.mjs" output/<id> && python "$E/scripts/mix.py" output/<id>
python "$E/scripts/look.py" output/<id>/renders/video.mp4 --out output/<id>/renders/look --expect 19 --expect-audio
```

- 화면 파일 `output/<id>/src/index.html` 은 글꼴·사진을 `../assets/` 로 읽는다. 영상 폴더 안에서 닫혀 있으므로 그대로 둔다. three.js·손그림 키트는 `"$E/vendor/…"` 에서 `output/<id>/assets/` 로 **복사**해 쓴다(엔진 경로를 HTML 에 적지 않는다).
- 확인 화면(board·storyboard)은 영상 폴더를 서버 루트로 띄운다. 답 파일 `refs/choice.json`·`storyboard-feedback.json` 은 `output/<id>/` 안에 생긴다.

## 2. 결과물

- 작업 폴더 전체 · `<현재 프로젝트>/output/<id>/` (FACTS.md · IDEA.md · STORYBOARD.md · video.json · src · assets · refs · renders)
- 최종 영상 · `output/<id>/renders/video.mp4`
- 7단계 검증이 끝나면 찾기 쉽게 한 장 더 복사한다 · `cp output/<id>/renders/video.mp4 output/<id>.mp4`
- 보고에는 두 경로를 모두 적는다.
- `output/<id>/` 에는 고객 자료와 생성 음원이 들어간다. 현재 프로젝트가 git 저장소이고 `.gitignore` 에 `output/` 이 없으면, 넣을지 사용자에게 한 줄로 제안만 한다(직접 고치지 않는다).

## 3. 엔진 관리

- 원본 저장소는 건드리지 않는다. 이 스킬은 복사본만 쓴다.
- 색인(`$E/references/ref-index.json`)을 다시 만들거나 판정을 고치는 일은 엔진 안에서 일어난다. 원본에는 반영되지 않는다.
- 원본이 업데이트되면 다시 복사한다(사용자가 요청할 때만):
  ```bash
  SRC=<원본 저장소를 받아 둔 폴더>; E="$HOME/.claude/skills/motion-graphics/engine"
  (cd "$SRC" && git pull) && (cd "$SRC" && tar --exclude=./.git --exclude=./videos --exclude=./catalog-site -cf - .) | tar -xf - -C "$E" && (cd "$E" && npm i)
  ```
  엔진의 `videos/` 에는 카탈로그 답과 레퍼런스 읽은 기록(`.refs-read.log`)만 남는다. 덮어써도 된다.
