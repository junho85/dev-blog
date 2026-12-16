---
layout: post
title: "웹툰 4컷을 Kling 4.5로 15초 애니메이션으로 만들기 - Higgsfield API v1~v7 제작기"
date: 2026-12-17
tags: ["Kling", "Higgsfield", "AI", "video-generation", "animation", "FFmpeg", "웹툰"]
image: /assets/images/2026-12-17-kling45-climax-poster.jpg
---

최근 SNS에서 만화책 컷을 **Kling 4.5**에 넣었더니 그대로 애니메이션으로 움직이는 영상들이 화제가 되고 있습니다. 마침 직접 만든 이야기 RPG **「바래지 않는 빛깔」**을 장편 소설과 연재 웹툰으로 확장하고 있던 터라, 웹툰 2화의 하이라이트인 **'먹물 허수아비 전투'** 장면을 Kling 4.5로 15초 애니메이션 티저로 만들어 보았습니다.

480p 초안(Draft)으로 7번(v1~v7) 시행착오를 거친 끝에 1080p 최종본(`1888×1072`, 24fps, 15.04초)을 확정했고, 720p 웹용(4.7MB)으로 경량화해 연재 소설 2화·연재 웹툰 2화 본문과 RPG 게임 허수아비 보스전 승리 컷신에 바로 재생되도록 넣었습니다.

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:720px;border-radius:8px;margin:1.2rem 0;">
  <iframe src="https://www.youtube.com/embed/IqvvXIzw0GU"
    title="[바래지 않는 빛깔] 제2화 먹물 허수아비 전투 — 웹툰 4컷 → Kling 4.5 15초 애니메이션 티저"
    loading="lazy" allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe>
</div>

_최종 v7을 1080p로 확정해 YouTube에 올린 15초 티저. 한국어 대사와 북·현악 배틀 BGM까지 Kling 4.5가 함께 생성했다._

> **이 영상과 음향은 Kling 4.5로 생성했습니다.** 입력 이미지는 직접 연재 중인 「바래지 않는 빛깔」 웹툰 2화의 말풍선 없는 원화 4컷을 2×2로 합쳐 사용했습니다.
{: .prompt-info }

