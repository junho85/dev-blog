---
layout: post
title: "웹툰 4컷을 Kling 4.5로 15초 애니메이션으로 만들기 - Higgsfield API v1~v7 제작기"
date: 2026-12-17
tags: ["Kling", "Higgsfield", "AI", "video-generation", "animation", "FFmpeg", "웹툰"]
image: /assets/images/2026-12-17-kling45-climax-poster.jpg
---

최근 SNS에서 만화책 컷을 **Kling 4.5**에 넣었더니 그대로 애니메이션으로 움직이는 영상들이 화제가 되고 있습니다. 마침 직접 만든 이야기 RPG **"바래지 않는 빛깔"**을 장편 소설과 연재 웹툰으로 확장하고 있던 터라, 웹툰 2화의 하이라이트인 **'먹물 허수아비 전투'** 장면을 Kling 4.5로 15초 애니메이션 티저로 만들어 보았습니다.

480p 초안(Draft)으로 7번(v1~v7) 시행착오를 거친 끝에 1080p 최종본(`1888×1072`, 24fps, 15.04초)을 확정했고, 720p 웹용(4.7MB)으로 경량화해 연재 소설 2화, 연재 웹툰 2화 본문과 RPG 게임 허수아비 보스전 승리 컷신에 바로 재생되도록 넣었습니다.

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:720px;border-radius:8px;margin:1.2rem 0;">
  <iframe src="https://www.youtube.com/embed/IqvvXIzw0GU"
    title="[바래지 않는 빛깔] 제2화 먹물 허수아비 전투 - 웹툰 4컷 → Kling 4.5 15초 애니메이션 티저"
    loading="lazy" allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe>
</div>

_최종 v7을 1080p로 확정해 YouTube에 올린 15초 티저. 한국어 대사와 북, 현악 배틀 BGM까지 Kling 4.5가 함께 생성했다._

> **이 영상과 음향은 Kling 4.5로 생성했습니다.** 입력 이미지는 직접 연재 중인 "바래지 않는 빛깔" 웹툰 2화의 말풍선 없는 원화 4컷을 2×2로 합쳐 사용했습니다.
{: .prompt-info }

