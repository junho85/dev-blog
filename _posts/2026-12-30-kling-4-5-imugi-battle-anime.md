---
layout: post
title: "웹툰 전투 장면을 75초 애니메이션으로 만들기 - Kling 4.5에 넣은 시간별 프롬프트와 고친 과정"
date: 2026-12-30
tags: ["Kling", "Higgsfield", "Lyria", "AI", "video-generation", "animation", "FFmpeg", "웹툰"]
image: /assets/images/2026-12-30-imugi-hero.jpg
---

[지난 글](/2026/12/17/kling-4-5-webtoon-to-anime-making.html)에서는 웹툰 4컷으로 15초짜리 애니메이션을 만들었습니다. 이번에는 직접 연재하는 웹툰 "바래지 않는 빛깔" 4화의 이무기 전투를 등장부터 결말까지 이어 75초로 만들었습니다.

Kling 4.5로 8초에서 15초짜리 영상 일곱 개를 먼저 만들어 이었습니다. 이어 놓고 보니 뿔, 몸통, 눈물처럼 어색한 곳이 보여서 그 부분만 다시 만들어 갈아 끼웠습니다. 배경음악은 Lyria 4로 만들었습니다.

이 글에는 **몇 초에 어떤 프롬프트를 넣었고 실제로 어떤 장면이 나왔는지**를 컷마다 나란히 싣고, [완성본을 보고 고친 과정](#review-fixes)도 고치기 전 장면과 함께 정리했습니다.

<video class="embed-video file" src="/assets/videos/2026-12-30-imugi-battle.mp4" poster="/assets/images/2026-12-30-imugi-poster.jpg" width="1280" height="720" style="height: auto" controls playsinline preload="none" aria-label="늪에서 솟은 이무기와 하늘, 바다, 누리가 싸우고 이무기가 깊은 물속으로 사라지는 75초 애니메이션"></video>
_1080p로 확정한 영상을 잘라 이은 75초 완성본. 소리가 나온다._

> **영상, 효과음, 목소리는 Kling 4.5로, 배경음악은 Lyria 4로 생성했습니다.** 입력 그림은 직접 연재하는 웹툰의 원화입니다.
{: .prompt-info }

붓으로 싸우는 **하늘**, 장대를 든 **바다**, 하늘의 고양이 **누리**가 나옵니다. 상대는 늪에 사는 **이무기**(용이 되지 못한 큰 뱀)입니다.

## 요약 {#tldr}

1. 긴 전투는 한 번에 만들지 않고 8~15초씩 나눠 만든 뒤 이었습니다. 마음에 안 드는 장면만 다시 만들 수 있습니다.
2. 프롬프트에는 **몇 초에 카메라가 어디 있고, 무엇이 어느 방향으로 움직이고, 무슨 소리가 나는지**를 적었습니다. "극적으로"라고만 쓰면 원하는 장면이 나오지 않습니다.
3. 앞 영상의 프레임 한 장을 다음 영상의 시작 그림으로 넣으면 같은 괴물이 자연스럽게 이어집니다.
4. 얼굴이나 몸통이 틀어지면 안 되는 구간은 **첫 그림과 끝 그림을 모두** 넣었습니다. 어색한 자리만 3초짜리로 만들어 갈아 끼우면 초안 한 개에 약 0.15달러가 듭니다.
5. 영상을 만들 때는 음악을 빼고, 순서를 정한 다음 음악을 따로 만들어 맞췄습니다.
6. 초안과 1080p 확정, 음악, 그림까지 모두 약 37달러가 들었습니다.

## 만든 순서 {#process}

1. 웹툰 원화에서 장면에 맞는 컷을 골라 한 장(시트)으로 합칩니다.
2. 시간별 프롬프트를 쓰고 Higgsfield API로 480p 초안을 만듭니다.
3. 프레임을 펼쳐 사람과 괴물의 수, 방향, 대사를 확인합니다.
4. 쓸 구간만 프레임 단위로 잘라 잇습니다.
5. 이어진 영상의 시각에 맞춰 음악을 만들어 입힙니다.
6. 처음부터 끝까지 보면서 어색한 곳을 찾고, 그 자리만 짧게 다시 만들어 갈아 끼웁니다.
7. 마음에 들면 초안을 1080p로 확정하고 같은 편집을 그대로 적용합니다.

| 장면 | 입력 그림 | 만든 길이 | 완성본에서의 위치 |
| --- | --- | --- | --- |
| [1. 등장](#rise) | 시트, 고친 그림 | 15초, 3초 3개 | 0:00~0:13 |
| [2. 바다의 방어](#shield) | 시트, 고친 그림 | 14초, 3초, 4초 | 0:13~0:25 |
| [3. 누리의 활약](#nuri) | 시트, 고친 그림 | 14초, 3초 | 0:25~0:34, 0:45~0:46 |
| [4. 누리에게 다가오는 이무기](#looming) | 앞 장면의 프레임, 고친 그림 | 8초, 3초 4개 | 0:34~0:45 |
| [5. 바다의 장대](#pole) | 시트, 고친 그림 | 15초, 3초 | 0:46~0:51, 1:12~1:15 |
| [6. 하늘의 공격](#strike) | 시트, 고친 그림 | 15초, 3초 | 0:51~1:00 |
| [7. 결말](#ending) | 앞 장면의 프레임, 고친 그림 | 10초 2개, 5초 | 1:00~1:12 |

모든 프롬프트에는 시간별 지시 말고도 같은 내용이 들어갑니다.

- **개수와 생김새**: `Exactly ONE cat and exactly ONE giant black serpent`처럼 몇 명이 나오는지와 옷, 흉터, 색을 적습니다. 시트의 칸마다 이무기가 있으면 여러 마리로 늘어나기 쉽기 때문입니다.
- **소리**: 음악은 빼고 효과음과 대사만 적습니다.
- **그림체**: 얇은 먹선, 회청색 수채, 종이 결, 3D처럼 보이지 않게 할 것을 적습니다.

<style>
.wrap-prompt pre, .wrap-prompt code { white-space: pre-wrap !important; word-break: break-word; }
details { margin-bottom: 1.25rem; }
details > summary { cursor: pointer; font-weight: 600; }
</style>

## 시간별 프롬프트와 실제 장면 {#scenes}

소제목의 시각은 **나온 영상에서 그 컷이 실제로 보이는 때**입니다. 프롬프트에 적은 시각과 조금씩 어긋납니다. **(다시 만든 컷)**이라고 적은 곳은 따로 만든 짧은 영상 안에서의 시각입니다. 영어 문장은 API에 보낸 프롬프트에서 그대로 옮긴 핵심 구절이고, 전문은 장면마다 접어 두었습니다.

### 1. 등장 {#rise}

하늘 혼자 늪에 들어섰다가 이무기와 마주치는 장면입니다. 물속 그림자, 하늘의 눈, 솟구침, 몸통, 포효, 넘어짐을 컷 여섯 개로 나눴습니다.

이무기의 크기를 보여 주려고 몸 전체를 한 화면에 담지 않고 그림자, 등, 머리를 차례로 보여 주게 했습니다.

![등장 장면에 넣은 입력 그림. 웹툰 원화 여섯 컷을 한 장으로 합친 시트](/assets/images/2026-12-30-imugi-b1-sheet.jpg){: w="1200" h="675" }
_`image_url`에 넣은 그림. 웹툰 원화 여섯 컷을 한 장으로 합친 시트이다._

#### 1.7~3초. 물속 그림자

검은 수면 아래로 화면보다 긴 그림자가 미끄러져 옵니다.

> a gigantic winding shadow glides under the surface toward the viewer, far longer than the frame, its body bending in slow S-curves

![물속 그림자 장면의 처음, 중간, 끝 프레임. 검은 수면 아래로 화면보다 긴 그림자가 미끄러져 온다](/assets/images/2026-12-30-imugi-b1-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 3~4.5초. 하늘의 눈

카메라를 완전히 멈추고 눈만 크게 잡습니다.

> Hard cut to an extreme close-up of Haneul's eyes; the camera is completely still.

![하늘의 눈 장면의 처음, 중간, 끝 프레임. 카메라를 완전히 멈추고 눈만 크게 잡는다](/assets/images/2026-12-30-imugi-b1-2.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

큰 장면 앞에 멈춘 컷을 두면 다음 컷이 더 크게 느껴집니다.

#### 4.5~7.5초. 솟구침

수면이 부풀다 터지고 이무기가 곧장 위로 솟습니다. 머리가 솟아오른 뒤부터는 [털을 지워](#fix-fur) 다시 만든 3초를 이었습니다.

> The water in front of her bulges and explodes, and the serpent's head bursts straight up out of it

![솟구침 장면의 처음, 중간, 끝 프레임. 수면이 부풀다 터지고 이무기가 곧장 위로 솟는다](/assets/images/2026-12-30-imugi-b1-3.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 7.5~10.5초. 꿈틀거리는 몸통

몸통이 서로 엇갈려 미끄러지며 하늘을 에워쌉니다.

> thick coils heave, twist and slide over each other, rolling up out of the water and diving back in

![꿈틀거리는 몸통 장면의 처음, 중간, 끝 프레임. 몸통이 서로 엇갈려 미끄러지며 하늘을 에워싼다](/assets/images/2026-12-30-imugi-b1-4.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

"꿈틀거린다" 한마디 대신 몸이 어떻게 움직이는지 동사로 풀어 적었습니다.

#### 0~2.6초. 포효 (다시 만든 컷)

포효가 안개와 물보라의 충격파로 보입니다.

> It roars with the jaws held wide open. Rings of mist and spray burst past the camera, the reeds are blown flat

![포효 장면의 처음, 중간, 끝 프레임. 포효가 안개와 물보라의 충격파로 보인다](/assets/images/2026-12-30-imugi-b1-5.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 0.3~2.6초. 넘어지는 하늘 (다시 만든 컷)

포효에 밀려 물에 넘어집니다. 이무기의 뒤통수 너머로 하늘을 내려다봅니다.

> The serpent is in the near foreground, seen from behind and above, between the camera and the girl

![넘어지는 하늘 장면의 처음, 중간, 끝 프레임. 이무기의 머리 너머로 하늘이 물에 넘어진다](/assets/images/2026-12-30-imugi-b9-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

처음에는 이무기가 하늘의 등 뒤에 있었습니다. [고친 과정](#fix-where)에서 설명합니다.

<details markdown="1">
<summary>등장 프롬프트 전문 (15초)</summary>

```text
Transform this 6-panel Korean watercolor manhwa action sheet into the terrifying opening of a full-screen 16:9 hand-drawn 2D anime battle. Start full-screen 16:9 on the first shot from the very first frame, with zero panel borders, gutters or split screen; never show the sheet itself and never zoom into it. The sheet shows six separate shots divided by white gutters; they are different moments, never one combined scene. The sheet is only a reference for characters, creature, props, colors and drawing style.
CONTINUITY: Exactly ONE giant black serpent (an imugi: smooth hornless head, long whiskers, no legs, dark wet scales with dull blue light only in the gaps between them, pale blue-white eyes) and exactly ONE girl in the whole sequence. Haneul, the girl, 15: cobalt blue hanbok jacket with cream cuffs, stained cream apron over a dark skirt, long black braid with a red ribbon, completely clean cheeks without any scar, one bamboo brush in her hand. No other people or animals. The serpent lives under the water: it always comes up out of the water in front of her and its body always stays connected to the water; nothing ever flies in from outside the frame. Setting: a misty gray reed marsh at dusk, black water, pale overcast sky.
0-3s (top-left upper strip, full-screen): High view looking down on still black water between reeds; the camera drifts forward very slowly. Everything is silent and motionless. Then a gigantic winding shadow glides under the surface toward the viewer, far longer than the frame, its body bending in slow S-curves; rings spread and the reeds tremble one after another. Sound: near silence, one drop, a very low rumble growing.
3-4.5s (top-left lower strip, full-screen): Hard cut to an extreme close-up of Haneul's eyes; the camera is completely still. A strand of hair stops moving. Her pupils shrink as a dark shape rises in their reflection. Sound: her breath catches, then total silence.
4.5-7.5s (top-center panel, full-screen): Hard cut to a very low shot at water level behind tiny Haneul; the camera whips upward to follow. The water in front of her bulges and explodes, and the serpent's head bursts straight up out of it, climbing higher and higher with a column of white water streaming off its neck. At the top the motion drops into slow motion for a moment, drops hanging in the air, the head black against the pale sky. Sound: a colossal eruption of water, then muffled slow-motion quiet.
7.5-10.5s (top-right panel, full-screen): Hard cut to a wide shot; the camera glides sideways along the body. The serpent writhes: thick coils heave, twist and slide over each other, rolling up out of the water and diving back in, muscles rippling under wet scales, waves crashing off them, until the coils form a closing ring around small Haneul in the middle. Blue light runs along the gaps between the scales. Sound: heavy wet sliding, scales grinding like stones, surging water.
10.5-13s (bottom-left panel, full-screen): Hard cut to a low front view of the head; the camera pushes in slowly. The head sinks down out of the mist toward the viewer, water dripping from its whiskers, the eyes flare pale blue, then the jaws snap open and it roars. The roar sends a visible shock wave of mist and spray at the camera and flattens every reed. Sound: a deep inhale, then a deafening roar.
13-15s (bottom-right panel, full-screen): Hard cut to Haneul from slightly above; the camera drops down with her. Hit by the wind of the roar, she staggers backward, slips and falls into the shallow water, still gripping her brush, one hand reaching out, eyes locked on the thing above her. Sound: her short gasp, a splash, ringing quiet.
Audio: marsh wind, water, the serpent and her breath only. No music. No spoken words. No text, no subtitles.
Style: hand-drawn 2D animation in exactly the same style as the sheet: thin sepia ink linework, muted gray-blue watercolor washes, visible paper grain, bold ink-splash water, smear frames on fast motion, flat 2D shading with no 3D render look, face exactly as drawn in the sheet, strictly full-screen 16:9, strictly ONE serpent.
```
{: .nolineno .wrap-prompt }

</details>

### 2. 바다의 방어 {#shield}

넘어진 하늘에게 이무기가 달려들고 바다가 장대로 막아섭니다. 앞부분에 이무기가 엉뚱하게 날아오는 문제가 있어 2.5초부터 썼습니다. [다시 만든 장면](#remake)에서 설명합니다.

![바다의 방어 장면에 넣은 입력 그림. 웹툰 원화를 합친 시트](/assets/images/2026-12-30-imugi-b2-sheet.jpg){: w="1200" h="675" }
_`image_url`에 넣은 그림. 웹툰 원화를 합친 시트이다._

#### 0~1.5초. 하늘이 본 아가리 (다시 만든 컷)

누워 있는 하늘의 눈으로 아가리가 내려옵니다.

> The jaws plunge straight down at the camera, faster and faster, opening wider and wider.

![하늘이 본 아가리 장면의 처음, 중간, 끝 프레임. 누워 있는 하늘의 눈으로 아가리가 내려온다](/assets/images/2026-12-30-imugi-b2-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 0.2~3.5초. 장대로 막는 바다 (다시 만든 컷)

뛰어든 바다가 장대로 턱을 막아 냅니다.

> 0.7s: The serpent's jaws slam down onto the pole and stop dead. Mud and water burst up on both sides, the pole bows, his knees sink into the water.

![장대로 막는 바다 장면의 처음, 중간, 끝 프레임. 뛰어든 바다가 장대로 턱을 막아 낸다](/assets/images/2026-12-30-imugi-b2-2.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

부딪치는 시각까지 초로 적었습니다.

#### 7.5~11.5초. 대사

버티면서 외칩니다.

> Through gritted effort he shouts in Korean, in a deep, rough, strong young man's voice, urgent but steady: "떨지 마! 내 등을 믿어, 하늘아!"

![대사 장면의 처음, 중간, 끝 프레임. 버티면서 외친다](/assets/images/2026-12-30-imugi-b2-3.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

그냥 서서 말하게 하면 화면이 멈춥니다. 버티면서 외치게 했더니 떨림이 살아 있습니다.

#### 11.5~14초. 눈빛이 바뀌는 하늘

겁먹은 얼굴이 단단해집니다.

> Her lips close, her brows set, and her dark brown eyes turn steady and determined.

![눈빛이 바뀌는 하늘 장면의 처음, 중간, 끝 프레임. 겁먹은 얼굴이 단단해진다](/assets/images/2026-12-30-imugi-b2-4.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

<details markdown="1">
<summary>바다의 방어 프롬프트 전문 (14초)</summary>

```text
Transform this 5-panel Korean watercolor manhwa action sheet into an intense full-screen 16:9 hand-drawn 2D anime battle sequence. Start full-screen 16:9 from the very first frame with zero panel borders, gutters or split screen. The sheet shows five separate shots divided by white gutters; they are different moments, never one combined scene, and the white gutters never appear in the video. The sheet is only a reference for characters, creature, props, colors and drawing style.
CONTINUITY: Exactly ONE giant black serpent (an imugi: smooth hornless head, long whiskers, no legs, dark scales with dull blue light only in the gaps between them, pale eyes), exactly ONE young man and exactly ONE girl in the whole sequence. Bada, the young man: tanned, square jaw, pale off-white cloth headband, dark navy clothes, one thin old scar on his own LEFT cheek only (the right side of the picture in the top-right panel), his other cheek clean, one long wooden boat pole that stays in one piece and in both his hands. Haneul, the girl, 15: cobalt blue hanbok jacket, stained cream apron, long black braid with a red ribbon, completely clean cheeks, empty hands. No other people or animals. Bada first appears at 4s and is not in the first two shots. From 4s on the positions never change: the serpent attacks from above and in front, Bada stands in the middle facing it, Haneul is on the ground behind his back. Setting: a misty gray reed marsh at dusk, knee-deep black water, spray thrown up by the serpent falling like rain.
0-2.5s (top-left panel, full-screen): Low wide shot from behind Haneul at knee height; the camera starts close behind her back and pulls quickly backward, shaking, as the mud rises. The serpent's huge tail sweeps across the marsh and throws up a towering wall of mud right in front of Haneul, cutting off her escape. She recoils, slips, and falls backward into the black water. Sound: deep whoosh, heavy wall of mud and water, her short gasp.
2.5-4s (bottom-left panel, full-screen): Hard cut to Haneul's point of view, lying on her back; the camera is locked on the ground and looks straight up, only the serpent moves. The one serpent's open jaws plunge straight down at the camera, growing until the dark throat fills the frame. Sound: low rumbling roar rising fast.
4-7.5s (tall center panel, full-screen): Hard cut to a low wide shot from behind Haneul's shoulder, her head and braid in the lower left foreground; the camera is locked until the impact, jolts back once on it, then creeps slowly forward. The shot opens with Bada already in mid-stride, sliding in from the right between her and the serpent with the pole rising in both hands. At 5s the jaws slam down onto the pole and stop. The pole bows, his knees sink, water bursts outward in a ring, and he holds. Sound: splashing steps, one massive wooden impact at 5s, oak creaking under strain.
7.5-11.5s (top-right panel, full-screen): Hard cut to a tight low-angle close-up of Bada from the front, the pole crossing the top of the frame; the camera pushes slowly in from his shoulders to his face and trembles with the strain. Arms trembling under the pole, water running down his face, eyes on the serpent above. Through gritted effort he shouts in Korean, in a deep, rough, strong young man's voice, urgent but steady: "떨지 마! 내 등을 믿어, 하늘아!" His mouth moves only for these words. Sound: his voice close and clear, creaking oak underneath.
11.5-14s (bottom-right panel, full-screen): Hard cut to a close-up of Haneul on the ground looking up toward him, seen from slightly above; the camera is completely still, in contrast to the shots before. Her frightened, shaking breath slows. Her lips close, her brows set, and her dark brown eyes turn steady and determined. Hold on that look until the last frame. Sound: her breathing settles, one low heartbeat.
Audio: marsh wind, water, creaking wood and the voices only. No music. No text, no subtitles.
Style: hand-drawn 2D animation in exactly the same style as the sheet: thin sepia ink linework, muted gray-blue watercolor washes, visible paper grain, smear frames on fast motion, flat 2D shading with no 3D render look, faces exactly as drawn in the sheet, strictly full-screen 16:9, strictly ONE serpent.
```
{: .nolineno .wrap-prompt }

</details>

### 3. 누리의 활약 {#nuri}

고양이 누리가 이무기의 콧등을 할퀴고 놀려서 시선을 끕니다. 할퀸 뒤 땅에 내려와 대사를 시작할 때까지가 길어서, 그 사이는 편집에서 4배속으로 줄였습니다.

![누리의 활약 장면에 넣은 입력 그림. 웹툰 원화를 합친 시트](/assets/images/2026-12-30-imugi-b3-sheet.jpg){: w="1200" h="675" }
_`image_url`에 넣은 그림. 웹툰 원화를 합친 시트이다._

#### 0~2.5초. 붓을 쥐는 손

떨리던 손이 붓을 꽉 쥐고 온기가 번집니다.

> A warm orange glow pulses once between her fingers and lights the mist.

![붓을 쥐는 손 장면의 처음, 중간, 끝 프레임. 떨리던 손이 붓을 꽉 쥐고 온기가 번진다](/assets/images/2026-12-30-imugi-b3-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 2.5~4.5초. 뛰어드는 누리

갈대에서 튀어나와 날아갑니다.

> Nuri bursts out of the reeds and leaps through the air from left to right, front paws stretched forward

![뛰어드는 누리 장면의 처음, 중간, 끝 프레임. 갈대에서 튀어나와 날아간다](/assets/images/2026-12-30-imugi-b3-2.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 0~2.3초. 할퀴기 (다시 만든 컷)

앞발을 한 번 휘둘러 흉터 네 줄을 남깁니다.

> The paw leaves four thin pale parallel claw lines on the smooth scales, a few pale flakes fly off.

![할퀴기 장면의 처음, 중간, 끝 프레임. 앞발을 한 번 휘둘러 흉터 네 줄을 남긴다](/assets/images/2026-12-30-imugi-b3-3.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

동작은 한 컷에 하나만 넣었습니다.

#### 6.9~10.4초. 약 올리기

등을 세우고 이무기를 놀립니다.

> in a bright, high-pitched, childlike voice, cheeky and fearless: "이쪽이야! 약 오르지, 냐!"

![약 올리기 장면의 처음, 중간, 끝 프레임. 등을 세우고 이무기를 놀린다](/assets/images/2026-12-30-imugi-b3-4.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

<details markdown="1">
<summary>누리의 활약 프롬프트 전문 (14초)</summary>

```text
Transform this 5-panel Korean watercolor manhwa action sheet into an intense full-screen 16:9 hand-drawn 2D anime battle sequence. Start full-screen 16:9 on the first shot from the very first frame, with zero panel borders, gutters or split screen; never show the sheet itself and never zoom into it. The sheet shows 5 separate shots divided by white gutters; they are different moments, never one combined scene. The sheet is only a reference for characters, creature, props, colors and drawing style.
CONTINUITY: Exactly ONE giant black serpent (an imugi: smooth hornless head, long whiskers, no legs, dark scales with dull blue light only in the gaps between them, pale blue-white eyes) and exactly ONE cat in the whole sequence. Nuri, the cat: small orange tabby, darker orange stripes, white front paws, black tail tip, dark red collar with one small brass bell, always normal cat size and on four legs. In the first shot only the hand and blue sleeve of Haneul are visible; no human appears in any later shot. No other people or animals. Screen direction never changes: the serpent is on the left, Nuri lands on the right, and the serpent turns from left to right after him. Setting: the same misty gray reed marsh at dusk, knee-deep black water, pale overcast sky, spray thrown up by the serpent.
0-2.5s (top-left panel, full-screen): Tight close-up of Haneul's fist, seen slightly from below; the camera pushes in slowly and steadily toward her fingers. Her trembling fingers close firmly around the bamboo brush and the trembling stops. A warm orange glow pulses once between her fingers and lights the mist. Sound: one deep heartbeat, her steady breath, distant creaking oak.
2.5-4.5s (top-center panel, full-screen): Hard cut to a side view at reed height; the camera tracks fast from left to right beside him. Nuri bursts out of the reeds and leaps through the air from left to right, front paws stretched forward, claws out, drops flying off his fur. Sound: reeds snapping, his bell, one fierce cat yowl with no words.
4.5-6.5s (top-right panel, full-screen): Hard cut to a close shot from behind Nuri's shoulder, the serpent's huge snout filling the right side of the frame; the camera jolts once on the hit. In one single swipe his white front paw rakes across the snout and leaves four thin pale scratches. The serpent's eye snaps toward him and it jerks its head back. Sound: sharp scratch, a short angry hiss.
6.5-10.5s (bottom-left panel, full-screen): Hard cut to a low wide shot at cat height, slow push-in toward Nuri. He is standing on all four paws on the flattened reeds on the right, back arched, tail high, facing the serpent whose head looms in the mist on the left. His tail lashes and he hops half a step back while he taunts it in Korean, in a bright, high-pitched, childlike voice, cheeky and fearless: "이쪽이야! 약 오르지, 냐!" His mouth moves only for these words. Sound: his voice close and clear, his bell, a low growl far behind.
10.5-14s (bottom-right panel, full-screen): Hard cut to a very wide low shot; the camera pans slowly from left to right with the serpent's head. The serpent rears up and swings its head away toward tiny Nuri on the grassy bank on the right, and its long scaled flank is left wide open in the foreground on the left. The gaps between the flank scales shimmer dull blue. Hold on the exposed flank until the last frame. Sound: a heavy body sliding through water, a deep roar.
Audio: marsh wind, water, the bell, the serpent and the voice only. No music. No text, no subtitles.
Style: hand-drawn 2D animation in exactly the same style as the sheet: thin sepia ink linework, muted gray-blue watercolor washes, visible paper grain, smear frames on fast motion, flat 2D shading with no 3D render look, faces exactly as drawn in the sheet, strictly full-screen 16:9, strictly ONE serpent.
```
{: .nolineno .wrap-prompt }

</details>

### 4. 누리에게 다가오는 이무기 {#looming}

시트 대신 바로 앞 장면의 끝 무렵 프레임 한 장을 시작 그림으로 넣었습니다. 그래서 같은 고양이와 같은 이무기가 끊기지 않고 이어집니다.

![누리에게 다가오는 이무기 장면에 넣은 입력 그림. 누리가 이무기를 놀리는 영상에서 뽑은 프레임 한 장](/assets/images/2026-12-30-imugi-b7-start.jpg){: w="900" h="506" }
_`image_url`에 넣은 그림. 누리가 이무기를 놀리는 영상에서 뽑은 프레임 한 장이다._

#### 0.1~1.45초. 등 뒤로 도는 카메라

누리 꼬리를 돌아 등 뒤로 내려갑니다.

> The camera sinks to the ground and swings in one smooth quarter circle around his tail until it is directly behind him at cat height.

![등 뒤로 도는 카메라 장면의 처음, 중간, 끝 프레임. 누리 꼬리를 돌아 등 뒤로 내려간다](/assets/images/2026-12-30-imugi-b7-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 0~2.3초. 정면으로 다가오는 머리 (다시 만든 컷)

물에 닿을 듯 낮춘 머리가 점점 커져 누리를 내려다봅니다.

> Its neck is one single massive column, always as thick as its head is wide

![정면으로 다가오는 머리 장면의 처음, 중간, 끝 프레임. 낮춘 머리가 점점 커져 누리를 내려다본다](/assets/images/2026-12-30-imugi-b10-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

무섭다고 쓰지 않고 거리, 크기, 그림자가 어떻게 변하는지 적었습니다. 목의 굵기를 적은 까닭은 [부풀어 오른 몸통](#fix-neck)에서 설명합니다.

#### 0.3~1.8초. 눈으로 다가가는 카메라 (다시 만든 컷)

멈춘 이무기의 눈으로 카메라가 곧장 다가갑니다.

> A single continuous camera push-in. The serpent does not move at all; only the camera moves.

![눈으로 다가가는 카메라 장면의 처음, 중간, 끝 프레임. 전신에서 눈 하나까지 다가간다](/assets/images/2026-12-30-imugi-b11-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

동공이 조여드는 동안 소리와 음악을 비웠습니다. 끝부분은 [편집으로 이은 줌](#fix-zoom)입니다.

#### 1.9~2.6초. 포효 (다시 만든 컷)

눈에서 빠르게 빠져나오는 사이에 입이 벌어집니다.

> its jaws tear open, wider and wider, straight above the cat, strings of water stretching between the long fangs

![포효 장면의 처음, 중간, 끝 프레임. 눈에서 빠져나오며 입이 벌어진다](/assets/images/2026-12-30-imugi-b13-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 0~3초. 내리꽂히는 아가리 (다시 만든 컷)

벌어진 입이 화면을 가득 채웁니다.

> the open jaws grow until the black throat and the fangs fill the picture

![내리꽂히는 아가리 장면의 처음, 중간, 끝 프레임. 벌어진 입이 화면을 채운다](/assets/images/2026-12-30-imugi-b14-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 6.4~7.8초. 옆으로 피하는 누리

마지막 순간에 누리가 옆으로 피하고 빈 땅에 이무기가 부딪칩니다.

> At the very last instant Nuri springs high and sideways out of the frame to the right.

![옆으로 피하는 누리 장면의 처음, 중간, 끝 프레임. 누리가 빠져나가고 먹물이 튄다](/assets/images/2026-12-30-imugi-b7-5.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

<details markdown="1">
<summary>누리에게 다가오는 이무기 프롬프트 전문 (8초)</summary>

```text
Continue this exact hand-drawn 2D anime frame, full-screen 16:9, starting from this very image with the same cat, the same serpent, the same marsh and the same drawing style. It is the most frightening moment of the battle: a tiny cat alone in front of a monster as big as a hill.
CONTINUITY: Exactly ONE cat and exactly ONE giant black serpent. Nuri, the cat: small orange tabby, darker orange stripes, white front paws, black tail tip, dark red collar with one small brass bell, always real cat size and on four legs, closed mouth, never speaks. The serpent (an imugi): smooth hornless head, long whiskers, no legs, no ears, dark scales with dull blue light only in the gaps, pale blue-white eyes, four thin pale claw scratches across its snout. Next to its head the cat is no bigger than one of its teeth. No people, no other animals. Nuri is never hurt or touched.
0-1.5s (one continuous take): Nuri has just finished taunting and closes his mouth. The camera sinks to the ground and swings in one smooth quarter circle around his tail until it is directly behind him at cat height. Now we see Nuri only from behind, small and dark orange at the bottom center: his back, his ears, his raised tail. Far in front of him, straight ahead, the serpent's head hangs in the mist, facing us. Sound: his bell rings once, then the wind stops and everything goes quiet.
1.5-4.5s (same take, camera low behind Nuri, creeping closer to his back): The serpent comes straight at Nuri and at the lens. First only two pale eyes light up in the mist. Then the huge head lowers almost to the water like a hunting animal and glides forward without a sound, slowly, pushing a dark wave ahead of it, the mist parting on both sides. It gets faster and bigger every moment until its head and neck fill the whole sky above Nuri and its shadow slides over him and swallows all the light. The reeds bend toward us in its breath, water drips from its jaw around him. Nuri's back arches, all his fur stands up and his tail puffs thick, his ears press flat, one hind paw slides half a step back, but he does not run. Sound: a deep growl growing until the ground trembles, dripping water, his bell shaking faintly.
4.5-5.3s (hard cut, full-screen): Extreme close-up of one giant pale eye of the serpent; the tiny orange cat is reflected in it. The black pupil snaps into a thin slit. Sound: sudden total silence, one heartbeat.
5.3-8s (hard cut back to the low view from behind Nuri): The jaws tear open right above him, rows of long wet fangs and a black throat filling the entire frame, and the head strikes down at him like a falling rock. At the very last instant Nuri springs high and sideways out of the frame to the right. The jaws slam shut on the empty reeds exactly where he stood; the camera is hit by a violent shake and black mud, torn reeds and water burst over the lens until the picture is almost completely dark. Sound: a tearing roar, the crash of the jaws, an explosion of mud and water.
Audio: wind, water, the bell and the serpent only. No music. No voices, no words. No text, no subtitles.
Style: hand-drawn 2D animation exactly like the image: thin sepia ink linework, muted gray-blue watercolor washes, visible paper grain, smear frames on fast motion, bold black ink splashes, flat 2D shading with no 3D render look, no blood.
```
{: .nolineno .wrap-prompt }

</details>

### 5. 바다의 장대 {#pole}

누리에게 정신이 팔린 이무기의 옆구리에 바다가 장대를 꽂습니다. 처음에는 하늘의 공격과 마무리까지 이 15초에 모두 넣었는데, 하늘의 공격이 밋밋해서 앞의 6초 정도와 맨 끝 컷만 남겼습니다.

![바다의 장대 장면에 넣은 입력 그림. 웹툰 원화를 합친 시트](/assets/images/2026-12-30-imugi-b4-sheet.jpg){: w="1200" h="675" }
_`image_url`에 넣은 그림. 웹툰 원화를 합친 시트이다._

#### 0.7~2.5초. 지금이다!

고개를 홱 돌리며 외칩니다.

> Gripping his pole, he snaps his head to the left and shouts in Korean, in a deep, rough, strong young man's voice: "지금이다!"

![지금이다! 장면의 처음, 중간, 끝 프레임. 고개를 홱 돌리며 외친다](/assets/images/2026-12-30-imugi-b4-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 0.6~1.9초. 도약 (다시 만든 컷)

장대를 창처럼 겨누고 날아가 온몸의 무게로 찌릅니다.

> He thrusts with both arms and his whole weight, straight along the line of the pole.

![도약 장면의 처음, 중간, 끝 프레임. 장대를 창처럼 겨누고 날아가 찌른다](/assets/images/2026-12-30-imugi-b4-2.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

처음 영상에서는 장대를 휘두르는 방향과 꽂히는 방향이 달랐습니다. [고친 과정](#fix-pole)에서 설명합니다.

#### 4.5~6초. 벌어진 틈

비늘 사이가 벌어지고 푸른빛이 샙니다.

> The pole tip slams in between two huge scales and pries them apart; the gap opens and blue light leaks out.

![벌어진 틈 장면의 처음, 중간, 끝 프레임. 비늘 사이가 벌어지고 푸른빛이 샌다](/assets/images/2026-12-30-imugi-b4-3.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

<details markdown="1">
<summary>바다의 장대 프롬프트 전문 (15초)</summary>

```text
Transform this 6-panel Korean watercolor manhwa action sheet into an intense full-screen 16:9 hand-drawn 2D anime battle sequence. Start full-screen 16:9 on the first shot from the very first frame, with zero panel borders, gutters or split screen; never show the sheet itself and never zoom into it. The sheet shows 6 separate shots divided by white gutters; they are different moments, never one combined scene. The sheet is only a reference for characters, creature, props, colors and drawing style.
CONTINUITY: Exactly ONE giant black serpent (an imugi: smooth hornless head, long whiskers, no legs, dark scales with dull blue light only in the gaps between them, pale blue-white eyes), exactly ONE young man, exactly ONE girl and exactly ONE cat in the whole sequence. Bada, the young man: tanned, square jaw, loose wet black hair, pale off-white cloth headband, dark navy clothes, one thin old scar on his own LEFT cheek only; it is visible when he faces left (top-left panel), and his cheek is clean when he faces right (top-center panel). One long wooden boat pole that stays in one piece. Haneul, the girl, 15: cobalt blue hanbok jacket with cream cuffs, stained cream apron, long black braid with a red ribbon, completely clean cheeks without any scar; one bamboo brush in her right hand, a small bundle of brushes at her waist. Nuri, the cat: small orange tabby, darker orange stripes, white front paws, black tail tip, dark red collar with one small brass bell, always normal cat size and on four legs; he appears only in the last shot. No other people or animals. Setting: the same misty gray reed marsh at dusk, knee-deep black water, pale overcast sky, spray thrown up by the serpent. In the last shot the mist has lifted and the sky is pale gold.
0-2.5s (top-left panel, full-screen): Close-up of Bada from chest height, the camera pushes in quickly. Gripping his pole, he snaps his head to the left and shouts in Korean, in a deep, rough, strong young man's voice: "지금이다!" His mouth moves only for these words. Sound: his voice close and clear, water dripping.
2.5-4.5s (top-center panel, full-screen): Hard cut to a low side view; the camera follows him from left to right. Already in mid-leap over the water, Bada flies from left to right with the pole raised in both hands and drives its tip down at the serpent's flank on the right with his whole weight. Sound: a burst of water, his short effort cry with no words.
4.5-6s (top-right panel, full-screen): Hard cut to an extreme close-up of the scales; the camera is locked and jolts once on the hit. The pole tip slams in between two huge scales and pries them apart; the gap opens and blue light leaks out. Sound: one massive crack.
6-10s (bottom-left panel, full-screen): Hard cut to a wide side view, Haneul on the left and the towering flank on the right; the camera rushes sideways with her from left to right, stops dead as the stroke lands, then pulls back slowly to show the whole flank breaking. She dashes in from the left and with one single downward sweep of her brush paints a thick burning vermilion stroke straight into the open gap. The stroke blazes, glowing cracks race through the scales, and the black shell shatters into flying dark flakes of ink. Her eyes are calm and focused, her mouth closed. Sound: a rushing brush stroke, a rising burning hum, then shattering like stone and glass.
10-12s (bottom-center panel, full-screen): Hard cut to a wide low shot, the camera locked and shaking. The one serpent, its shell broken, collapses straight down into the marsh and sinks, and a towering column of dark water shoots up where it fell. The serpent does not come back. Sound: its last fading roar, one enormous splash, then water falling like rain.
12-15s (bottom-right panel, full-screen): Hard cut to a quiet medium shot; the camera is completely still. The water is calm. Haneul kneels on the wet ground with the brush resting in her hand, breathes out slowly, and her shoulders drop. Beside her on the right Nuri squeezes his eyes shut and shakes the water off his front paw. She turns her eyes to him with a faint relieved smile. Hold until the last frame. Sound: her long breath, the last drops, his small bell, soft wind.
Audio: marsh wind, water, wood, the serpent, the bell and the voices only. No music. No text, no subtitles.
Style: hand-drawn 2D animation in exactly the same style as the sheet: thin sepia ink linework, muted gray-blue watercolor washes, visible paper grain, smear frames on fast motion, flat 2D shading with no 3D render look, faces exactly as drawn in the sheet, strictly full-screen 16:9, strictly ONE serpent.
```
{: .nolineno .wrap-prompt }

</details>

### 6. 하늘의 공격 {#strike}

가장 공을 들인 장면입니다. 15초를 하늘의 공격 하나에 모두 썼습니다. 달리는 하늘을 뒤에서 쫓던 카메라가 옆으로 돌아 나오고, 하늘이 뛰어올라 붓을 내리긋습니다.

![하늘의 공격 장면에 넣은 입력 그림. 웹툰 원화를 합친 시트](/assets/images/2026-12-30-imugi-b5-sheet.jpg){: w="1200" h="675" }
_`image_url`에 넣은 그림. 웹툰 원화를 합친 시트이다._

#### 0.5~3초. 등 뒤 추격

무릎 높이에서 등 뒤를 바짝 쫓습니다.

> The camera chases Haneul from directly behind at knee height, close to her back, shaking with every step.

![등 뒤 추격 장면의 처음, 중간, 끝 프레임. 무릎 높이에서 등 뒤를 바짝 쫓는다](/assets/images/2026-12-30-imugi-b5-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 3~5초. 옆으로 도는 카메라

끊지 않고 옆모습으로 돌아 나옵니다.

> the camera, still racing at her speed, swings around her right side in one smooth quarter circle until it runs beside her in a full side view

![옆으로 도는 카메라 장면의 처음, 중간, 끝 프레임. 끊지 않고 옆모습으로 돌아 나온다](/assets/images/2026-12-30-imugi-b5-2.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

컷을 나누지 않으려고 `ONE continuous take without a cut`이라고도 적었습니다.

#### 0.5~2.5초. 붓끝의 불꽃 (다시 만든 컷)

달려오는 얼굴 앞에서 붓끝이 붉게 터집니다.

> extreme close-up, she screams one long fierce battle cry with no words, brows drawn down hard, eyes locked on her target

![붓끝의 불꽃 장면의 처음, 중간, 끝 프레임. 달려오는 하늘의 얼굴 앞에서 붓끝이 붉게 터진다](/assets/images/2026-12-30-imugi-b15-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

처음 영상에서는 하늘이 울고 있었습니다. [고친 과정](#fix-tears)에서 설명합니다.

#### 6.5~8.7초. 도약과 획

가장 높은 곳에서 잠깐 느려졌다가 내리긋습니다.

> at the highest point the motion drops into slow motion for a moment, drops of water and red ink hanging in the air around her, then snaps back to full speed

![도약과 획 장면의 처음, 중간, 끝 프레임. 가장 높은 곳에서 잠깐 느려졌다가 내리긋는다](/assets/images/2026-12-30-imugi-b5-4.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 8.65~8.9초. 흑백 전환

닿는 순간만 흑백 그림이 됩니다.

> On contact the picture flips for an instant into a stark black-and-white ink drawing with only the stroke in red, then returns to color.

![흑백 전환 장면의 처음, 중간, 끝 프레임. 닿는 순간만 흑백 그림이 된다](/assets/images/2026-12-30-imugi-b5-5.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

0.1초쯤 나오는 장면입니다. 붉은색까지 빠져 완전한 흑백으로 나왔습니다.

<details markdown="1">
<summary>하늘의 공격 프롬프트 전문 (15초)</summary>

```text
Transform this 5-panel Korean watercolor manhwa action sheet into the spectacular climax of a full-screen 16:9 hand-drawn 2D anime battle. Start full-screen 16:9 on the first shot from the very first frame, with zero panel borders, gutters or split screen; never show the sheet itself and never zoom into it. The sheet shows five separate shots divided by white gutters; they are different moments, never one combined scene. The sheet is only a reference for characters, creature, props, colors and drawing style.
CONTINUITY: Exactly ONE giant black serpent (an imugi: smooth hornless head, long whiskers, no legs, dark scales with dull blue light only in the gaps between them, pale blue-white eyes) and exactly ONE girl in the whole sequence. Haneul, the girl, 15: cobalt blue hanbok jacket with cream cuffs, stained cream apron over a dark skirt, long black braid with a red ribbon, completely clean cheeks without any scar, one bamboo brush in her right hand, a small bundle of brushes at her waist. No other people or animals. The serpent is as big as a hill compared to her. A narrow open wound between two scales in its flank glows blue: that is her target. There is no red color anywhere until 5s. Setting: a misty gray reed marsh at dusk, shallow black water, pale overcast sky.
0-5s (top-left panel for her pose from behind, full-screen, ONE continuous take without a cut): The camera chases Haneul from directly behind at knee height, close to her back, shaking with every step. She sprints desperately through the shallow water toward the serpent's towering flank, water exploding under her feet, braid and apron whipping back, reeds slapping past the lens. At 2s she stumbles, nearly falls, catches herself with one hand and runs even harder. From 3s the camera, still racing at her speed, swings around her right side in one smooth quarter circle until it runs beside her in a full side view: she now runs from left to right, body leaning far forward, teeth clenched, eyes wide and fixed on the glowing wound. Sound: fast splashing steps, her ragged desperate breathing, a pounding heartbeat.
5-6.5s (top-center panel, full-screen): Hard cut to a close-up of her face and her right hand from the front, the camera pushing in fast. She throws the brush arm forward and screams one long fierce battle cry with no words, tears of effort at the corners of her eyes. The brush tip bursts into burning vermilion ink that lights her face. Sound: her raw battle cry, a roaring ignition.
6.5-9s (top-right panel, full-screen): Hard cut to a dramatic low side view, the camera rising with her. She leaps high from left to right and spins once with the brush; at the highest point the motion drops into slow motion for a moment, drops of water and red ink hanging in the air around her, then snaps back to full speed as she slashes down with her whole body. The brush leaves one gigantic sweeping vermilion stroke, a blazing crescent of ink many times taller than she is, with splashes of black and red ink trailing behind it, and it crashes straight into the glowing wound. On contact the picture flips for an instant into a stark black-and-white ink drawing with only the stroke in red, then returns to color. Sound: a rushing brush stroke, muffled quiet at the top, then one deep impact.
9-12.5s (bottom-left panel, full-screen): Hard cut to a very wide low shot of the whole serpent; the camera pulls back and up to keep its entire body in frame. From the wound the vermilion fire races outward through every gap between the scales, coil after coil, along the full length of the body, down to the tail and up the neck to the head, until the entire serpent is a glowing net of red-gold cracks that lights up the marsh and the clouds. It arches up to the sky and roars; its eyes flare white, then go dark. For half a second everything freezes in silence. Sound: crackling fire spreading, a rising hum, its last long roar, then sudden silence.
12.5-15s (bottom-right panel for its coils in the water, full-screen): Same wide view, the camera locked and then hit by a strong shake. The whole body bursts at once from head to tail into thousands of black ink flakes and glowing red embers; what is left collapses into the marsh, a ring-shaped shock wave flattens the reeds, and a towering column of dark water rises. Embers and drops drift down as the light fades. The serpent is gone. Sound: an enormous shattering blast, a deep boom rolling across the marsh, then water falling like rain.
Audio: marsh wind, water, her breath and cry, the serpent and the effects only. No music. No spoken words. No text, no subtitles.
Style: hand-drawn 2D animation in exactly the same style as the sheet: thin sepia ink linework, muted gray-blue watercolor washes with vermilion as the only strong color, visible paper grain, bold ink-splash effects, smear frames on fast motion, flat 2D shading with no 3D render look even while the camera moves around her, face exactly as drawn in the sheet, strictly full-screen 16:9, strictly ONE serpent, no blood.
```
{: .nolineno .wrap-prompt }

</details>

### 7. 결말 {#ending}

하늘의 붓이 닿은 직후의 프레임을 시작 그림으로 넣어 이어 만들었습니다. 이무기의 머리에 있던 뿔은 그림에서 먼저 지웠습니다([뿔을 지운 과정](#fix-horn)). 소설에서 이무기는 죽지 않습니다. 탁한 기운만 깨져 나가고 깊은 물속으로 사라집니다.

![결말 장면에 넣은 입력 그림. 하늘의 공격 영상에서 뽑아 뿔을 지운 프레임 한 장](/assets/images/2026-12-30-imugi-b8-start.jpg){: w="900" h="506" }
_`image_url`에 넣은 그림. 하늘의 공격 영상에서 뽑아 뿔을 지운 프레임이다._

#### 0~5초. 온몸으로 번지는 불길 (다시 만든 컷)

상처에서 시작한 불길이 머리까지 번지고, 껍질에 금이 갑니다.

> The flames shrink to a few small wisps and the light concentrates into bright red-gold cracks that branch over the whole dark shell, brighter and brighter. The shell stays whole.

![온몸으로 번지는 불길 장면의 처음, 중간, 끝 프레임. 상처에서 시작한 불길이 온몸으로 번지고 껍질에 금이 간다](/assets/images/2026-12-30-imugi-b8-1.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

번지는 순서를 적고 카메라를 뒤로 빼서 몸 전체가 보이게 했습니다.

#### 4.8~5.8초. 깨져 나가는 껍질 (다시 만든 컷)

탁한 껍질만 깨져 떨어지고 그 아래의 몸은 멀쩡합니다.

> the thin black crust cracks and comes crashing off from the head down along the neck and every coil

![깨져 나가는 껍질 장면의 처음, 중간, 끝 프레임. 불길이 꺼지며 껍질이 떨어지고 깨끗한 몸이 드러난다](/assets/images/2026-12-30-imugi-b8-2.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 6.6~8.5초. 물속으로 (다시 만든 컷)

지친 이무기가 머리부터 늪으로 들어갑니다.

> The head goes under first, then the long neck and the coils slide after it one by one, clearly seen, until the tail tip slips below the surface.

![물속으로 장면의 처음, 중간, 끝 프레임. 이무기가 머리부터 늪으로 들어간다](/assets/images/2026-12-30-imugi-b8-3.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

뒤의 두 컷은 먼저 만든 결말 영상에서 가져왔습니다. 이무기의 머리가 보이지 않아 그대로 쓸 수 있었습니다.

#### 5.4~7.4초. 물기둥

검은 물기둥이 솟았다 쏟아집니다.

> a towering column of black water shoots up high above the reeds, hangs for a moment, and collapses as heavy rain

![물기둥 장면의 처음, 중간, 끝 프레임. 검은 물기둥이 솟았다 쏟아진다](/assets/images/2026-12-30-imugi-b6-3.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

#### 7.5~9.2초. 멀어지는 그림자

물결 아래로 그림자가 사라집니다.

> Deep below the surface the long dim shadow of the living serpent glides away and fades into the depth.

![멀어지는 그림자 장면의 처음, 중간, 끝 프레임. 물결 아래로 그림자가 사라진다](/assets/images/2026-12-30-imugi-b6-4.jpg){: w="1332" h="248" }
_실제 결과. 왼쪽부터 컷의 처음, 중간, 끝이다._

<details markdown="1">
<summary>결말 프롬프트 전문 (다시 만든 10초)</summary>

```text
Continue this exact hand-drawn 2D anime frame, full-screen 16:9, starting from this very image with the same serpent, the same marsh and the same drawing style. It is the turning point of a battle: a burning brush stroke has just struck the wound in the serpent's flank.
CONTINUITY: Exactly ONE giant water serpent, the same one as in the image from start to end: same size, same long coiled body. Its head is the plain head of a giant python: a smooth, rounded, bare skull covered in flat scales, two long thin whiskers at the snout, pale blue-white eyes. The top of the head and the back of the neck are one smooth unbroken curve from every angle, also in side view and while it glows. It has no horns, no ears, no crest and no legs. The serpent is NOT killed and its body NEVER breaks, bursts, dissolves or loses any part. The red glow runs only through a thin crust of murky black corruption stuck on top of its scales, like dried mud. Only that crust breaks. Under it the living serpent is whole and unhurt, with clean dark blue-gray scales. No people, no other animals.
0-3.3s (one very wide low shot of the whole serpent; the camera pulls back and up to keep its entire body and its whole head in frame): From the small wound the vermilion fire races outward through every gap between the scales, coil after coil, along the full length of the body, down to the tail and up the neck to the smooth round head, until the entire serpent is a glowing net of red-gold cracks that lights up the marsh and the clouds. It lifts its head to the sky and roars. Sound: crackling fire spreading, a rising hum, one last long roar.
3.3-5.3s (same wide shot, camera slowly pushing in): For an instant everything freezes in silence. Then the thin black crust cracks and comes crashing off from the head down along the neck and every coil, falling in sheets and shards into the water like a collapsing roof of tiles, black smoke tearing away in the wind. The whole serpent stays standing in full view the entire time, the red glow gone, its clean wet blue-gray scales now visible, its eyes calm and tired. Sound: a sharp crack, then a long clattering cascade of breaking shell and splashes, a hiss of smoke.
5.3-6.5s (same wide shot, camera still): The exhausted serpent, whole and clean, sways and lowers its smooth round head with one low breath. Water drips from its jaw. Sound: a low weary groan, dripping water.
6.5-9s (same wide shot, the camera tilts down with the fall): It arches over and plunges head first into the deep water in the middle of the marsh. The head goes under first, then the long neck and the coils slide after it one by one, clearly seen, until the tail tip slips below the surface. Sound: a huge heavy splash, rushing water.
9-10s (same wide shot, camera still): Only empty dark water and swaying reeds where it went down. Sound: water closing, quiet.
Audio: water, wind, fire, the serpent and the effects only. No music. No voices. No text, no subtitles.
Style: hand-drawn 2D animation exactly like the image: thin ink linework, muted gray-blue watercolor washes with vermilion as the only strong color, visible paper grain, bold ink-splash effects, flat 2D shading, no 3D render look, no blood, no explosion of the body.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>먼저 만든 결말 프롬프트 전문 (10초, 물기둥부터 사용)</summary>

```text
Continue this exact hand-drawn 2D anime frame as the end of a battle, full-screen 16:9, starting from this very image with the same serpent, the same marsh and the same drawing style.
CONTINUITY: Exactly ONE giant serpent, the same one as in the image from start to end: same head, same size, same long coiled body. It is NOT killed and its body NEVER breaks, bursts, dissolves or loses any part. The glowing red-cracked layer is only a thin crust of murky black corruption stuck on top of its scales, like dried mud. Only that crust breaks. Under it the living serpent is whole and unhurt, with clean dark blue-gray scales. No people, no other animals.
0-3s (one continuous wide shot, camera slowly pushing in and rising along the neck): The red light flares once, then the thin black crust cracks and comes crashing off from the head down along the neck and every coil, falling in sheets and shards into the water like a collapsing roof of tiles, black smoke tearing away and thinning out in the wind. The whole serpent stays standing in full view the entire time, its clean blue-gray scales now visible and wet, the red glow gone, its eyes no longer blazing but calm and tired. Sound: a sharp crack, then a long clattering cascade of breaking shell and splashes, a hiss of smoke.
3-5.5s (same wide view, the camera pulls back and tilts down with the fall): The exhausted serpent sways, lets out one low breath, arches over and plunges head first into the deep water in the middle of the marsh. Its head goes under first, then the long neck and the coils slide after it one by one, clearly seen, until the tail tip slips below the surface. Sound: a low weary groan, then a huge heavy splash.
5.5-7.5s (low angle at water level, the camera shaking): Where it went down, a towering column of black water shoots up high above the reeds, hangs for a moment, and collapses as heavy rain, waves flattening the reeds. Sound: a deep boom, then water pouring down.
7.5-10s (high view looking down at the water, slow drift upward, very calm): Wide ripples spread over dark water. Deep below the surface the long dim shadow of the living serpent glides away and fades into the depth. The mist begins to thin and soft pale light returns. Sound: last drops, quiet water, a light wind in the reeds.
Audio: water, wind, the serpent and the effects only. No music. No voices. No text, no subtitles.
Style: hand-drawn 2D animation exactly like the image: thin ink linework, muted gray-blue watercolor washes, visible paper grain, bold ink-splash effects, flat 2D shading, no 3D render look, no blood, no explosion of the body.
```
{: .nolineno .wrap-prompt }

</details>

## 통째로 다시 만든 장면 {#remake}

처음부터 마음에 들게 나온 것은 아닙니다. 네 장면은 연출이 아쉬워서 8초에서 15초 분량을 새로 만들었습니다.

### 왼쪽에서 날아온 이무기 {#fix-rise}

수면이 부풀어 물속에서 나올 것 같더니, 이무기가 갑자기 왼쪽 공중에서 날아왔습니다. 새 프롬프트에는 물이 부푸는 자리와 솟는 방향을 이어서 적고, 몸통이 꿈틀거리는 컷을 따로 넣었습니다.

![이무기 등장 장면의 처음 결과와 고친 결과 비교](/assets/images/2026-12-30-imugi-cmp-rise.jpg){: w="1338" h="382" }
_위는 왼쪽에서 검은 몸이 날아든 처음 결과, 아래는 부푼 물에서 곧장 솟는 새 결과다._

### 누리를 무섭게 느끼게 하는 카메라 {#fix-looming}

처음에는 이무기를 멀리 옆에서 보여 주어 누리가 위험해 보이지 않았습니다. 카메라를 누리 등 뒤, 고양이 눈높이까지 내리고 이무기가 화면 쪽으로 다가오게 했습니다. 작은 등과 하늘을 가린 머리가 한 화면에 있으니 크기 차이가 바로 보입니다.

![누리와 이무기 장면의 처음 결과와 고친 결과 비교](/assets/images/2026-12-30-imugi-cmp-looming.jpg){: w="1338" h="382" }
_위는 멀리 옆에서 본 처음 결과, 아래는 누리 등 뒤에서 본 새 결과다._

### 밋밋했던 하늘의 공격 {#fix-strike}

처음에는 하늘이 붓을 대는 모습을 옆에서만 보여 주었고, 금도 상처 근처에서 시작해 옆구리만 보였습니다. 새 영상에서는 등 뒤 추격, 옆으로 도는 카메라, 얼굴, 도약, 온몸으로 번지는 불길을 차례로 보여 줍니다. 길이도 6초 정도에서 15초로 늘렸습니다.

![하늘의 공격 장면의 처음 결과와 고친 결과 비교](/assets/images/2026-12-30-imugi-cmp-strike.jpg){: w="1338" h="382" }
_위는 옆에서만 본 처음 결과, 아래는 카메라가 하늘을 쫓아가는 새 결과다._

### 원작과 달랐던 결말 {#fix-ending}

프롬프트에 몸 전체가 깨져 흩어진다고 적어서 이무기가 터져 죽었습니다. 소설에서는 탁한 기운만 깨지고 이무기는 살아서 물속으로 사라집니다. 프롬프트를 쓰기 전에 원작 문장을 다시 읽지 않은 탓입니다. 새 프롬프트에는 껍질과 몸을 나눠 적고, 살아 있는 몸이 물에 들어가는 순서를 적었습니다.

![결말 장면의 처음 결과와 고친 결과 비교](/assets/images/2026-12-30-imugi-cmp-ending.jpg){: w="1338" h="382" }
_위는 몸이 터져 버린 처음 결과, 아래는 껍질만 깨지고 물속으로 들어가는 새 결과다._

## 완성본을 보고 고친 장면 {#review-fixes}

일곱 개를 이어서 처음부터 끝까지 여러 번 보니, 장면을 하나씩 볼 때는 몰랐던 문제가 여덟 가지 보였습니다. 결말만 10초를 다시 만들었고, 나머지는 어색한 자리만 짧게 갈아 끼웠습니다.

방법은 거의 같습니다.

1. 문제가 있는 구간의 앞뒤 프레임을 뽑습니다.
2. 이미지 모델(Muse Image 2)로 틀린 부분만 고칩니다. 한 장에 약 0.01달러입니다.
3. 고친 그림을 `image_url`(첫 그림)과 `end_image_url`(끝 그림)에 넣고 짧게 만듭니다. 대부분 가장 짧은 길이인 3초면 됩니다.
4. 앞뒤 영상과 이어지는 프레임만 골라 끼웁니다.

![포효 장면에 넣은 첫 그림과 끝 그림. 입을 다문 이무기와 입을 벌린 이무기](/assets/images/2026-12-30-imugi-b13-pair.jpg){: w="1200" h="335" }
_포효 장면에 넣은 첫 그림(왼쪽)과 끝 그림(오른쪽). 목의 굵기와 누리의 자리가 같다._

첫 그림과 끝 그림이 같은 장소와 구도면 모델은 그 사이의 움직임만 채웁니다. 대신 **끝 그림에 틀린 부분이 남아 있으면 영상에도 그대로 나옵니다.** 돈을 쓰기 전에 두 그림을 나란히 놓고 보는 것이 좋습니다.

### 없어야 할 뿔 {#fix-horn}

소설의 이무기는 뿔이 없는데, 하늘의 공격 장면부터 뿔이 보였습니다. 시트에 넣은 웹툰 원화 한 컷에 뿔이 그려져 있었습니다. 결말은 그 영상의 프레임에서 이어 만들어서 뿔도 함께 따라왔습니다.

시작 그림에서 뿔을 지우고 결말 10초를 다시 만들었습니다. 프롬프트에는 뿔이 없다고만 적지 않고 머리가 어떤 모양인지 적었습니다.

> The top of the head and the back of the neck are one smooth unbroken curve from every angle, also in side view and while it glows.

![이무기의 뿔을 지우기 전과 지운 뒤 비교](/assets/images/2026-12-30-imugi-fix-horn.jpg){: w="1332" h="506" }
_위는 머리에 뿔이 있는 처음 결과, 아래는 뿔을 지운 그림에서 다시 만든 결과다._

### 등 뒤에 있던 이무기 {#fix-where}

하늘이 이무기를 보고 넘어지는 컷인데 이무기가 하늘의 등 뒤에 떠 있었습니다. 프롬프트에 이무기가 어디 있는지 적지 않은 탓입니다. 이무기의 뒤통수 너머로 하늘을 보는 그림을 새로 그려 시작 그림으로 넣고, 서로의 위치를 적었습니다. 아래는 그때 넣은 문장이고, 뒤에 털을 지우면서 이 컷을 한 번 더 만들었습니다.

> It is IN FRONT of her and she faces it the whole time. Nothing is ever behind her except empty reed marsh.

![하늘이 넘어지는 장면을 고치기 전과 고친 뒤 비교](/assets/images/2026-12-30-imugi-fix-where.jpg){: w="1332" h="506" }
_위는 이무기가 등 뒤에 있는 처음 결과, 아래는 이무기와 마주 보는 새 결과다._

### 부풀어 오른 몸통 {#fix-neck}

이무기가 정면으로 다가올 때 목이 머리의 세 배까지 넓어져서 몸통이 두 개인 것처럼 보였습니다. 목을 얇게 그려 보았더니 이번에는 너무 가늘었고, 머리만큼 굵은 목이 가장 자연스러웠습니다.

프롬프트에 굵기를 적는 것만으로는 부족했습니다. 굵기를 맞춘 그림을 첫 그림과 끝 그림에 모두 넣었을 때 끝까지 한 줄기로 나왔습니다. 끝 그림에 부푼 몸통이 남아 있던 영상은 뒤로 갈수록 다시 넓어져서 쓰지 못했습니다.

![이무기의 부푼 몸통을 고치기 전과 고친 뒤 비교](/assets/images/2026-12-30-imugi-fix-neck.jpg){: w="1332" h="506" }
_위는 머리 뒤로 몸통이 넓게 퍼진 처음 결과, 아래는 머리만큼 굵은 목 한 줄기로 이어진 새 결과다._

### 갑자기 나오는 눈 {#fix-zoom}

처음에는 이무기가 다가오다가 눈 클로즈업으로 바로 바뀌어서 갑작스러웠습니다. 카메라가 눈까지 다가가는 영상을 새로 만들었는데, 전신 그림과 눈 그림의 눈 모양이 달라서 바뀌는 자리에 눈이 두 개로 겹쳐 보였습니다.

그 뒤는 영상을 더 만들지 않고 편집으로 이었습니다.

1. 줌 영상에서 확대되는 중심과 속도를 OpenCV로 측정합니다.
2. 겹쳐 보이기 직전 프레임에서 눈 부분을 잘라 키우고, 같은 구도 그대로 선명하게 다시 그립니다.
3. 측정한 중심과 속도로 계속 확대하면서 새로 그린 눈으로 서서히 바꿉니다.

![눈 그림을 만든 순서. 줌 영상의 마지막 프레임, 잘라 키운 눈, 다시 그린 눈](/assets/images/2026-12-30-imugi-eye-steps.jpg){: w="1332" h="248" }
_왼쪽부터 줌 영상의 마지막 프레임, 눈을 잘라 키운 것, 같은 구도로 다시 그린 것이다._

다가간 다음에 원래 구도로 천천히 돌아오게도 해 보았는데 긴장이 풀려서 어색했습니다. 그래서 돌아오지 않고 바로 포효로 이었습니다. 0.5초도 안 되는 동안 눈에서 빠르게 빠져나오고, 그사이에 입이 벌어집니다. 포효 소리는 화면보다 5프레임(약 0.2초) 먼저 시작합니다.

### 울고 있던 하늘 {#fix-tears}

붓에 불이 붙는 순간 하늘의 눈에 눈물이 고였습니다. 원작에는 없는 눈물입니다. 절박해 보이라고 프롬프트에 `tears of effort at the corners of her eyes`라고 적은 것이 원인이었습니다.

끝 그림에서 눈물과 얼굴의 얼룩을 지우고, 이 표현 대신 눈이 말라 있다고 적었습니다.

> She is brave and furious, NOT crying: her eyes stay dry the whole time

![하늘의 얼굴을 고치기 전과 고친 뒤 비교](/assets/images/2026-12-30-imugi-fix-tears.jpg){: w="1332" h="506" }
_위는 눈물이 고인 처음 결과, 아래는 눈물 없이 외치는 새 결과다._

### 도망갔는데 다시 앉아 있는 누리 {#fix-nuri}

누리가 이무기를 피해 화면 밖으로 뛰어나갔는데, 바로 다음 컷에서는 언덕 위에 가만히 앉아 있었습니다. 앞 장면을 새로 만들어 끼우면서 뒤 장면과 맞지 않게 된 것입니다.

이 컷은 이무기의 옆구리가 빛나는 것을 보여 주는 역할이라 통째로 뺄 수는 없었습니다. 바다가 그 빛을 보고 "지금이다!"라고 외치기 때문입니다. 그래서 누리가 나오지 않는 옆구리만 두 배쯤 확대해 1초를 썼고, 추가 비용은 들지 않았습니다.

![이무기의 옆구리 장면을 고치기 전과 고친 뒤 비교](/assets/images/2026-12-30-imugi-fix-nuri.jpg){: w="1332" h="506" }
_위는 언덕에 누리가 앉아 있는 처음 결과, 아래는 빛나는 옆구리만 확대한 새 결과다._

### 생겼다 없어지는 털 {#fix-fur}

이무기의 머리와 목에 털이나 지느러미 같은 가닥이 어떤 장면에서는 있고 어떤 장면에서는 없었습니다. 설정은 매끈한 뱀 머리에 긴 수염 두 가닥입니다. 프롬프트의 `wet scales`와 먹이 튀는 그림체가 만나 젖은 털처럼 그려진 것 같습니다.

프레임을 작게 늘어놓고 볼 때는 물보라로 보여서 몇 군데를 놓쳤습니다. 이무기가 나오는 프레임을 크게 뽑아 다시 보고 일곱 장면을 고쳤습니다. 고칠 프레임과 함께 매끈한 비늘을 크게 찍은 그림을 참고로 넣어 털을 지웠고, 프롬프트에는 털이 없다고 적는 대신 윤곽이 어떤 모양인지 적었습니다.

> Its skin is flat, smooth, wet, tightly fitting scales, and the outline of its head, jaws, neck and body is one clean unbroken curve in every frame.

![이무기의 털을 지우기 전과 지운 뒤 비교](/assets/images/2026-12-30-imugi-fix-fur.jpg){: w="1332" h="506" }
_위는 머리와 목에 털 같은 가닥이 붙은 처음 결과, 아래는 매끈한 비늘로 다시 만든 결과다._

새 영상은 앞 영상과 길이를 똑같이 맞춰 프레임만 바꿔 끼웠습니다. 소리와 음악은 건드리지 않아도 됩니다. 대신 바꾸는 구간을 한 프레임이라도 짧게 잡으면 옛 장면이 한 장 남아 번쩍입니다. 이웃한 프레임의 차이를 계산해서 컷이 바뀌는 번호를 찾았습니다.

### 방향이 안 맞는 장대 {#fix-pole}

바다가 장대를 머리 위로 들어 아래로 휘두르는데, 다음 컷에서는 장대가 왼쪽 위에서 비스듬히 꽂혀 있었습니다. 꽂힌 컷의 각도에 맞춰 첫 그림과 끝 그림을 그리고, 장대가 처음부터 끝까지 같은 방향을 가리키게 했습니다.

> The pole keeps the same diagonal line from start to end, its rear end at the upper left behind his shoulder and its tip pointing forward and down to the lower right

![바다가 장대를 꽂는 장면을 고치기 전과 고친 뒤 비교](/assets/images/2026-12-30-imugi-fix-pole.jpg){: w="1332" h="506" }
_위는 휘두른 방향과 꽂힌 방향이 다른 처음 결과, 아래는 겨눈 방향 그대로 꽂히는 새 결과다. 맨 오른쪽 컷은 같은 영상이다._

### 다음에는 먼저 확인할 것 {#checklist}

- 시트에 넣을 원화의 생김새가 설정과 맞는지 봅니다. 한 컷만 달라도 영상에 나옵니다.
- 상대를 보는 컷에는 상대가 앞에 있는지 뒤에 있는지 적습니다.
- 원작에 없는 감정이나 소품을 프롬프트에 보태지 않습니다.
- 모양을 지켜야 하는 구간에는 끝 그림도 넣습니다.
- 생김새는 프레임을 크게 뽑아서 봅니다. 작은 그림으로는 털과 물보라가 구별되지 않습니다.
- 때리는 컷과 맞는 컷은 무기의 각도를 맞춥니다.
- 장면을 하나 바꾸면 앞뒤 두 장면씩 이어서 봅니다.
- 1080p로 확정하기 전에 처음부터 끝까지 이은 영상으로 봅니다.

<details markdown="1">
<summary>넘어지는 하늘 프롬프트 전문 (3초)</summary>

```text
One unbroken full-screen 16:9 hand-drawn 2D animated shot from the first image to the last image. No cuts, no dissolve.
CONTINUITY: Exactly ONE giant black serpent, a plain giant python with one head and no horns. Its skin is flat, smooth, wet, tightly fitting scales, and the outline of its head, jaws, neck and body is one clean unbroken curve in every frame. The serpent is in the near foreground, seen from behind and above, between the camera and the girl; its face is never visible. Nothing hangs from its head or neck, only a few single water drops fall. Exactly ONE girl, Haneul, 15: cobalt blue hanbok jacket with cream cuffs, stained cream apron, one long black braid with a red ribbon, clean cheeks, one bamboo brush that stays in her hand.
0-0.7s: A blast of wind and spray rushes from the serpent toward the girl: reeds bend away, her braid and apron whip backward, her eyes stay locked on the serpent.
0.7-1.5s: She staggers one step back, slips and falls backward into the shallow water, landing sitting with a big splash.
1.5-3s: The serpent's huge dark head sinks slowly lower toward her. She stares up at it, breathing fast.
Camera: high over the serpent's shoulder, drifting slowly down and forward with its head.
Audio: rush of wind, her short gasp, a splash, dripping water.
Style: exactly the same drawing as the two images: thin ink linework, muted gray-blue watercolor washes, visible paper grain, flat 2D shading with no 3D render look, no blood. No text, no subtitles, no music, no voices, no words.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>장대로 막는 바다 프롬프트 전문 (4초)</summary>

```text
One unbroken full-screen 16:9 hand-drawn 2D animated shot from the first image to the last image. No cuts, no dissolve.
CONTINUITY: Exactly ONE giant black serpent, a plain giant python with one head and no horns. Its skin is flat, smooth, wet, tightly fitting scales, and the outline of its head, jaws, neck and body is one clean unbroken curve in every frame. Exactly two long thin whiskers, one on each side of the upper lip, the same two from start to end. Exactly ONE girl, Haneul, seen from behind at the lower left, she only raises her head. Exactly ONE young man, Bada, dark navy clothes, off-white headband, seen from behind, with ONE wooden pole that stays in one piece.
0-0.7s: At once Bada slides in from the right between the girl and the serpent, water spraying from his feet, lifting the pole over his head with both hands, while the serpent's head drops straight down at him.
0.7s: The serpent's jaws slam down onto the pole and stop dead. Mud and water burst up on both sides, the pole bows, his knees sink into the water.
0.7-1.6s: The mud and water fall back down.
1.6-4s: He holds, arms shaking, the bowed pole creaking; the serpent's eyes glow pale blue and it presses down slowly. The camera creeps slowly forward.
Audio: splashing steps, one massive wooden impact at 0.7s, then oak creaking under strain.
Style: exactly the same drawing as the two images: thin ink linework, muted gray-blue watercolor washes, visible paper grain, flat 2D shading with no 3D render look, no blood. No text, no subtitles, no music, no voices, no words.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>장대 도약 프롬프트 전문 (3초)</summary>

```text
One unbroken full-screen 16:9 hand-drawn 2D animated shot from the first image to the last image. No cuts, no dissolve.
CONTINUITY: Exactly ONE giant black serpent, a plain giant python with one head and no horns. Its skin is flat, smooth, wet, tightly fitting scales, and the outline of its head, jaws, neck and body is one clean unbroken curve in every frame. Exactly ONE young man, Bada: dark navy clothes, off-white headband, leg wraps. ONE straight stiff wooden boat pole in one piece. The pole keeps the same diagonal line from start to end, its rear end at the upper left behind his shoulder and its tip pointing forward and down to the lower right at the glowing blue gap in the serpent's flank. It never swings, never turns around, never bends. The serpent's flank does not move.
0-1.2s: He flies from left to right through the air toward the flank, holding the pole like a long spear with both hands, reeds and drops rushing past; the camera follows him.
1.2-1.8s: He pulls the pole back a little beside his shoulder, his whole body tightens.
1.8-2.2s: He thrusts with both arms and his whole weight, straight along the line of the pole.
2.2-3s: The tip strikes the glowing blue gap and stops; a few chips and drops fly from the point of impact.
Audio: rushing wind, his short effort cry without words, one hard crack at 2.2s.
Style: exactly the same drawing as the two images: thin ink linework, muted gray-blue watercolor washes, visible paper grain, flat 2D shading with no 3D render look, no blood. No text, no subtitles, no music, no voices, no words.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>온몸으로 번지는 불길 프롬프트 전문 (5초)</summary>

```text
One unbroken full-screen 16:9 hand-drawn 2D animated shot from the first image to the last image. No cuts, no dissolve.
CONTINUITY: Exactly ONE giant black serpent, a plain giant python with one head and no horns. Its skin is flat, smooth, wet, tightly fitting scales, and the outline of its head, jaws, neck and body is one clean unbroken curve in every frame. Exactly two long thin whiskers, one on each side of the upper lip, the same two from start to end. No people.
0-1s: From the small red flame at the blue wound, vermilion fire races outward through the gaps between the scales, coil after coil.
1-2.3s: The fire climbs along every coil and up the neck to the head; the camera pulls back and up until the whole serpent and its whole head are in frame, the head facing left.
2.3-3s: The serpent throws its head up and opens its jaws in a roar at the sky.
3-5s: It holds the roar, trembling. The flames shrink to a few small wisps and the light concentrates into bright red-gold cracks that branch over the whole dark shell, brighter and brighter. The shell stays whole. The camera is still.
Audio: crackling fire spreading fast, then one long deep roar, then stone cracking.
Style: exactly the same drawing as the two images: thin ink linework, muted gray-blue watercolor washes, visible paper grain, flat 2D shading with no 3D render look, no blood. No text, no subtitles, no music, no voices, no words.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>정면으로 다가오는 머리 프롬프트 전문 (3초)</summary>

```text
One unbroken full-screen 16:9 hand-drawn 2D anime shot from the first image to the last image. No cuts.
CONTINUITY: Exactly ONE cat and exactly ONE giant black serpent with one head and one body. Its neck is one single massive column, always as thick as its head is wide, joined to the back of the head and bending in one arch to the upper right. The neck never widens, never spreads into a hood, never splits, and nothing ever spreads out on the left side of the head. Smooth hornless head, long whiskers, pale blue-white eyes, four thin pale claw scratches across the snout. Nuri, the cat: small orange tabby, black tail tip, seen from behind at the bottom center, silent, never touched. No people.
0-2.2s: The camera stays low behind Nuri and creeps slowly closer to his back. The serpent glides straight at Nuri and at the lens like a hunting animal, head low over the water, pushing a dark wave ahead of it. Head and neck grow together at the same rate, keeping their proportions, first slowly and then faster. The light sinks and its shadow slides over Nuri. The reeds bend toward us in its breath. Nuri's tail puffs up thick and his ears press flat.
2.2-3s: The head stops, hanging right above him, and holds completely still. Water drips from its jaw.
Audio: a deep growl growing until the ground trembles, water pushed aside, dripping, a cat bell shaking faintly. No music. No voices, no words. No text, no subtitles.
Style: exactly the same drawing as the two images: thin ink linework, muted gray-blue watercolor washes, visible paper grain, flat 2D shading with no 3D render look, no blood.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>눈으로 다가가는 카메라 프롬프트 전문 (3초)</summary>

```text
One unbroken full-screen 16:9 hand-drawn 2D anime shot from the first image to the last image. No cuts, no dissolve.
CONTINUITY: Exactly ONE cat and exactly ONE giant black serpent with one head and one body. Its neck is one single massive column, always as thick as its head is wide, joined to the back of the head and bending in one arch to the upper right. The neck never widens, never spreads into a hood, never splits, and nothing ever spreads out on the left side of the head. Smooth hornless head, long whiskers, pale blue-white eyes, four thin pale claw scratches across the snout. Nuri, the cat: small orange tabby, black tail tip, seen from behind at the bottom center, silent, never touched. No people.
A single continuous camera push-in. The serpent does not move at all; only the camera moves.
0-0.5s: Everything holds still above the small cat; the serpent stares down.
0.5-2.5s: The camera rises over Nuri's back, leaving him behind below the frame, and pushes forward in a straight line toward the serpent's eye on the left side of the picture, slowly at first and then faster. The eye grows larger and larger, the scales around it become visible one by one.
2.5-3s: The camera slows softly and arrives: the one eye fills the whole frame, the tiny orange cat reflected in its dark pupil.
Audio: the growl fades away while the camera moves in, down to total silence and one slow heartbeat. No music. No voices, no words. No text, no subtitles.
Style: exactly the same drawing as the two images: thin ink linework, muted gray-blue watercolor washes, visible paper grain, flat 2D shading with no 3D render look, no blood.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>포효 프롬프트 전문 (3초)</summary>

```text
One continuous take, no cut, camera locked on the ground behind the cat. Exactly ONE giant black serpent with a smooth hornless head and four pale scratches on its brow, and ONE small orange tabby cat seen from behind. The serpent has one single thick neck, as thick as its head, bending in one arch behind the head to the upper right. Nothing ever spreads out beside the head: left of the head there is only pale mist, no hood, no second body, no coils.
0-0.8s: the serpent stares down at the cat, dead still, water dripping from its chin. The cat's tail puffs up.
0.8-2s: the serpent's head draws back a little and its jaws tear open, wider and wider, straight above the cat, strings of water stretching between the long fangs. The neck keeps the same thickness and the same arch.
2-3s: it roars with the jaws fully open; the reeds and the cat's fur are blown toward the camera. End exactly on the end frame.
Audio: dripping water, a wet creak of the jaws, then one deep huge roar. No music, no words.
Style: hand-drawn 2D animation exactly like the two given frames: thin ink linework, muted gray-blue watercolor washes, paper grain, flat 2D shading, no 3D render look, full-screen 16:9, no text.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>내리꽂히는 아가리 프롬프트 전문 (3초)</summary>

```text
One continuous take, no cut, camera low on the ground behind the cat. Exactly ONE giant black serpent with a smooth hornless head and four pale scratches on its brow, and ONE small orange tabby cat seen from behind. The serpent has one single thick neck, as thick as its head, bending in one arch behind the head to the upper right. Nothing ever spreads out beside the head: left of the head there is only pale mist, no hood, no second body, no coils.
0-1s: the serpent, jaws wide open, rears back a little while the cat crouches and shifts its hips, ready to jump.
1-3s: the serpent lunges straight at the cat and the camera, fast; the open jaws grow until the black throat and the fangs fill the picture. At the last moment the cat begins to spring to the right. End exactly on the end frame.
Audio: a deep hiss, a rush of air, a short cat growl. No music, no words.
Style: hand-drawn 2D animation exactly like the two given frames: thin ink linework, muted gray-blue watercolor washes, paper grain, flat 2D shading, no 3D render look, full-screen 16:9, no text.
```
{: .nolineno .wrap-prompt }

</details>

<details markdown="1">
<summary>붓끝의 불꽃 프롬프트 전문 (3초)</summary>

```text
One continuous take, no cut. ONE girl only: Haneul, 15, cobalt blue hanbok jacket with cream cuffs, long black braid with a red ribbon. She is brave and furious, NOT crying: her eyes stay dry the whole time, no tears, no water drops, no wet shine under the eyes. Her cheeks, nose and chin stay completely clean: no ink spots, no dirt, no blood, no scar.
0-1s: she runs straight at the camera through the reeds and thrusts the bamboo brush toward the lens; the camera pushes in fast toward her face.
1-1.8s: the brush tip bursts into burning vermilion ink that lights her face from below.
1.8-3s: extreme close-up, she screams one long fierce battle cry with no words, brows drawn down hard, eyes locked on her target, hair whipping, red ink flames streaming past the lens. End exactly on the end frame.
Audio: fast splashing steps, a roaring ignition, her raw battle cry. No music, no words.
Style: hand-drawn 2D animation exactly like the two given frames: thin ink linework, muted gray-blue watercolor with vermilion as the only strong color, paper grain, flat 2D shading, no 3D render look, full-screen 16:9, no text.
```
{: .nolineno .wrap-prompt }

</details>

## 잇기와 배경음악 {#edit}

### 프레임 번호로 자르기 {#cutting}

컷이 바뀌는 때는 프롬프트에 적은 시각과 몇 프레임씩 다릅니다. 그래서 초가 아니라 프레임 번호로 잘랐습니다. 한번은 다음 장면의 프레임 한 장이 섞여 화면이 번쩍였습니다. 이제는 컷마다 처음 두 장과 끝 두 장을 뽑아 이음새를 확인합니다.

모자란 길이를 채우려고 영상을 2~3배 느리게 늘린 적도 있는데, 그 구간의 소리가 깨졌습니다. 느린 구간을 빼고 필요한 장면을 새로 만들어 해결했습니다.

장대가 꽂히거나 붓이 닿는 순간에는 화면을 3프레임 멈춘 뒤 0.5초 흔들었습니다.

### 시각을 적어 음악 만들기 {#music}

처음에는 만들어 둔 게임 보스전 음악을 깔았는데 영상과 어울리지 않았습니다. Lyria 4에 장면의 시각과 분위기를 적어 국악기 곡과 관현악 곡을 하나씩 만들었고, 국악기 곡은 조금 가볍게 느껴져 관현악 곡을 골랐습니다.

<details markdown="1">
<summary>관현악 곡 프롬프트 전문</summary>

```text
Instrumental film score for a 65-second dark fantasy anime battle scene, C minor. Purely instrumental: no vocals, no choir, no humming. Full cinematic orchestra: growling low brass, cellos and basses in driving ostinato, tremolo violins, big taiko-like orchestral drums, solo cello for the quiet parts, and one solo bamboo flute as colour. Modern feature-film sound, huge dynamic range, emotional and noble rather than evil, no synthesizer leads, no electronic beat, no video-game feel. Follow this timing exactly.
[0:00 - 0:03] Almost nothing. One very low sustained drone and a faint shimmer. Dread, something moving under black water.
[0:03 - 0:13] A giant serpent bursts out of the marsh. One massive hit at 0:03, then a slow, heavy, coiling low motif, very wide and dark.
[0:13 - 0:16] Danger rushes closer, rising fast to one hard hit at 0:15.
[0:16 - 0:27] Pull back suddenly. Sparse and quiet under spoken dialogue, only a held low tone and a slow heartbeat pulse. Warm for a moment around 0:22.
[0:27 - 0:35] Quick, light and nimble. A small cat darts in. Rhythm picks up, a sharp accent at 0:29.
[0:35 - 0:41] Build with purpose, heavy accents, one huge hit at 0:40.
[0:41 - 0:50] Desperate sprint. Fastest and most urgent part, relentless rhythm climbing higher and higher, a very short breath of silence just before 0:50.
[0:50 - 0:54] The climax. The full ensemble lands at 0:50, soaring and heroic, the main melody at its highest.
[0:54 - 0:58] The serpent sinks into deep water. Rhythm stops. Everything falls away into a long low decay.
[0:58 - 1:08] Calm after the battle. One lone quiet instrument, tender and tired, fading to silence.
```
{: .nolineno .wrap-prompt }

</details>

적은 시각이 정확히 지켜지지는 않습니다. 음량을 0.5초마다 측정해 큰 타격이 실제로 언제 나오는지 찾고 영상에 맞췄습니다. 장면을 바꿔 영상이 길어진 뒤에도 곡을 새로 만들지 않고 일부를 되감아 썼습니다.

효과가 컸던 것은 **음악을 잠깐 비우는 것**이었습니다. 하늘의 붓이 닿기 직전 0.4초와 이무기의 눈이 화면을 채우는 1초 동안 음악이 거의 들리지 않습니다. 대사가 나올 때는 음악을 6dB 정도 낮췄습니다.

## 비용 {#cost}

| 항목 | 분량 | 비용 |
| --- | --- | --- |
| Kling 4.5 초안(480p) | 23개, 149초 | 약 7.3달러 |
| Kling 4.5 확정(1080p) | 22개, 146초 | 약 28.8달러 |
| Lyria 4 음악 | 2곡 | 약 0.2달러 |
| Muse Image 2 그림 | 46장 | 약 0.5달러 |
| 합계 | | 약 36.8달러 |

초안은 초당 0.049달러, 1080p는 초당 0.197달러로 계산한 값입니다. 확정한 영상은 초안과 프레임 수와 움직임이 같아서, 초안에서 정한 프레임 번호를 고치지 않고 그대로 썼습니다.

1080p로 확정한 뒤에 문제를 찾아 다시 만든 일이 두 번 있어서, 쓰지 않게 된 구간의 확정 비용도 들어 있습니다. 480p로 이어서 충분히 본 다음에 확정했다면 더 적게 들었을 것 같습니다.

## 아쉬운 점 {#limits}

- 바다의 옷차림이 장면마다 조금씩 다릅니다.
- 붓끝에 불이 붙을 때 작은 먹 조각이 하늘의 뺨 근처를 잠깐 지나갑니다.
- 앞 영상의 프레임에서 이어 만든 장면은 480p 초안에서 뽑은 그림으로 시작해서, 1080p로 확정한 뒤에도 첫머리의 결이 조금 부드럽습니다.

## 참고 자료 {#references}

- [웹툰 4컷을 Kling 4.5로 15초 애니메이션으로 만들기](/2026/12/17/kling-4-5-webtoon-to-anime-making.html)
- [바래지 않는 빛깔 연재 웹툰 제4화](https://apps.junho85.pe.kr/unfading-colors/comic.html?edition=serial&ep=4)
- [바래지 않는 빛깔 연재 소설 제4화](https://apps.junho85.pe.kr/unfading-colors/novel.html#ep4)
