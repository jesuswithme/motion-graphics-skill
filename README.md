# motion-graphics · Claude Code 전역 스킬

어느 작업 폴더에서든 `/motion-graphics` 로 모션그래픽 소개 영상(1920×1080, 30fps MP4)을 만드는 Claude Code 사용자 단위 스킬이다.
HTML 한 파일이 시각 t 의 화면을 계산하고(seek), Chrome 이 프레임을 찍고, ffmpeg 가 소리와 합친다.
레퍼런스 선택과 스토리보드 승인은 확인 화면에서 사람이 한다. 결과는 현재 프로젝트의 `output/<id>/` 에 저장된다.

## 출처

`engine/` 은 [byungjunjang/motion-graphic-video](https://github.com/byungjunjang/motion-graphic-video) (MIT, © 2026 byungjunjang) 를 그대로 복사한 것이다. 레퍼런스·템플릿·스크립트·제작 절차는 원본과 같다.
이 저장소가 더한 것은 전역 진입점 `SKILL.md`(경로 규칙·결과물 위치) 하나다. 원본의 라이선스와 제3자 고지는 `engine/LICENSE`, `engine/THIRD_PARTY_NOTICES.md` 에 있다.

## 설치

필요한 것 · Node.js 24, Chrome(또는 Edge), ffmpeg, Python 3(+ numpy), Claude Code

```bash
git clone https://github.com/jesuswithme/motion-graphics-skill ~/.claude/skills/motion-graphics
cd ~/.claude/skills/motion-graphics/engine
npm i
node scripts/refs.mjs index        # 레퍼런스 색인 만들기 (저장소에 넣지 않는다)
```

Windows 에서는 `~` 가 `C:\Users\<사용자>` 다. Claude Code 를 다시 열면 `/motion-graphics` 가 나타난다.

## 쓰기

```
/motion-graphics https://example.com 을 소개하는 20초 영상 만들어줘
/motion-graphics 카탈로그에서 스타일부터 고를게
```

- 결과 · `<현재 프로젝트>/output/<id>/renders/video.mp4` 와 복사본 `output/<id>.mp4`
- 소리 · ElevenLabs MCP 커넥터가 있으면 내레이션·음악·효과음을 만들고, 없으면 음악·효과음을 코드로 합성한다(내레이션 없음).
- AI 일러스트 · Codex CLI 로그인이 필요하다(`engine/.claude/skills/codex-image`).

경로 규칙과 절차는 `SKILL.md` 에 있다.

## 넣지 않은 것

`engine/node_modules`, 레퍼런스 색인 `engine/references/ref-index.json`(남의 프롬프트 발췌가 들어 있다), 영상 작업물(`output/`, `engine/videos/*`)은 저장소에 넣지 않는다.