- **연재 소설 2화에서 보기**: [바래지 않는 빛깔 제2화 "그림도 꿈을 꿀까"](https://apps.junho85.pe.kr/unfading-colors/novel.html#ep2)
- **연재 웹툰 2화에서 보기**: [바래지 않는 빛깔 웹툰 제2화](https://apps.junho85.pe.kr/unfading-colors/comic.html?edition=serial&ep=2)
- **RPG 게임에서 보기**: [바래지 않는 빛깔 게임](https://apps.junho85.pe.kr/unfading-colors/) (뒷들 허수아비 보스전 승리 직후 컷신으로 재생)

## 요약 {#tldr}

1. Start, End 프레임 두 장을 넣는 방식은 카메라가 고정되어 밋밋합니다. **말풍선 없는 액션 4컷을 2×2 만화 페이지 1장으로 합쳐 `image_url` 하나만** 넣으면 극장판처럼 컷이 전환됩니다.
2. Higgsfield API에서 `draft: true`(480p, 15초 약 $0.74)로 먼저 반복해 보고, 마음에 든 것만 `finalize-draft`(1080p, 약 $2.96)로 확정하면 비용을 크게 줄일 수 있습니다.
3. `dynamic camera` 같은 추상어 대신 **샷마다 카메라 궤적을 하나씩**(추격 카메라, 180도 궤도 회전, 급속 줌아웃, 임팩트 프레임) 지정하고 배경음악과 한국어 대사를 명시해야 박진감이 살아납니다.
4. 멀티패널 입력에서는 같은 괴물이 여러 컷에 나와 AI가 배경에 복제하는 일이 잦습니다. 프롬프트 최상단과 각 구간에 **개체 수 제약(`strictly ONE single scarecrow only`)**을 못 박아 해결했습니다.
5. v1부터 v7까지 **실제로 넣은 이미지와 프롬프트 전문**은 [2단계](#iterations)에 모두 실었습니다.

## 영상으로 보는 v1→v7 비교 제작기 {#making-video}

아래 2분 35초 영상에서는 v1(고정 카메라)부터 v2(2×2 멀티패널), v3(카메라 궤적, BGM), v5(3연타, 한국어 대사), v6(허수아비 2개 복제) vs v7(최종본)까지의 실제 비교 클립을 나레이션과 함께 확인할 수 있습니다.

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:720px;border-radius:8px;margin:1.2rem 0;">
  <iframe src="https://www.youtube.com/embed/U2ULw1ssp20"
    title="웹툰 4컷을 Kling 4.5로 15초 애니메이션으로 만들기 - Higgsfield API v1→v7 실전 제작기"
    loading="lazy" allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe>
</div>

_HyperFrames와 Gemini TTS로 정리한 v1→v7 실제 비교 제작기(2분 35초)._

## 사용한 도구와 구성 {#stack}

| 역할 | 도구 | 용도 |
| --- | --- | --- |
| **영상 생성 API** | Higgsfield API (`kling-video/v4.5-preview/image-to-video`, `finalize-draft`) | 480p 초안 반복 생성(15초 약 $0.74) → 최종 1080p 확정(약 $2.96) |
| **실행 자동화** | Python + `higgsfield-client` | 이미지 업로드, 비동기 큐 제출과 폴링, 결과 JSON과 MP4 자동 다운로드 |
| **스토리보드 합성 및 웹 인코딩** | `FFmpeg` | 웹툰 2화 원화에서 액션 4컷 추출, 합성(`1920×1080`), 63MB 1080p → 4.7MB 720p 변환 |
| **입력 원화** | "바래지 않는 빛깔" 웹툰 2화 원화 | 말풍선 없는 수채화 원화. 최종 시트는 `duck2`, `cat2`, `spark2`, `stroke` 네 컷 |

## 1단계. 480p 초안으로 반복하고 베스트만 1080p 확정 {#draft-finalize}

Higgsfield의 Kling 4.5 Preview API는 초안 생성과 최종 확정 엔드포인트가 짝으로 제공됩니다.

1. `kling-video/v4.5-preview/image-to-video`에 `draft: true`를 넘기면 480p 초안을 빠르게 뽑아 구도, 동작, 오디오를 확인할 수 있습니다. 2026년 12월에 확인한 API 요금은 초당 $0.049라서 15초에 **약 $0.74**입니다.
2. 마음에 든 초안의 `request_id`를 `kling-video/v4.5-preview/finalize-draft`의 `draft_id`로 넘기면 구도, 동작, 오디오를 유지한 채 **1080p(`1888×1072`)** 마스터로 렌더링합니다. 초당 $0.197이라 15초에 **약 $2.96**입니다.

```python
import higgsfield_client as hf

# 1) 480p 초안 생성 (15초 약 $0.74)
draft_req = hf.submit(
    "kling-video/v4.5-preview/image-to-video",
    arguments={
        "image_url": uploaded_url,
        "prompt": prompt_text,
        "duration": 15,
        "draft": True,
    },
)

# 2) 베스트 테이크만 1080p 확정 (15초 약 $2.96)
final_req = hf.submit(
    "kling-video/v4.5-preview/finalize-draft",
    arguments={
        "draft_id": draft_req.request_id,
    },
)
```

이 과정 덕분에 7번(v1~v7)이나 프롬프트와 입력 컷을 고치면서도 초안 비용만 쓰고, 마지막 v7 한 번만 1080p로 확정할 수 있었습니다.

<style>
.wrap-prompt pre, .wrap-prompt code { white-space: pre-wrap !important; word-break: break-word; }
details { margin-bottom: 1.25rem; }
details > summary { cursor: pointer; font-weight: 600; }
</style>

## 2단계. v1~v7에 실제로 넣은 이미지와 프롬프트 {#iterations}

한국어로 "이 장면이 아쉽다"고 말하면 코딩 에이전트(Antigravity)가 영어 프롬프트로 옮겨 다시 생성하는 식으로 진행했습니다. 버전마다 **제가 한 지시, 입력 이미지, 프롬프트 전문, 결과**를 순서대로 남깁니다. 프롬프트는 API에 보낸 원문 그대로입니다.

| 버전 | 입력 이미지 | 프롬프트에서 바꾼 것 | 결과 |
| --- | --- | --- | --- |
| [v1](#v1-static) | 시작, 끝 그림 두 장 | 4구간으로 나눈 기본 연출 | 구도가 거의 그대로라 단조로움 |
| [v2](#v2-multipanel) | 웹툰 4컷 시트 A | 칸을 순서대로 전체 화면으로 펼치기 | 컷은 바뀌지만 여전히 정적 |
| [v3](#v3-camera) | 액션 위주 시트 B | 구간마다 카메라 움직임, 배경음악 | 화려해졌지만 누리가 엉뚱한 삿갓을 부숨 |
| [v4](#v4-hat) | 2번 칸을 바꾼 시트 C | 누구의 삿갓인지 명시 | 내용이 맞음. 공격이 한 번뿐이라 어설픔 |
| [v5](#v5-barrage) | 시트 C | 3연속 공격, 등 뒤 추격, 긴 외침 | 박진감이 생김. 누리 대사가 없음 |
| [v6](#v6-dialogue) | 시트 C | 한국어 대사 두 줄 | 대사는 성공. 허수아비가 두 개로 보임 |
| [v7](#v7-continuity) | 시트 C | 허수아비는 하나라고 반복 | 최종본으로 확정 |

### v1. 시작과 끝 그림 두 장 {#v1-static}

처음에는 웹툰 원화를 참고해 16:9 그림 두 장을 새로 그리고, `image_url`에 시작 그림을, `end_image_url`에 끝 그림을 넣었습니다.

![v1에 입력한 시작 그림과 끝 그림](/assets/images/2026-12-17-kling45-v1-start-end.jpg){: w="1610" h="447" }
_v1의 입력 이미지. 왼쪽이 시작(image_url), 오른쪽이 끝(end_image_url)이다._

<details markdown="1">
<summary>v1 프롬프트 전문</summary>

```text
0-4s: The hand-drawn East Asian ink-wash 2D anime scene comes alive in heavy slanting gray rain. On the left, the towering ink-soaked straw scarecrow creaks and tilts its woven bamboo hat as thick black ink drips into the gray barley. On the right, Haneul in indigo hanbok grips her wooden calligraphy brush tightly while her orange tabby cat Nuri with a red bell collar crouches alertly beside her, slow cinematic push-in. Sound: heavy rain, eerie wood creaking, gusts of wind.
4-8s: The ink-soaked straw scarecrow lunges forward, splashing black ink across the gray barley field and knocking Haneul's bamboo hat flying into the mud. The orange tabby cat Nuri leaps fiercely across the gray barley stalks and slashes the scarecrow's bamboo hat with its paws, fast lateral tracking camera. Sound: muddy splash, fierce cat yowl, bamboo ribs cracking.
8-12s: Medium close-up in the pouring rain, Haneul steps forward firmly into the mud with her wet dark braided hair and red ribbon streaming behind her, gripping her wooden calligraphy brush. Vivid glowing vermilion-crimson light ignites like a flame at the tip of her calligraphy brush, reflecting bright red in her determined eyes despite the gray rain. Sound: howling wind, warm fiery hum, her short determined shout.
12-15s: Dynamic wide shot landing on the end frame, Haneul swings her wooden calligraphy brush in a sweeping overhead arc, unleashing a blazing luminous vermilion-crimson ink slash right through the chest of the towering ink-soaked straw scarecrow. Black ink fractures and unravels into swirling black smoke as red light reflects in the muddy puddles while orange tabby cat Nuri watches from the barley. Sound: roaring brush slash, crackling fire, eerie scarecrow screech dissolving into wind.
Style: hand-drawn 2D anime, flat colors, East Asian ink-wash watercolor, clean ink linework, keep character designs, calligraphy brush, and colors consistent throughout. No background music.
```
{: .nolineno .wrap-prompt }

</details>

![v1 결과 6개 시점](/assets/images/2026-12-17-kling45-v1-shots.jpg){: w="1452" h="542" }
_v1 결과. 가운데에 얼굴을 가까이 잡은 컷이 있지만 나머지는 거의 같은 옆모습이다._

두 그림의 구도가 똑같은 측면 전신이라 영상도 그 구도에 묶였습니다. 그래서 "시작과 끝 구도에 변화가 없어서 영상도 단조롭다"고 다시 요청했습니다.

### v2. 웹툰 4컷을 한 장으로 (시트 A) {#v2-multipanel}

SNS에서 화제가 된 만화 애니메이션들은 **여러 컷이 배치된 만화 페이지 한 장**을 `image_url`로 넣고 `end_image_url`은 비워 두는 방식이었습니다. 프롬프트에서는 칸 테두리와 여백을 없애고 왼쪽 위, 오른쪽 위, 왼쪽 아래, 오른쪽 아래 순서로 전체 화면에 펼치라고 지시합니다.

새 그림은 필요 없었습니다. 웹툰 2화의 말풍선 없는 원화에서 네 컷을 골라 `FFmpeg`로 합쳤습니다.

![v2에 입력한 4컷 시트 A](/assets/images/2026-12-17-kling45-v2-sheet.jpg){: w="1280" h="720" }
_v2의 입력 이미지(시트 A). 놀란 하늘과 누리, 삿갓을 할퀴는 누리, 붓에 불이 붙은 하늘, 붉은 획._

<details markdown="1">
<summary>v2 프롬프트 전문</summary>

```text
Transform this 4-panel Korean watercolor manhwa page into a full-screen 16:9 hand-drawn 2D anime battle sequence. Immediately remove all white panel gutters and black borders so every shot fills the entire 16:9 screen. Animate the four panels in order (Top-Left, Top-Right, Bottom-Left, Bottom-Right) as four distinct dynamic full-screen anime shots:
0-3.5s (Top-Left Panel, full-screen): Heavy slanting gray rain falls over misty silver barley fields. The 15-year-old Korean girl Haneul in cobalt blue hanbok and woven bamboo hat reels back slightly in shock, staring up left as her small orange tabby cat Nuri with a red bell collar hisses fiercely on her shoulder. Slow dramatic push-in. Sound: heavy pouring rain, wind gusts, eerie wood creaking, cat hiss.
3.5-7.5s (Top-Right Panel, full-screen): Hard cut to dynamic close-up action shot. The small orange tabby cat Nuri leaps midair through the rain and fiercely slashes the ragged bamboo hat brim of the giant ink-soaked straw scarecrow, sending dry bamboo splinters and black ink droplets flying outward as the scarecrow jolts back. Fast kinetic camera movement. Sound: fierce cat yowl, sharp bamboo cracking, wet ink splashing.
7.5-11s (Bottom-Left Panel, full-screen): Hard cut to tight heroic close-up of bareheaded Haneul in the pouring rain, wet black braided hair whipping around her ink-spotted cheek, eyes glowing with reflected crimson fire as she shouts with determination. In her right hand, the tip of her slender wooden calligraphy brush ignites into a vivid vermilion flame resisting the rain, sparks drifting upward. Sound: howling wind, warm fiery hum, her fierce determined shout.
11-15s (Bottom-Right Panel, full-screen): Hard cut to sweeping low-angle wide shot from behind Haneul. With her long black braid and red ribbon flying in the wind, she swings her slender wooden calligraphy brush in a powerful sweeping arc, unleashing a dazzling luminous vermilion-crimson ink slash right across the chest of the towering ink-soaked straw scarecrow. Black ink cracks and dissolves into swirling black smoke in the gray rain. Sound: thunderous brush slash, roaring crimson flame, eerie scarecrow screech fading into rain.
Style: hand-drawn 2D anime, flat watercolor washes, delicate sepia ink linework, sakuga dynamic animation, strictly full-screen 16:9 with zero panel borders or split-screen frames, keep character designs and colors completely consistent with the source artwork. No background music.
```
{: .nolineno .wrap-prompt }

</details>

![v2 결과 6개 시점](/assets/images/2026-12-17-kling45-v2-shots.jpg){: w="1452" h="550" }
_v2 결과. 원작의 수채화 화풍을 유지하면서 네 구도가 모두 전체 화면으로 바뀌었다._

### v3. 액션 컷과 카메라 움직임, 배경음악 (시트 B) {#v3-camera}

v2도 아직 얌전했습니다. "카메라 구도를 돌려 가면서 줌인, 줌아웃도 하고 화려하게, 배경음악도 넣어 달라"고 요청했고, 이미지와 프롬프트를 함께 바꿨습니다.

- **이미지**: 서 있는 컷을 빼고 동작이 진행 중인 컷으로 바꿨습니다. 공격을 피하는 하늘, 뛰어오르는 누리, 불이 붙는 붓끝, 붉은 획입니다.
- **카메라**: `dynamic` 같은 추상어 대신 구간마다 움직임을 구체적으로 적었습니다.
  - 0~3.5초: `Fast dolly-in with handheld camera shake and anime speed lines`
  - 3.5~7.5초: `fast horizontal whip-pan and low-angle tracking camera`
  - 7.5~11초: `fast crash zoom`에 이어 `rapid 180-degree orbital camera sweep`
  - 11~15초: `rapid dolly-out`과 `black-and-white anime impact frame`
- **배경음악**: `No background music`을 빼고 `Music:` 줄을 따로 두어, 북과 현악이 11초의 일격에 맞춰 터지게 했습니다.

![v3에 입력한 4컷 시트 B](/assets/images/2026-12-17-kling45-v3-sheet.jpg){: w="1280" h="720" }
_v3의 입력 이미지(시트 B). 네 칸이 모두 동작이 진행 중인 컷이다._

<details markdown="1">
<summary>v3 프롬프트 전문</summary>

```text
Transform this 4-panel Korean watercolor manhwa action sheet into an explosive, high-energy full-screen 16:9 sakuga 2D anime battle sequence. Immediately remove all panel borders and white gutters so every shot fills the entire 16:9 screen with relentless, sweeping anime cinematography:
0-3.5s (Top-Left Panel, full-screen): Fast dolly-in with handheld camera shake and anime speed lines. In heavy slanting gray rain, the giant ink-soaked straw scarecrow swings its ragged straw arm violently across the screen with black ink spraying in smear frames. Haneul in cobalt blue hanbok ducks sharply underneath as her woven bamboo hat flies spinning upward off her head into the stormy sky. Sound: fierce rushing wind, loud whoosh, heavy rain, wet ink splatter.
3.5-7.5s (Top-Right Panel, full-screen): Hard cut to fast horizontal whip-pan and low-angle tracking camera chasing the small orange tabby cat Nuri (red bell collar, ink-tipped tail) as it launches midair across the wet silver barley stalks, curving through the rain to slash the scarecrow's bamboo hat with bursts of flying splinters and rain spray. Sound: fierce cat yowl, sharp bamboo splintering, fast whoosh.
7.5-11s (Bottom-Left Panel, full-screen): Hard cut to fast crash zoom straight onto the tip of Haneul's slender wooden calligraphy brush in the pouring rain as a dazzling vermilion-crimson flame ignites at the bristles with glowing embers; the camera then executes a rapid 180-degree orbital camera sweep around bareheaded Haneul, capturing her wet black braid and red ribbon whipping in the wind as crimson light blazes across her determined face and eyes. Sound: dramatic fiery ignition roar, rising wind, her fierce battle shout.
11-15s (Bottom-Right Panel, full-screen): Hard cut to rapid dolly-out pulling back into a dramatic low-angle wide shot from behind Haneul as she unleashes a massive diagonal sweep with her wooden calligraphy brush. A brief stark black-and-white anime impact frame flashes on contact, followed by violent camera shake as a blazing luminous vermilion-crimson ink slash tears right through the towering ink-soaked straw scarecrow, shattering it into swirling black ink smoke and glowing crimson reflections across the muddy puddles. Sound: thunderous brush slash explosion, roaring crimson fire, eerie scarecrow screech dissolving into rain.
Music: Dramatic epic anime battle soundtrack fusing traditional Korean buk drums and urgent soaring orchestral strings; tense rhythmic percussion builds from 0-7.5s, swells powerfully during the 7.5-11s orbital sweep, and explodes into a climactic orchestral drop at 11s synced with the crimson slash.
Style: high-budget 2D hand-drawn sakuga TV anime, delicate sepia ink linework, watercolor washes, dynamic anime speed lines, smear frames, impact frames, strictly full-screen 16:9 with zero panel borders, consistent character designs and colors.
```
{: .nolineno .wrap-prompt }

</details>

![v3 결과 6개 시점](/assets/images/2026-12-17-kling45-v3-shots.jpg){: w="1452" h="550" }
_v3 결과. 첫 0.7초쯤 입력 시트가 그대로 보이고(첫 번째), 누리는 날아간 하늘의 삿갓을 부순다(네 번째)._

움직임은 가장 크게 좋아졌지만 두 가지가 틀렸습니다. 영상 첫머리에 4컷 시트가 그대로 보였고, 누리가 허수아비가 아니라 **하늘의 삿갓**을 부쉈습니다. 2번 칸에 누리 혼자 뛰는 그림을 넣어서, 앞 컷에서 날아간 삿갓과 이어진 것으로 보입니다.

### v4. 누구의 삿갓인지 분명하게 (시트 C) {#v4-hat}

2번 칸을 **누리가 허수아비의 삿갓을 직접 할퀴는 컷**으로 바꿨습니다. 이 시트 C를 최종본까지 그대로 썼습니다.

![v4부터 v7까지 입력한 4컷 시트 C](/assets/images/2026-12-17-kling45-storyboard-4panel.jpg){: w="1280" h="720" }
_v4~v7의 입력 이미지(시트 C). v3과 다른 곳은 오른쪽 위 한 칸이다._

프롬프트에서는 크게 두 곳을 고쳤습니다.

- 누리의 목표를 대문자로 강조했습니다: `fiercely claws and splits the GIANT SCARECROW's ragged, ink-dripping conical bamboo hat brim`
- 시트가 보이지 않게 첫 문장을 바꿨습니다: `Immediately cut to full-screen 16:9 from the very first moment with ZERO panel borders or white gutters`

<details markdown="1">
<summary>v4 프롬프트 전문</summary>

```text
Transform this 4-panel Korean watercolor manhwa action sheet into an explosive, high-energy full-screen 16:9 sakuga 2D anime battle sequence. Immediately cut to full-screen 16:9 from the very first moment with ZERO panel borders or white gutters:
0-3.5s (Top-Left Panel, full-screen): Fast dolly-in with handheld camera shake and anime speed lines. In heavy slanting gray rain, the giant ink-soaked straw scarecrow swings its ragged straw arm violently across the screen with black ink spraying in smear frames. Haneul in cobalt blue hanbok ducks sharply underneath as her small conical bamboo hat gets knocked away into the muddy grass behind her. Sound: fierce rushing wind, loud whoosh, heavy rain, wet ink splatter.
3.5-7.5s (Top-Right Panel, full-screen): Hard cut to fast horizontal whip-pan and dynamic close-up tracking shot. The small orange tabby cat Nuri (red bell collar, ink-tipped tail) leaps high up toward the head of the towering ink-soaked straw scarecrow and fiercely claws and splits the GIANT SCARECROW's ragged, ink-dripping conical bamboo hat brim, sending broken bamboo splinters and black ink droplets exploding outward as the monstrous scarecrow recoils back in shock. Sound: fierce cat yowl, loud bamboo ribs cracking and splintering, wet ink splash.
7.5-11s (Bottom-Left Panel, full-screen): Hard cut to fast crash zoom straight onto the tip of Haneul's slender wooden calligraphy brush in the pouring rain as a dazzling vermilion-crimson flame ignites at the bristles with glowing embers; the camera then executes a rapid 180-degree orbital camera sweep around bareheaded Haneul, capturing her wet black braid and red ribbon whipping in the wind as crimson light blazes across her determined face and eyes. Sound: dramatic fiery ignition roar, rising wind, her fierce battle shout.
11-15s (Bottom-Right Panel, full-screen): Hard cut to rapid dolly-out pulling back into a dramatic low-angle wide shot from behind Haneul as she unleashes a massive diagonal sweep with her wooden calligraphy brush. A brief stark black-and-white anime impact frame flashes on contact, followed by violent camera shake as a blazing luminous vermilion-crimson ink slash tears right through the towering ink-soaked straw scarecrow, shattering it into swirling black ink smoke and glowing crimson reflections across the muddy puddles. Sound: thunderous brush slash explosion, roaring crimson fire, eerie scarecrow screech dissolving into rain.
Music: Dramatic epic anime battle soundtrack fusing traditional Korean buk drums and urgent soaring orchestral strings; tense rhythmic percussion builds from 0-7.5s, swells powerfully during the 7.5-11s orbital sweep, and explodes into a climactic orchestral drop at 11s synced with the crimson slash.
Style: high-budget 2D hand-drawn sakuga TV anime, delicate sepia ink linework, watercolor washes, dynamic anime speed lines, smear frames, impact frames, strictly full-screen 16:9 with zero panel borders, consistent character designs and colors.
```
{: .nolineno .wrap-prompt }

</details>

![v4 결과 6개 시점](/assets/images/2026-12-17-kling45-v4-shots.jpg){: w="1452" h="550" }
_v4 결과. 누리가 허수아비의 삿갓을 부순다. 앞부분의 색이 다른 버전보다 초록빛으로 나왔다._

시트 C는 이렇게 만들었습니다. 웹툰 원화 파일 하나에 네 컷이 2×2로 들어 있어서 `crop`으로 필요한 칸만 잘라 1920×1080에 배치했습니다.

```bash
ffmpeg -y -i duck.webp -i cat.webp -i spark.webp -i stroke.webp \
  -filter_complex "
    [0:v]crop=693:553:705:4,scale=926:506:force_original_aspect_ratio=increase,crop=926:506,pad=932:512:3:3:color=0x191919[p1];
    [1:v]crop=693:553:705:4,scale=926:506:force_original_aspect_ratio=increase,crop=926:506,pad=932:512:3:3:color=0x191919[p2];
    [2:v]crop=693:553:705:4,scale=926:506:force_original_aspect_ratio=increase,crop=926:506,pad=932:512:3:3:color=0x191919[p3];
    [3:v]scale=926:506:force_original_aspect_ratio=increase,crop=926:506:0:(ih-506)*0.35,pad=932:512:3:3:color=0x191919[p4];
    color=c=0xfaf8f4:s=1920x1080:d=1[bg];
    [bg][p1]overlay=20:18[b1];
    [b1][p2]overlay=968:18[b2];
    [b2][p3]overlay=20:550[b3];
    [b3][p4]overlay=968:550[out]
  " -map "[out]" -frames:v 1 sheet.png
```

### v5. 연속 공격과 등 뒤 추격 카메라 {#v5-barrage}

이미지는 그대로 두고 프롬프트만 고쳤습니다. 제가 요청한 것은 세 가지입니다.

| 요청 | 프롬프트에 들어간 문장 |
| --- | --- |
| 허수아비가 한 번만 공격하고 멈춘다. 계속되는 공격을 하늘이 가까스로 피하게 | `does NOT stop after one swing—it unleashes a rapid, ferocious barrage of three consecutive sweeping straw-arm attacks (left, right, overhead slam)` |
| 누리가 다가갈 때 카메라가 뒤에서 쫓고 허수아비가 점점 가까워지게 | `tight low-angle chase camera racing directly BEHIND the small orange tabby cat Nuri` |
| 하늘의 외침을 더 길고 절박하게 | `a long, strained, deeply desperate battle cry echoing across the storm ("Dollyeonwaaaa—!!")` |

<details markdown="1">
<summary>v5 프롬프트 전문</summary>

```text
Transform this 4-panel Korean watercolor manhwa action sheet into an intense, high-budget full-screen 16:9 sakuga 2D anime battle sequence. Immediately start full-screen 16:9 from the very first frame with ZERO panel borders or white gutters:
0-4s (Top-Left Panel, full-screen): Relentless handheld shaky-cam with frantic anime speed lines in heavy slanting gray rain. The towering ink-soaked straw scarecrow does NOT stop after one swing—it unleashes a rapid, ferocious barrage of three consecutive sweeping straw-arm attacks (left, right, overhead slam) spraying thick black ink and smear frames across the mud. Haneul in cobalt blue hanbok desperately ducks, scrambles, and rolls backward through the muddy barley field, barely escaping each lethal strike by inches as her conical bamboo hat is knocked spinning away into the rain. Sound: relentless howling wind, rapid heavy whooshes, wet mud splashes, Haneul's breathless gasps.
4-8s (Top-Right Panel, full-screen): Hard cut to an exhilarating tight low-angle chase camera racing directly BEHIND the small orange tabby cat Nuri (red bell collar, ink-tipped tail). As Nuri sprints and leaps high through the wet silver barley stalks, the camera speeds closely behind Nuri's back while the towering monstrous ink-soaked straw scarecrow looms rapidly closer and larger in front of them; Nuri rockets straight onto the giant scarecrow's head and savagely claws and rips apart the scarecrow's ragged, ink-dripping bamboo hat brim, exploding bamboo splinters and black ink droplets outward as the monster reels backward. Sound: rushing air, fierce ferocious cat yowl, loud bamboo cracking and splintering.
8-11.5s (Bottom-Left Panel, full-screen): Hard cut to a tense fast crash zoom onto the tip of Haneul's slender wooden calligraphy brush igniting into a roaring vermilion-crimson flame despite the pouring rain; the camera then whips into a tilted low-angle Dutch-angle 180-degree orbital sweep around bareheaded, rain-drenched Haneul as her wet black braid and red ribbon thrash wildly in the storm. Eyes blazing with reflected red fire and raw desperation, she plants her feet in the mud, draws her brush arm way back, and lets out a long, strained, deeply desperate battle cry echoing across the storm ("Dollyeonwaaaa—!!"). Sound: roaring fiery ignition, surging storm wind, a long desperate emotional teenage girl battle scream held for 2.5 seconds.
11.5-15s (Bottom-Right Panel, full-screen): Hard cut to a hyper-dramatic low-angle camera swooping behind Haneul and rapidly dollying out as she unleashes a full-body diagonal slash with her wooden calligraphy brush. The camera whip-pans along the blazing luminous vermilion-crimson ink arc; a stark black-and-white anime impact frame flashes violently on contact with intense camera shake as the crimson fire tears right through the towering ink-soaked straw scarecrow, detonating it into a massive vortex of swirling black ink smoke and glowing crimson reflections across the muddy puddles. Sound: thunderous fiery brush-slash explosion, crackling crimson inferno, eerie scarecrow death-screech dissolving into rain.
Music: High-stakes epic anime battle soundtrack fusing pounding Korean buk drums and urgent, soaring orchestral strings; frantic percussion drives the 0-8s chase and dodge, swells dramatically during the 8-11.5s desperate battle cry, and detonates into an explosive climactic orchestral drop at 11.5s synced with the crimson strike.
Style: high-budget 2D hand-drawn sakuga TV anime, delicate sepia ink linework, watercolor washes, dynamic anime speed lines, smear frames, impact frames, strictly full-screen 16:9 with zero panel borders, consistent character designs and colors.
```
{: .nolineno .wrap-prompt }

</details>

![v5 결과 6개 시점](/assets/images/2026-12-17-kling45-v5-shots.jpg){: w="1452" h="550" }
_v5 결과. 진흙탕에서 연속 공격을 피하고, 카메라가 누리의 등 뒤를 따라간다._

### v6. 한국어 대사 {#v6-dialogue}

v5까지는 하늘의 외침 하나만, 그것도 로마자로 적었습니다. v6에서는 웹툰에 있던 누리의 대사 "하늘아, 지금이야!"를 고양이 말투로 바꿔 넣고, 하늘의 외침도 한글로 바꿨습니다. 대사는 **한글 그대로** 적고, 말하는 순간과 목소리를 함께 묘사했습니다. 같은 대사를 `Sound:`에도 한 번 더 적었습니다.

- 누리: `shouts urgently in a lively, cute high-pitched Korean talking-cat voice: "하늘아, 지금이야, 냐!"`
- 하늘: `a long, strained, deeply desperate Korean battle scream echoing across the storm: "돌려놔아아아—!!"`

<details markdown="1">
<summary>v6 프롬프트 전문</summary>

```text
Transform this 4-panel Korean watercolor manhwa action sheet into an intense, high-budget full-screen 16:9 sakuga 2D anime battle sequence. Immediately start full-screen 16:9 from the very first frame with ZERO panel borders or white gutters:
0-4s (Top-Left Panel, full-screen): Relentless handheld shaky-cam with frantic anime speed lines in heavy slanting gray rain. The towering ink-soaked straw scarecrow does NOT stop after one swing—it unleashes a rapid, ferocious barrage of three consecutive sweeping straw-arm attacks (left, right, overhead slam) spraying thick black ink and smear frames across the mud. Haneul in cobalt blue hanbok desperately ducks, scrambles, and rolls backward through the muddy barley field, barely escaping each lethal strike by inches as her conical bamboo hat is knocked spinning away into the rain. Sound: relentless howling wind, rapid heavy whooshes, wet mud splashes, Haneul's breathless gasps.
4-8s (Top-Right Panel, full-screen): Hard cut to an exhilarating tight low-angle chase camera racing directly BEHIND the small orange tabby cat Nuri (red bell collar, ink-tipped tail). As Nuri sprints and leaps high through the wet silver barley stalks, the camera speeds closely behind Nuri's back while the towering monstrous ink-soaked straw scarecrow looms rapidly closer and larger in front of them; Nuri rockets straight onto the giant scarecrow's head and savagely claws and rips apart the scarecrow's ragged, ink-dripping bamboo hat brim, exploding bamboo splinters and black ink droplets outward as the monster reels backward. Landing nimbly, Nuri glances back toward Haneul and shouts urgently in a lively, cute high-pitched Korean talking-cat voice: "하늘아, 지금이야, 냐!" Sound: rushing air, fierce cat yowl, loud bamboo cracking and splintering, followed clearly by Nuri's Korean dialogue "하늘아, 지금이야, 냐!".
8-11.5s (Bottom-Left Panel, full-screen): Hard cut to a tense fast crash zoom onto the tip of Haneul's slender wooden calligraphy brush igniting into a roaring vermilion-crimson flame despite the pouring rain; the camera then whips into a tilted low-angle Dutch-angle 180-degree orbital sweep around bareheaded, rain-drenched Haneul as her wet black braid and red ribbon thrash wildly in the storm. Eyes blazing with reflected red fire and raw desperation, she plants her feet in the mud, draws her brush arm way back, and lets out a long, strained, deeply desperate Korean battle scream echoing across the storm: "돌려놔아아아—!!" Sound: roaring fiery ignition, surging storm wind, teenage Korean girl's long desperate emotional scream "돌려놔아아아—!!" held for 2.5 seconds.
11.5-15s (Bottom-Right Panel, full-screen): Hard cut to a hyper-dramatic low-angle camera swooping behind Haneul and rapidly dollying out as she unleashes a full-body diagonal slash with her wooden calligraphy brush. The camera whip-pans along the blazing luminous vermilion-crimson ink arc; a stark black-and-white anime impact frame flashes violently on contact with intense camera shake as the crimson fire tears right through the towering ink-soaked straw scarecrow, detonating it into a massive vortex of swirling black ink smoke and glowing crimson reflections across the muddy puddles. Sound: thunderous fiery brush-slash explosion, crackling crimson inferno, eerie scarecrow death-screech dissolving into rain.
Music: High-stakes epic anime battle soundtrack fusing pounding Korean buk drums and urgent, soaring orchestral strings; frantic percussion drives the 0-8s chase and dodge, swells dramatically during the 8-11.5s desperate battle cry, and detonates into an explosive climactic orchestral drop at 11.5s synced with the crimson strike.
Style: high-budget 2D hand-drawn sakuga TV anime, delicate sepia ink linework, watercolor washes, dynamic anime speed lines, smear frames, impact frames, strictly full-screen 16:9 with zero panel borders, consistent character designs and colors.
```
{: .nolineno .wrap-prompt }

</details>

대사는 두 줄 모두 들어갔지만 이번에는 허수아비가 두 개로 보였습니다.

![v6에서 허수아비가 두 개로 보이는 장면](/assets/images/2026-12-17-kling45-v6-two.jpg){: w="1452" h="272" }
_v6의 1.2초, 1.45초, 1.6초. 왼쪽 허수아비가 화면 밖으로 나가자마자 오른쪽에서 또 나타난다._

### v7. 허수아비는 하나 {#v7-continuity}

네 칸 중 세 칸에 허수아비가 있어 모델이 여러 개로 받아들이기 쉬운 시트입니다. 이미지는 그대로 두고, 하나뿐이라는 말을 프롬프트의 **첫머리, 각 구간, 마지막 줄**에 반복했습니다.

- 첫머리: `CRITICAL CONTINUITY: There is ONLY ONE single giant ink-soaked straw scarecrow in the entire barley field—NEVER show two scarecrows or duplicate monsters anywhere in the frame.`
- 구간 안: `The ONE towering ink-soaked straw scarecrow`, `that SAME single towering ink-soaked straw scarecrow looms rapidly closer and larger ahead (no second scarecrow)`
- 마지막 줄: `strictly ONE single scarecrow only`

<details markdown="1" open>
<summary>v7 프롬프트 전문 (최종본)</summary>

```text
Transform this 4-panel Korean watercolor manhwa action sheet into an intense, high-budget full-screen 16:9 sakuga 2D anime battle sequence. Immediately start full-screen 16:9 from the very first frame with ZERO panel borders or white gutters. CRITICAL CONTINUITY: There is ONLY ONE single giant ink-soaked straw scarecrow in the entire barley field—NEVER show two scarecrows or duplicate monsters anywhere in the frame.
0-4s (Top-Left Panel, full-screen): Relentless handheld shaky-cam with frantic anime speed lines in heavy slanting gray rain. The ONE towering ink-soaked straw scarecrow unleashes a rapid, ferocious barrage of three consecutive sweeping straw-arm attacks (left, right, overhead slam) spraying thick black ink and smear frames across the mud. Haneul in cobalt blue hanbok desperately ducks, scrambles, and rolls backward through the muddy barley field, barely escaping each lethal strike by inches as her conical bamboo hat is knocked spinning away into the rain. Sound: relentless howling wind, rapid heavy whooshes, wet mud splashes, Haneul's breathless gasps.
4-8s (Top-Right Panel, full-screen): Hard cut to an exhilarating tight low-angle chase camera racing directly BEHIND the small orange tabby cat Nuri (red bell collar, ink-tipped tail). As Nuri sprints and leaps high through the wet silver barley stalks, the camera speeds closely behind Nuri's back while that SAME single towering ink-soaked straw scarecrow looms rapidly closer and larger ahead (no second scarecrow); Nuri rockets straight onto the scarecrow's head and savagely claws and rips apart its ragged, ink-dripping bamboo hat brim, exploding bamboo splinters and black ink droplets outward as the monster reels backward. Landing nimbly, Nuri glances back toward Haneul and shouts urgently in a lively, cute high-pitched Korean talking-cat voice: "하늘아, 지금이야, 냐!" Sound: rushing air, fierce cat yowl, loud bamboo cracking and splintering, followed clearly by Nuri's Korean dialogue "하늘아, 지금이야, 냐!".
8-11.5s (Bottom-Left Panel, full-screen): Hard cut to a tense fast crash zoom onto the tip of Haneul's slender wooden calligraphy brush igniting into a roaring vermilion-crimson flame despite the pouring rain; the camera then whips into a tilted low-angle Dutch-angle 180-degree orbital sweep around bareheaded, rain-drenched Haneul as her wet black braid and red ribbon thrash wildly in the storm. Eyes blazing with reflected red fire and raw desperation, she plants her feet in the mud, draws her brush arm way back, and lets out a long, strained, deeply desperate Korean battle scream echoing across the storm: "돌려놔아아아—!!" Sound: roaring fiery ignition, surging storm wind, teenage Korean girl's long desperate emotional scream "돌려놔아아아—!!" held for 2.5 seconds.
11.5-15s (Bottom-Right Panel, full-screen): Hard cut to a hyper-dramatic low-angle camera swooping behind Haneul and rapidly dollying out as she unleashes a full-body diagonal slash with her wooden calligraphy brush. The camera whip-pans along the blazing luminous vermilion-crimson ink arc; a stark black-and-white anime impact frame flashes violently on contact with intense camera shake as the crimson fire tears right through the ONE towering ink-soaked straw scarecrow, detonating it completely into a massive vortex of swirling black ink smoke and glowing crimson reflections across the muddy puddles. Sound: thunderous fiery brush-slash explosion, crackling crimson inferno, eerie scarecrow death-screech dissolving into rain.
Music: High-stakes epic anime battle soundtrack fusing pounding Korean buk drums and urgent, soaring orchestral strings; frantic percussion drives the 0-8s chase and dodge, swells dramatically during the 8-11.5s desperate battle cry, and detonates into an explosive climactic orchestral drop at 11.5s synced with the crimson strike.
Style: high-budget 2D hand-drawn sakuga TV anime, delicate sepia ink linework, watercolor washes, dynamic anime speed lines, smear frames, impact frames, strictly full-screen 16:9 with zero panel borders, consistent character designs and colors, strictly ONE single scarecrow only.
```
{: .nolineno .wrap-prompt }

</details>

![v7 최종 초안 6개 주요 시점 프레임](/assets/images/2026-12-17-kling45-v7-6shots.jpg){: w="1080" h="408" }
_v7 결과. 3연속 공격, 누리 등 뒤 추격 카메라, 삿갓 파괴, 붓끝 점화, 붉은 일격, 먹물 소멸까지 허수아비 하나로 이어진다._

### 프롬프트를 쓰는 틀 {#prompt-template}

일곱 번을 거치며 남은 구조는 이렇습니다. 다른 만화 컷에 쓸 때는 꺾쇠 부분만 바꾸면 됩니다.

```text
Transform this 4-panel <화풍> action sheet into a full-screen 16:9 2D anime battle sequence.
Immediately start full-screen 16:9 from the very first frame with ZERO panel borders or white gutters.
CRITICAL CONTINUITY: There is ONLY ONE <괴물> ... NEVER show two.
0-4s (Top-Left Panel, full-screen): <카메라 움직임>. <누가 무엇을 하는지>. Sound: <효과음>.
4-8s (Top-Right Panel, full-screen): Hard cut to <카메라 움직임>. <동작>. <인물> shouts in <목소리 묘사>: "<한국어 대사>" Sound: <효과음>.
8-11.5s (Bottom-Left Panel, full-screen): Hard cut to ...
11.5-15s (Bottom-Right Panel, full-screen): Hard cut to ...
Music: <악기와 분위기, 몇 초에 터질지>.
Style: <선, 채색, 화풍>, strictly full-screen 16:9, consistent character designs, strictly ONE <괴물> only.
```
{: .nolineno }

## 3단계. 1080p 확정과 웹 경량화 배포 {#web-encoding}

v7을 `finalize-draft`로 확정하자 **3분 23초 만에 `1888×1072` 1080p 마스터(63MB)**가 완성되었습니다. 63MB 원본을 그대로 웹 페이지에 올리기에는 무거워 `FFmpeg`로 720p H.264(`+faststart`, **4.7MB**)로 경량화하고, 13초 지점 클라이맥스 프레임을 포스터 이미지(151KB)로 뽑아 연재 소설 2화, 연재 웹툰 2화와 RPG 게임 허수아비 보스전 승리 컷신에 함께 넣었습니다.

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
- **영상 첫머리에 4컷 시트가 잠깐 보일 때**: 프롬프트 첫머리에 `Immediately start full-screen 16:9 from the very first frame with ZERO panel borders or white gutters`를 적습니다. 그래도 완전히 막히지는 않습니다. 같은 이미지에 이 문장을 똑같이 넣은 v5는 깨끗했고 v6에서는 다시 나타났습니다. 이럴 때는 다시 생성하지 말고 앞부분만 잘라 내면 됩니다. v6은 `ffmpeg -ss 0.45 -i v6.mp4 -c:v libx264 -crf 18 -c:a aac out.mp4`로 0.45초를 잘랐습니다.
- **여러 컷 입력에서 같은 캐릭터나 괴물이 두 개 나올 때**: 프롬프트 첫머리, 각 구간, 마지막 줄에 `strictly ONE single <대상> only`처럼 하나뿐이라고 반복해서 적습니다([v7](#v7-continuity)).
- **모바일에서 영상 로딩이 느릴 때**: 1080p 원본(63MB) 대신 `scale=1280:-2`, `-crf 28`, `-movflags +faststart`로 5MB 이하 720p 버전을 만들고 `<video preload="metadata">`와 포스터 이미지를 함께 두면 페이지 초기 로딩에 부담이 없습니다. 블로그에는 YouTube 1080p 임베드를 쓰고, 게임 컷신, 소설, 웹툰 안에서는 자동재생, 종료 시점 제어와 화면 통일감을 위해 4.7MB 직접 `<video>`를 유지했습니다.

## 마치며 {#wrap-up}

재미있는 부수 효과도 있었습니다. 15초 애니메이션을 여러 번 돌려 보며 디렉팅하다 보니, 거꾸로 **원작 소설과 웹툰 2화의 전투 장면에서 아쉬운 점**(허수아비의 3연속 공격, 누리 특유의 `"~냐!"` 말투, 하늘의 절박한 외침)이 눈에 들어와 장편 소설 2화와 웹툰 2화 대사, 연출까지 함께 다듬게 되었습니다. 게임 → 소설 → 웹툰 → 애니메이션이 서로 피드백을 주고받으며 하나의 세계관이 살아 움직이는 흥미로운 경험이었습니다.

## 참고 자료 {#references}

- [완성된 15초 애니메이션 티저 (YouTube 1080p, June Kim Apps)](https://youtu.be/IqvvXIzw0GU)
- [v1→v7 비교 제작기 설명 영상 (YouTube 1080p, June Kim World)](https://youtu.be/U2ULw1ssp20)
- [바래지 않는 빛깔 RPG 게임](https://apps.junho85.pe.kr/unfading-colors/)
- [바래지 않는 빛깔 연재 소설 제2화](https://apps.junho85.pe.kr/unfading-colors/novel.html#ep2)
- [바래지 않는 빛깔 연재 웹툰 제2화](https://apps.junho85.pe.kr/unfading-colors/comic.html?edition=serial&ep=2)
