---
layout: post
title: "AI 에이전트 다음은 메타버스일까 - 동네 108곳을 3D로 옮겨 보며 확인한 것"
date: 2026-12-27
tags: ["메타버스", "월드 모델", "Genie 4", "Three.js", "OpenStreetMap", "Claude Code", "Opus 5.6", "GPT-6.3 Astra", "WebSocket", "maker"]
image: /assets/images/2026-12-27-town-walk-two-people.jpg
---

요즘 AI 에이전트 시장이 무섭게 커지고 있습니다. 메타의 뮤즈는 한국 출시 나흘 만에 하루 사용자 46만 명을 넘겼고, 피클은 120만 명이라고 합니다([Korea JoongAng Daily](https://www.koreajoongangdaily.com/business/metas-muse-tops-460000-daily-users-four-days-after-launching-in-korea/13021771), 표본 조사로 낸 추정치).

AI 에이전트 다음은 뭘까요. 저는 메타버스가 다시 올 것 같다는 생각이 듭니다. 요즘은 가상세계를 만드는 게 너무 쉬워졌거든요. 저도 실제 동네를 3D로 옮긴 [동네 한 바퀴 3D](https://apps.junho85.pe.kr/town-walk/)를 만들고 있는데, 12월 27일 기준으로 108곳을 걸어 다닐 수 있습니다.

만들면서 알게 된 것들과 아직 어려운 부분을 정리해 봅니다.

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:720px;border-radius:8px;margin:1.2rem 0;">
  <iframe src="https://www.youtube.com/embed/cMebCSzBqvA"
    title="판교역을 3D로 옮겨 날아다녀 봤습니다 - 동네 한 바퀴 3D 만들기"
    loading="lazy" allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe>
</div>

_동네를 만드는 과정과 놀거리를 1분 17초로 정리한 영상_

## 요약 {#tldr}

1. 공개된 지도와 고도 자료가 있고 코드는 AI 코딩 에이전트가 써 주니, 혼자서도 **동네 108곳**을 만들 수 있었습니다
2. 다만 실제와 비슷하게 만들려면 아직 손이 많이 갑니다. 108곳 중 50곳은 대표 건물 몇 채만 직접 그린 수준입니다
3. Genie 같은 월드 모델도 있지만, 여러 명이 들어가서 오래 쓰는 세계라면 지금은 **코드로 만드는 쪽**이 맞아 보입니다
4. 모든 사람이 하나의 세계에 모이려면 아직 풀어야 할 문제가 많습니다. 제가 만든 것도 동네마다 나뉘어 있고, 사람이 많으면 가까운 **24명**까지만 보입니다

## 지난번에는 왜 식었나 {#last-time}

메타버스는 2020~2022년쯤 떴다가 묻혔습니다. 큰 회사들이 큰돈을 들여 만들었던 서비스도 이렇게 됐습니다.

| 서비스 | 만든 곳 | 어떻게 됐나 |
| --- | --- | --- |
| 이프랜드 | SK텔레콤. 아바타로 모이는 공간 | 2025년 3월 종료 |
| 지니버스 | KT. 일반 이용자용 가상공간 | 2024년 종료 |
| 카카오 유니버스 | 카카오. 관심사로 서비스를 잇는 구상 | 2024년 오픈링크 조직 해체 |
| Horizon Worlds | 메타. Quest용 가상 놀이 공간 | 2026년 3월 VR판 축소 |

![초록 들판에 선 커다란 붉은 문이 열리고 다리 없는 아바타 두 명이 손을 들어 반기는 그림](/assets/images/2026-12-27-horizon-worlds.jpg){: w="1200" h="900" }
_2021년 12월 Horizon Worlds를 미국과 캐나다에 공개할 때 메타가 쓴 그림. 아바타에 다리가 없다. 출처: [Meta](https://about.fb.com/news/2021/12/horizon-worlds-open-in-us-and-canada/)_

Horizon Worlds의 VR판은 기존 게임만 유지하고 새 게임은 넣지 않기로 했습니다. 2022년 10월에 이미 월 사용자가 20만 명이 안 된다는 보도가 있었고, 2026년 1월에는 메타가 VR을 맡은 Reality Labs 인력을 1,000명 넘게 줄였습니다.

카카오도 2022년 6월에 메타버스 비전으로 ["카카오 유니버스"](https://www.kakaocorp.com/page/detail/9736)를 발표했습니다. 오픈채팅을 바탕으로 관심사가 같은 사람들을 이어 주는 오픈링크부터 시작하고, 계열사 넵튠이 투자한 컬러버스가 3D 가상공간을 만든다는 계획이었습니다. 그런데 컬러버스는 2023년 11월에 운영하던 퍼피레드를 종료한다고 알리면서 [회사를 정리해야 하는 상황](https://www.blockmedia.co.kr/archives/414027)이라고 밝혔습니다. 2024년 4월에는 카카오가 오픈링크 조직을 해체하고 [오픈채팅을 더 키우기로 했다](https://news.tf.co.kr/read/ogmeta/2093479.htm)는 보도가 나왔습니다.

그때 나온 가상세계에는 정작 가서 할 일이 별로 없었습니다. 당시에는 공간 하나를 만드는 데도 돈과 시간이 많이 들어서 다양한 공간과 놀거리를 빠르게 만들기가 어려웠던 것이 큰 이유 중 하나였을 것 같습니다.

### 온라인 절 산사의 인기 {#sansa}

2026년 10월 29일에 문을 연 온라인 절 "산사"는 일주일도 안 돼 100만 명 넘게 다녀갔습니다. 동자승 캐릭터로 법당을 돌아다니며 합장하고 절하고 염주를 돌리는 곳입니다. 만든 사람은 컴퓨터를 전공하지 않은 20대 취업준비생으로 알려졌습니다([서울신문](https://news.nate.com/view/20261105n00001)).

그런데 기사에서 설명하는 인기 요인은 제 생각과는 조금 다릅니다. 현실을 대체하는 거대한 가상세계가 아니라 일상에서 잠깐 쉬어 가는 공간이라서 통했다고 합니다. 기사에 나온 온라인 갓바위 이용자도 예전 메타버스는 아바타를 꾸미고 소통하는 것이 부담스러웠는데, 여기서는 소원만 빌면 된다고 말합니다.

저도 그 말에는 공감합니다. 다만 작은 공간 하나만으로는 오래가기 어렵지 않을까 싶습니다. 한두 번 해 보고 나면 다시 들어갈 일이 별로 없을 것 같거든요. 제가 생각하는 메타버스는 영화 레디 플레이어 원의 오아시스처럼 모든 사람이 하나의 세계에 모여서 만나고, 일하고, 공부하고, 노는 곳입니다. 산사 같은 공간도 그 안에 있는 여러 장소 중 하나가 될 수 있겠지요.

## 직접 만들어 보기 {#town-walk}

동네 한 바퀴 3D는 브라우저에서 바로 열리는 Three.js 앱입니다. 걷거나 자전거, 자동차를 타고 돌아다닐 수 있고 낙하산을 타거나 하늘을 날 수도 있습니다. VR 기기로 들어오면 VR 모드로 볼 수 있습니다.

![둥근 아치가 있는 벽돌색 백화점 건물 앞 광장에 캐릭터가 서 있고 오른쪽으로 상점 거리가 이어진다](/assets/images/2026-12-27-town-walk-daegu.jpg){: w="1600" h="900" }
_대구 시내_

12월 중순에 대구 한 동네로 시작했습니다. 12월 23일 낮까지만 해도 대구와 용인 두 곳뿐이었는데, 그 뒤로 26일까지 나흘 사이에 105곳이 늘었습니다. 코드는 AI 코딩 에이전트가 썼고 저는 어느 동네를 만들지, 어디를 고칠지를 정했습니다. 처음에는 GPT-6.3 Astra로 시작했고 23일부터는 대부분 Claude Opus 5.6으로 작업했습니다.

### 지도로 동네 만들기 {#from-map}

동네 하나는 이런 순서로 만듭니다.

1. **OpenStreetMap**에서 건물 외곽선, 도로, 물길을 가져옵니다
2. **Copernicus DEM**으로 언덕과 비탈을 만듭니다. 위성 레이더로 측정한 전 세계 고도 자료이고, 약 30m 간격으로 높이가 들어 있습니다
3. 건물 외곽선을 층수만큼 세우고 창문과 벽을 입힙니다
4. 경복궁이나 롯데월드처럼 이름난 장소는 따로 코드로 그립니다

3번까지는 거의 자동이라서 지도 파일과 중심 좌표를 넣으면 걸어 다닐 수 있는 동네가 나옵니다. 예전 같으면 건물을 하나씩 모델링해야 했을 텐데 많이 편해졌습니다.

한 번 만들어 둔 건 다음 동네에서 다시 쓸 수 있습니다. 경복궁을 그리면서 만든 기와지붕은 다른 한옥에도 쓰고, 에버랜드에서 만든 롤러코스터와 관람차는 다른 놀이공원에도 넣었습니다. 그래서 뒤로 갈수록 동네를 늘리는 속도가 빨라졌습니다.

![바다 옆으로 솟은 성산일출봉 절벽과 초록 비탈을 캐릭터가 바라보고 있다](/assets/images/2026-12-27-town-walk-seongsan.jpg){: w="1600" h="900" }
_제주 성산일출봉. 절벽과 분화구 테두리는 따로 그렸다_

### 실제 모습과 비슷하게 고치기 {#quality}

지도를 보면 건물이 어디에 있는지는 알 수 있지만 어떻게 생겼는지는 거의 나오지 않습니다. 학교처럼 부지만 있고 건물은 빠져 있는 곳도 있었습니다. 그래서 거리 사진과 비교하면서 벽 색, 층수, 간판, 길바닥을 하나씩 고치고 있습니다.

동네마다 완성도를 1에서 5까지 매겨 두었는데, 12월 27일 기준으로는 이렇습니다.

| 수준 | 뜻 | 동네 수 |
| --- | --- | --- |
| 1 | 지도에서 온 길과 건물뿐 | 0 |
| 2 | 대표 건물 몇 채를 직접 그림 | 50 |
| 3 | 대표 장소를 알아볼 만함 | 30 |
| 4 | 거리 사진과 비교해 둘레까지 그림 | 26 |
| 5 | 사진과 비교했고 건물 안이나 탈것까지 됨 | 2 |

108곳이라고 하면 많아 보이지만 절반 가까이는 아직 수준 2입니다. 동네 수는 금방 늘릴 수 있어도, 가 본 사람이 "여기 맞네"라고 할 정도로 만들려면 사진과 비교하고 고치는 과정을 여러 번 거쳐야 합니다.

### 돌아다니는 방법 늘리기 {#getting-around}

동네를 돌아다니는 방법도 하나씩 늘리고 있습니다. 빌딩이 많은 동네에서는 스파이더맨처럼 건물에 줄을 걸고 빌딩 숲을 누빌 수 있습니다. 벽에 닿으면 그대로 타고 올라갑니다.

<p>
  <video class="embed-video file" src="/assets/videos/2026-12-27-town-walk-swing.mp4" poster="/assets/images/2026-12-27-town-walk-swing.jpg" width="1280" height="720" style="height: auto" controls muted loop playsinline preload="none" aria-label="판교역 광장에서 캐릭터가 건물에 건 줄에 매달려 날아가다가 벽을 타고 올라가는 영상"></video>
  <em>판교역 광장. 건물에 줄을 걸고 날아가다가 벽을 타고 올라간다</em>
</p>

멀리 있는 다른 동네로 갈 때는 지구본이 나옵니다. NASA 위성 사진으로 만든 지구 위를 망토를 두르고 날아가서, 도착할 동네의 하늘에서 내려옵니다.

<p>
  <video class="embed-video file" src="/assets/videos/2026-12-27-town-walk-globe.mp4" poster="/assets/images/2026-12-27-town-walk-globe.jpg" width="1280" height="720" style="height: auto" controls muted loop playsinline preload="none" aria-label="빨간 망토를 두른 캐릭터가 지구 위를 날아 해운대 해변에 내려앉는 영상"></video>
  <em>경복궁에서 부산 해운대로 날아가 해변에 내려앉는다</em>
</p>

### 놀거리 넣기 {#things-to-do}

걸어 다니기만 하면 금방 심심해지니 놀거리도 하나씩 넣고 있습니다.

- 번화한 동네의 오락실에 들어가 오락기로 게임을 할 수 있습니다. 펌프나 DDR처럼 발판을 밟는 춤 게임도 있습니다
- 놀이공원에서 롤러코스터와 바이킹을 직접 탑니다
- 실제 동네 길을 코스로 자동차 경주를 합니다. 컴퓨터가 모는 차와 겨루거나 같은 동네 사람들과 같이 달릴 수 있습니다
- 스쿠터로 배달을 하고, 번 돈으로 장비를 삽니다. 같은 동네 사람들과 배달 경주도 할 수 있습니다
- 불국사, 해인사를 비롯한 절 열한 곳에서 절하기, 좌선, 목탁 치기, 연등 달기를 합니다
- 길에서 만난 사람의 부탁을 들어주고 도장을 모읍니다
- 카페에 모여서 모각코를 합니다. 집중 시간과 쉬는 시간을 알려 주는 타이머를 같이 씁니다

<p>
  <video class="embed-video file" src="/assets/videos/2026-12-27-town-walk-race.mp4" poster="/assets/images/2026-12-27-town-walk-race.jpg" width="1280" height="720" style="height: auto" controls muted loop playsinline preload="none" aria-label="강남대로에 방호벽과 철망을 세운 코스에서 자동차 네 대가 경주하는 영상"></video>
  <em>강남대로를 달리는 길거리 레이싱</em>
</p>

![무늬 카펫이 깔린 오락실 왼쪽에 오락기가 줄지어 있고 오른쪽에 댄스 게임과 건반 게임 기계가 있으며 가운데 캐릭터가 서 있다](/assets/images/2026-12-27-town-walk-arcade.jpg){: w="1600" h="900" }
_해운대의 동네 오락실. 왼쪽 오락기에서는 따로 만들어 둔 웹 게임이 돌아간다_

<p>
  <video class="embed-video file" src="/assets/videos/2026-12-27-town-walk-dance.mp4" poster="/assets/images/2026-12-27-town-walk-dance.jpg" width="1280" height="720" style="height: auto" controls muted loop playsinline preload="none" aria-label="왼쪽 게임 화면에서 화살표가 올라오고 오른쪽 오락실 기계 위에서 캐릭터가 발판을 밟으며 춤추는 영상"></video>
  <em>오락실의 다섯 칸 댄스. 화살표에 맞춰 누르면 캐릭터가 발판을 밟는다</em>
</p>

오락실에는 전에 만들어 둔 웹 게임을 연결했습니다. 게임을 새로 만들지 않아도 돼서 훨씬 빨리 넣었습니다. 나중에 큰 메타버스가 생긴다면 이렇게 다른 서비스를 안에 들여놓는 식으로 채워 가는 것도 방법일 것 같습니다.

![불국사 대웅전 앞마당의 방석에 캐릭터가 앉아 좌선을 하고 있고 오른쪽 창에 남은 시간과 들이쉬고라는 안내가 보인다](/assets/images/2026-12-27-town-walk-temple.jpg){: w="1600" h="900" }
_불국사 대웅전 앞에서 좌선하는 모습. 남은 시간과 숨 쉬는 박자를 알려 준다_

## 월드 모델로 만들면 안 되나 {#world-models}

AI로 가상세계를 만드는 방법이 코드만 있는 건 아닙니다. 구글의 Genie처럼 돌아다니는 화면 자체를 실시간으로 생성해 주는 월드 모델도 있습니다. 제가 쓴 방식과 어떻게 다른지 표로 정리해 봤습니다.

| | 월드 모델 (Genie 4) | 코드로 짓기 (Three.js) |
| --- | --- | --- |
| 만드는 방법 | 글이나 그림을 준다 | 에이전트가 코드를 쓴다 |
| 결과 | 바로 돌아다닐 수 있다 | 고치면서 다듬는다 |
| 장면 유지 | 아직 풀고 있는 과제 | 항상 같은 건물이 있다 |
| 여러 명이 동시에 | 공식 글에 없음 | 위치를 주고받으면 된다 |
| 쓸 수 있는 사람 | Google AI Ultra 구독자 | 주소를 아는 누구나 |

장면을 오래 유지하는 문제는 구글도 아직 풀고 있는 과제라고 밝혔습니다. 만든 세계를 갤러리에 올려 다른 사람이 둘러보고 바꿔 보게 할 수는 있지만, 여러 명이 동시에 들어간다는 설명은 찾지 못했습니다.

Genie 4 내용은 [구글의 11월 18일 글](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/)과 [Project Genie 페이지](https://labs.google/projectgenie)를 읽고 정리한 것이고, 직접 써 보고 비교한 것은 아닙니다.

여러 사람이 모이는 세계라면 어제 본 건물이 오늘도 그 자리에 있어야 하고 옆 사람에게도 똑같이 보여야 합니다. 그래서 지금은 코드로 만드는 쪽이 맞아 보이는데, 월드 모델이 장면을 오래 기억할 수 있게 되면 또 달라질 수 있습니다. AMD가 9월에 3D 월드 모델 회사 World Labs를 약 82억 달러에 [인수하기로 합의한 것](https://newsroom.amd.com/news/amd-acquire-world-labs/)을 보면 이쪽에 기대하는 회사도 많은 것 같습니다.

월드 모델로 공간의 초안을 만들고 그걸 보면서 코드로 옮기는 식으로, 두 방식을 같이 써 볼 수도 있지 않을까요.

## 하나의 세계까지 남은 것 {#one-world}

동네 한 바퀴 3D도 아직 모든 사람이 한곳에 모이는 세계는 아닙니다. 만들면서 어려웠던 점을 적어 봅니다.

### 사람 수에 따라 늘어나는 데이터 {#scale}

<p>
  <video class="embed-video file" src="/assets/videos/2026-12-27-town-walk-two-people.mp4" poster="/assets/images/2026-12-27-town-walk-two-people.jpg" width="1280" height="720" style="height: auto" controls muted loop playsinline preload="none" aria-label="광화문 앞에서 다른 사람의 캐릭터가 몇 걸음 앞으로 가 손을 흔들고 인사하는 영상"></video>
  <em>브라우저 두 개로 같은 곳에 들어간 모습. 왼쪽 두리가 다른 브라우저로 접속한 사람이다</em>
</p>

같은 곳에 있는 사람끼리는 서로의 위치를 계속 주고받아야 합니다. 한곳에 `n`명이 있으면 한 번 갱신할 때마다 `n × (n - 1)`개의 위치가 오가니, 사람이 많아지면 보낼 데이터가 거의 제곱으로 늘어납니다.

| 한곳에 모인 인원 | 모두에게 보낼 때 | 가까운 24명만 보일 때 |
| --- | --- | --- |
| 24명 | 552개 | 552개 |
| 100명 | 9,900개 | 2,400개 |
| 1,000명 | 999,000개 | 24,000개 |

처음에는 공개방 하나에 24명까지만 들어가고 넘치면 다음 채널이 열리게 했습니다. 그런데 이렇게 하면 같은 동네에 있어도 다른 채널에 있는 사람은 보이지 않습니다. 그래서 이 글을 쓰는 사이에 채널을 없앴습니다. 지금은 같은 동네 사람이 모두 한곳에 있고, 24명이 넘으면 각자 가까운 24명만 보입니다. 걸어 다니면 보이는 사람도 바뀝니다. 바뀐 위치만 모아 약 0.12초마다 한 묶음으로 보내고, 멀리 있는 사람의 위치는 더 드물게 보냅니다.

위치를 주고받는 서버는 Rust로도 만들었습니다. 집에 있는 NAS에서 가짜 접속으로 한 동네에 1,000명을 넣어 보니 기존 Node.js 서버는 CPU 코어 하나의 59%와 메모리 125MB를 썼고, Rust 서버는 20%와 7MB를 썼습니다. 지금은 한 동네에 1,500명까지 들어올 수 있게 해 두었습니다. 다만 가짜 접속으로 확인한 것이라 실제로 사람이 그만큼 모였을 때도 괜찮을지는 아직 모릅니다.

아직은 동네 하나를 서버 하나가 맡습니다. 훨씬 많은 사람이 모이고 모두가 한곳에 있는 것처럼 느끼게 하려면 서버 여러 대가 지역을 나눠 맡고, 경계를 넘어갈 때도 끊기지 않게 해야 합니다. 이런 서버 쪽 일은 AI가 공간을 아무리 잘 만들어 줘도 따로 해야 합니다.

### 모르는 사람과의 대화 {#safety}

처음에는 동네에서 만난 모르는 사람과 정해진 인사말과 몸짓만 주고받을 수 있었습니다. 직접 글을 쓰는 채팅은 번호를 아는 사람끼리 들어가는 친구 방에서만 됐는데, 이 글을 쓰는 사이에 공개된 동네에서도 할 수 있게 바꿨습니다. 글은 가까이 보이는 사람에게만 갑니다. 욕설과 링크, 연락처, 도배는 막고, 불편한 사람은 가리거나 신고할 수 있습니다.

그래도 사람이 많아지면 미리 정해 둔 규칙만으로는 막기 어려운 일이 생길 수 있습니다. 훨씬 큰 메타버스라면 공간을 만드는 것보다 신고를 확인하고 관리하는 데 손이 더 많이 갈 것 같습니다.

### 다시 들어올 이유 {#come-back}

지금은 도장과 동전을 모으고 캐릭터를 꾸미는 정도라서, 한 번 구경하러 온 사람이 매일 들어올 이유로는 부족합니다. 지난번 메타버스도 사정이 비슷했던 것 같습니다. 그래도 지금은 새로운 놀거리를 금방 만들어 볼 수 있으니, 하나씩 넣어 보면서 사람들이 뭘 좋아하는지 찾아보려고 합니다.

## 누가 먼저 만들까 {#who}

여기부터는 제 짐작입니다.

- **앤트로픽과 OpenAI**는 코드를 잘 쓰는 모델이 있습니다. 자기 모델을 원가로 돌릴 수 있으니 마음만 먹으면 금방 만들 것 같습니다
- **구글**은 여기에 Genie까지 있습니다
- **메타**는 AI 모델이 살짝 아쉽지만 Quest라는 가성비 기기가 있습니다
- **애플**은 AI가 좀 더 아쉽지만 Vision Pro가 있습니다. 어느 날 갑자기 고퀄리티 서비스를 들고 나타날지 모릅니다
- **스페이스X**는 xAI를 품었고, 일론 머스크에게는 테슬라도 있습니다. 도로를 달리는 차들이 모은 현실 세계 데이터까지 쓴다면 훨씬 현실 같은 세계를 만들 수 있습니다. 메타버스에 쓰겠다는 발표는 아직 찾지 못했습니다

빅테크가 유리한 게임이지만 어디선가 엄청난 스타트업이 갑자기 튀어나올지도 모릅니다. 지난번에도 큰 회사들이 돈을 많이 들였지만 잘 안 됐으니까요.

## 마치며 {#closing}

직접 해 보니 가상세계를 만드는 건 정말 쉬워졌습니다. 많은 사람이 한곳에서 만나 안전하게 어울리고 다음 날 또 들어오게 하는 건 아직 어려운데, 저도 동네 한 바퀴 3D에 이것저것 넣어 보면서 계속 고쳐 볼 생각입니다.

[동네 한 바퀴 3D](https://apps.junho85.pe.kr/town-walk/)는 설치하지 않아도 브라우저에서 바로 열립니다. 동네도 꾸준히 늘리고 있으니 한번 둘러보세요.

## 참고 자료 {#references}

- [Meta's Muse tops 460,000 daily users four days after launching in Korea](https://www.koreajoongangdaily.com/business/metas-muse-tops-460000-daily-users-four-days-after-launching-in-korea/13021771) - Korea JoongAng Daily, 2026-12-14
- [산사와 메타버스 관련 기사](https://news.nate.com/view/20261105n00001) - 서울신문, 2026-11. 이프랜드와 지니버스 종료 시점도 여기서 확인했습니다
- [카카오, 메타버스 비전 '카카오 유니버스' 공개](https://www.kakaocorp.com/page/detail/9736) - 카카오, 2022-06-07
- [카카오표 메타버스 무산되나](https://www.blockmedia.co.kr/archives/414027) - 뉴시스(블록미디어), 2023-11-23
- [카카오, '카톡' 중심으로 재도약 추진](https://news.tf.co.kr/read/ogmeta/2093479.htm) - 더팩트, 2024-04-24
- [Opening Horizon Worlds to Everyone 18+ in the US and Canada](https://about.fb.com/news/2021/12/horizon-worlds-open-in-us-and-canada/) - Meta, 2021-12
- [Meta lays off VR employees](https://www.cnbc.com/2026/01/13/meta-lays-off-vr-employees-underscoring-zuckerbergs-pivot-to-ai.html) - CNBC, 2026-01-13
- [Horizon Worlds](https://en.wikipedia.org/wiki/Horizon_Worlds) - Wikipedia
- [Genie 4 now available in Project Genie](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/) - Google, 2026-11-18
- [AMD to acquire World Labs](https://newsroom.amd.com/news/amd-acquire-world-labs/) - AMD, 2026-09-28
- 동네 한 바퀴 3D의 지도 자료: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL), Copernicus DEM GLO-30. 자세한 출처는 [제작 정보](https://apps.junho85.pe.kr/town-walk/sources.html)에 있습니다