- **연재 소설 2화에서 보기**: [바래지 않는 빛깔 제2화 「그림도 꿈을 꿀까」](https://apps.junho85.pe.kr/unfading-colors/novel.html#ep2)
- **연재 웹툰 2화에서 보기**: [바래지 않는 빛깔 웹툰 제2화](https://apps.junho85.pe.kr/unfading-colors/comic.html?edition=serial&ep=2)
- **RPG 게임에서 보기**: [바래지 않는 빛깔 게임](https://apps.junho85.pe.kr/unfading-colors/) (뒷들 허수아비 보스전 승리 직후 컷신으로 재생)

## 요약 {#tldr}

1. Start·End 프레임 두 장을 넣는 방식은 카메라가 고정되어 밋밋합니다. **말풍선 없는 액션 4컷을 2×2 만화 페이지 1장으로 합쳐 `image_url` 하나만** 넣으면 극장판처럼 컷이 전환됩니다.
2. Higgsfield API에서 `draft: true`(480p, 15초 15크레딧)로 먼저 반복 검증하고, 베스트 테이크만 `finalize-draft`(1080p, 37.5크레딧)로 확정하면 비용을 크게 줄일 수 있습니다.
3. `dynamic camera` 같은 추상어 대신 **샷마다 카메라 궤적을 하나씩**(추격 카메라, 180도 궤도 회전, 급속 줌아웃, 임팩트 프레임) 지정하고 BGM·한국어 대사를 명시해야 박진감이 살아납니다.
4. 멀티패널 입력에서는 같은 괴물이 여러 컷에 나와 AI가 배경에 복제하는 일이 잦습니다. 프롬프트 최상단과 각 구간에 **개체 수 제약(`strictly ONE single scarecrow only`)**을 못 박아 해결했습니다.

## 영상으로 보는 v1→v7 비교 제작기 {#making-video}

아래 2분 35초 영상에서는 v1(고정 카메라)부터 v2(2×2 멀티패널), v3(카메라 궤적·BGM), v5(3연타·한국어 대사), v6(허수아비 2개 복제) vs v7(최종본)까지의 실제 비교 클립을 나레이션과 함께 확인할 수 있습니다.

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:720px;border-radius:8px;margin:1.2rem 0;">
  <iframe src="https://www.youtube.com/embed/U2ULw1ssp20"
    title="웹툰 4컷을 Kling 4.5로 15초 애니메이션으로 만들기 — Higgsfield API v1→v7 실전 제작기"
    loading="lazy" allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe>
</div>

_HyperFrames와 Gemini TTS로 정리한 v1→v7 실제 비교 제작기(2분 35초)._

## 사용한 도구와 구성 {#stack}

| 역할 | 도구 | 용도 |
| --- | --- | --- |
| **영상 생성 API** | Higgsfield API (`kling-video/v4.5-preview/image-to-video`, `finalize-draft`) | 480p 초안 반복 생성(15초 = 15크레딧) → 최종 1080p 확정(37.5크레딧) |
| **실행 자동화** | Python + `higgsfield-client` | 이미지 업로드, 비동기 큐 제출·폴링, 결과 JSON·MP4 자동 다운로드 |
| **스토리보드 합성 및 웹 인코딩** | `FFmpeg` | 웹툰 2화 원화에서 액션 4컷 추출·합성(`1920×1080`), 63MB 1080p → 4.7MB 720p 변환 |
| **입력 원화** | 「바래지 않는 빛깔」 웹툰 2화 원화 | 말풍선 없는 수채화 원화(`duck2`, `cat2`, `spark2`, `stroke`) |

## 1단계. 480p 초안으로 반복하고 베스트만 1080p 확정 {#draft-finalize}

Higgsfield의 Kling 4.5 Preview API는 초안 생성과 최종 확정 엔드포인트가 짝으로 제공됩니다.

1. `kling-video/v4.5-preview/image-to-video`에 `draft: true`를 넘기면 15초 기준 **15크레딧**(약 $0.5~$0.6)으로 480p 초안을 빠르게 뽑아 구도·동작·오디오를 검증할 수 있습니다.
2. 마음에 든 초안의 `request_id`를 `kling-video/v4.5-preview/finalize-draft`의 `draft_id`로 넘기면 구도·동작·오디오를 유지한 채 **1080p(`1888×1072`)** 마스터로 렌더링합니다.

```python
import higgsfield_client as hf

# 1) 480p 초안 생성 (15초 = 15크레딧)
draft_req = hf.submit(
    "kling-video/v4.5-preview/image-to-video",
    arguments={
        "image_url": uploaded_url,
        "prompt": prompt_text,
        "duration": 15,
        "draft": True,
    },
)

# 2) 베스트 테이크만 1080p 확정 (15초 = 37.5크레딧)
final_req = hf.submit(
    "kling-video/v4.5-preview/finalize-draft",
    arguments={
        "draft_id": draft_req.request_id,
    },
)
```

이 과정 덕분에 7번(v1~v7)이나 프롬프트와 입력 컷을 고치면서도 초안 비용만 쓰고, 마지막 v7 한 번만 1080p로 확정할 수 있었습니다.

## 2단계. v1~v7 시행착오에서 얻은 5가지 노하우 {#iterations}

### Start·End 두 장의 한계 (v1) {#v1-static}

처음에는 시작 컷과 끝 컷을 둘 다 16:9 측면 풀샷으로 만들어 `image_url`과 `end_image_url`에 넣었습니다. 그랬더니 Kling 4.5가 시작과 끝 구도를 잇는 데 묶여 고정 카메라 위에서 인물들만 살짝 움직이는 단조로운 영상이 나왔습니다.

### 멀티패널 만화 페이지 1장으로 전개하기 (v2) {#v2-multipanel}

SNS에서 화제가 된 만화→애니메이션 영상들의 핵심은 **여러 컷이 배치된 만화 페이지 1장**을 `image_url`로 넣고(`end_image_url` 생략), 프롬프트에서 **"칸 테두리와 여백을 없애고 1→2→3→4컷 순서대로 16:9 전체 화면으로 전개하라"**고 지시하는 것이었습니다.

새 그림을 그릴 필요도 없었습니다. 이미 만들어 둔 웹툰 2화의 말풍선 없는 원화 4컷을 `FFmpeg`로 `1920×1080` 2×2 스토리보드 1장으로 합쳐 넣자, **원작 수채화 화풍을 그대로 유지하면서 4개 구도가 전부 전체 화면 애니메이션으로 전환**되었습니다.

![Kling 4.5에 입력한 웹툰 2화 액션 4컷 스토리보드](/assets/images/2026-12-17-kling45-storyboard-4panel.jpg){: w="1280" h="720" }
_Kling 4.5에 단일 image_url로 입력한 1920×1080 2×2 액션 스토리보드. 웹툰 2화 원화(duck2, cat2, spark2, stroke)를 FFmpeg로 합쳤다._

### 액션 컷 교체와 '1샷 1카메라 궤적' + BGM (v3) {#v3-camera}

v2에서도 여전히 움직임이 다소 얌전했습니다. 원인은 4컷 중 3컷이 정지 포즈였고, 프롬프트에 `dynamic camera` 같은 추상어만 적었기 때문입니다.

- **컷 교체**: 정지 포즈 대신 전부 동작이 진행 중인 액션 컷(`duck2` 회피 → `cat2` 허수아비 삿갓 공격 → `spark2` 붓끝 점화 → `stroke` 대각선 붉은 획 일격)으로 재구성했습니다.
- **1샷 1카메라 궤적**: 구간마다 구체적인 카메라 움직임을 하나씩 배정했습니다.
  - 0~3.5초: `handheld shaky-cam + anime speed lines` (연속 공격 회피)
  - 3.5~7초: `tight low-angle chase camera racing directly behind Nuri's back` (누리 등 뒤 고속 추격 카메라)
  - 7~11.5초: `fast crash zoom` + `Dutch-angle 180-degree orbital sweep` (붓끝 점화 → 기울어진 180도 궤도 회전)
  - 11.5~15초: `rapid dolly-out` + `brief black-and-white anime impact frame flash` (급속 줌아웃 + 임팩트 프레임)
- **배경음악(BGM)**: `No background music`을 빼고, 한국 전통 북 소리와 오케스트라 현악이 어우러진 배틀 BGM이 11.5초 일격 타이밍에 터지도록 지정했습니다.

이 변화 하나로 단조롭던 영상이 단번에 극장판 액션 작화 수준으로 뛰었습니다.

### 컷 맥락 보정, 연속 공격, 한국어 대사 (v4~v6) {#v4-v6-dialogue}

v3부터는 움직임이 살아났지만, 세부 연출에서 세 가지를 더 잡아야 했습니다.

- **원화 맥락 오해 방지 (v4)**: 2번 컷에 고양이 누리가 혼자 공중 도약하는 컷(`cat1`)을 넣었더니, 앞 컷에서 날아간 **하늘의 삿갓**을 누리가 부수는 엉뚱한 장면이 나왔습니다. 누리가 **허수아비의 삿갓을 직접 할퀴는 컷(`cat2`)**으로 바꾸고, 시작 프레임에 4분할 격자가 잠깐 비치지 않도록 `Immediately start full-screen from frame 0 with zero borders`를 추가해 해결했습니다.
- **연속 공격 지시 (v5)**: 처음에는 허수아비가 팔을 한 번만 휘두르고 멈춰 어설펐습니다. `does NOT stop after one swing—three consecutive sweeping attacks`로 3연타와 진흙탕 구르기 회피를 명시하니 긴박감이 확 살아났습니다.
- **한국어 대사 (v5~v6)**: Kling 4.5 네이티브 오디오로 누리의 **`"하늘아, 지금이야, 냐!"`**와 하늘의 절박한 외침 **`"돌려놔아아아—!!"`**까지 영상과 함께 생성했습니다.

### 멀티패널 입력의 함정 — 괴물 복제 막기 (v7) {#v7-continuity}

4컷 중 3컷에 허수아비가 등장하다 보니, v6에서는 샷이 전환되는 과정에서 배경에 허수아비가 **2개로 복제**되는 현상이 생겼습니다. 프롬프트 최상단과 각 구간에 **`CRITICAL CONTINUITY: strictly ONE single scarecrow only, NEVER two scarecrows`** 제약을 못 박은 v7에서 첫 프레임부터 격자 없이 전체 화면으로 시작하며 허수아비 1개만 깔끔하게 등장하는 최종 베스트 테이크를 얻었습니다.

![v7 최종 초안 6개 주요 시점 프레임](/assets/images/2026-12-17-kling45-v7-6shots.jpg){: w="1080" h="408" }
_v7 초안에서 뽑은 6개 시점 프레임. 3연타 회피, 누리 등 뒤 추격 카메라, 삿갓 파괴, 붓끝 점화, 붉은 일격, 먹물 소멸까지 허수아비 1개로 일관되게 이어진다._

## 3단계. 1080p 확정과 웹 경량화 배포 {#web-encoding}

v7을 `finalize-draft`로 확정하자 **3분 23초 만에 `1888×1072` 1080p 마스터(63MB)**가 완성되었습니다. 63MB 원본을 그대로 웹 페이지에 올리기에는 무거워 `FFmpeg`로 720p H.264(`+faststart`, **4.7MB**)로 경량화하고, 13초 지점 클라이맥스 프레임을 포스터 이미지(151KB)로 뽑아 연재 소설 2화·연재 웹툰 2화와 RPG 게임 허수아비 보스전 승리 컷신에 함께 넣었습니다.

```bash
ffmpeg -y -i final_1080p.mp4 \
  -vf "scale=1280:-2" -c:v libx264 -profile:v high -pix_fmt yuv420p \
  -crf 28 -maxrate 2400k -bufsize 4800k -preset slow -movflags +faststart \
  -c:a aac -b:a 128k ep2-scarecrow-teaser.mp4
```

![최종 1080p 클라이맥스 장면](/assets/images/2026-12-17-kling45-climax-poster.jpg){: w="1280" h="726" }
_13초 지점에서 추출한 최종 클라이맥스 포스터 프레임. 웹 페이지에서는 preload="metadata"와 함께 썸네일로 사용한다._

## 잘 안 될 때 {#troubleshooting}

- **Higgsfield API `400 Bad Request` (`Additional properties are not allowed` / required property)**: Kling 4.5 엔드포인트의 정확한 파라미터 이름은 끝 프레임이 `end_image_url`(`last_image_url`·`last_frame_url` 아님)이고, `finalize-draft`는 `draft_id`(`draft_request_id` 아님)입니다.
- **0번 프레임에 4분할 격자가 잠깐 보일 때**: 프롬프트 맨 앞에 `Immediately start full-screen from frame 0—never show the 2x2 comic grid or panel borders`를 명시하면 첫 프레임부터 바로 풀스크린 샷으로 시작합니다.
- **멀티패널 입력에서 같은 캐릭터·괴물이 2개 나올 때**: 여러 컷에 같은 대상이 반복 등장하면 AI가 두 개체로 오인합니다. 프롬프트 최상단과 각 타임코드 구간에 `strictly ONE single <대상> only`를 반복 명시해야 안정적입니다.
- **모바일에서 영상 로딩이 느릴 때**: 1080p 원본(63MB) 대신 `scale=1280:-2`, `-crf 28`, `-movflags +faststart`로 5MB 이하 720p 버전을 만들고 `<video preload="metadata">`와 포스터 이미지를 함께 두면 페이지 초기 로딩에 부담이 없습니다. 블로그에는 YouTube 1080p 임베드를 쓰고, 게임 컷신·소설·웹툰 안에서는 자동재생·종료 시점 제어와 화면 통일감을 위해 4.7MB 직접 `<video>`를 유지했습니다.

## 마치며 {#wrap-up}

재미있는 부수 효과도 있었습니다. 15초 애니메이션을 여러 번 돌려 보며 디렉팅하다 보니, 거꾸로 **원작 소설과 웹툰 2화의 전투 장면에서 아쉬운 점**(허수아비의 3연속 공격, 누리 특유의 `"~냐!"` 말투, 하늘의 절박한 외침)이 눈에 들어와 장편 소설 2화와 웹툰 2화 대사·연출까지 함께 다듬게 되었습니다. 게임 → 소설 → 웹툰 → 애니메이션이 서로 피드백을 주고받으며 하나의 세계관이 살아 움직이는 흥미로운 경험이었습니다.

## 참고 자료 {#references}

- [완성된 15초 애니메이션 티저 (YouTube 1080p, June Kim Apps)](https://youtu.be/IqvvXIzw0GU)
- [v1→v7 비교 제작기 설명 영상 (YouTube 1080p, June Kim World)](https://youtu.be/U2ULw1ssp20)
- [바래지 않는 빛깔 RPG 게임](https://apps.junho85.pe.kr/unfading-colors/)
- [바래지 않는 빛깔 연재 소설 제2화](https://apps.junho85.pe.kr/unfading-colors/novel.html#ep2)
- [바래지 않는 빛깔 연재 웹툰 제2화](https://apps.junho85.pe.kr/unfading-colors/comic.html?edition=serial&ep=2)
