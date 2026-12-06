---
layout: post
title: "Qwen4-35B-A3B 맥북 로컬 테스트 - 36GB에서 70 tok/s, 32K 컨텍스트와 마리오 게임까지"
date: 2026-12-06 22:53:00 +0900
tags: ["Qwen4", "Ollama", "LLM", "Apple Silicon", "M5 Max", "local-inference", "benchmark"]
image: /assets/images/2026-12-05-qwen4-mario-start.png
---

알리바바가 공개한 오픈웨이트 모델 **Qwen4-35B-A3B**를 Apple M5 Max(통합 메모리 36GB)에서 Ollama로 직접 실행해 봤습니다. 총 파라미터가 56.4B에 달해 36GB 맥에서 메모리가 부족하지 않을까 걱정했지만, 실제 GPU 점유는 **20GB(100% GPU)**에 그쳤고 생성 속도는 **65~75 tok/s**를 유지했습니다.

컨텍스트를 32K까지 늘려도 VRAM이 20GB로 유지됐고, 24.7K 토큰 프리필은 **1,617.7 tok/s**가 나왔습니다. 한국어, 코딩, 추론, 병렬 툴 콜링, 비전, 마리오 스타일 2D 플랫포머 원샷 생성까지 한 번에 테스트한 결과를 정리했습니다. 글 중간에서 생성된 마리오 게임을 직접 플레이해 볼 수도 있습니다.

## 요약 {#tldr}

- **실행 환경**: Apple M5 Max (36GB 통합 메모리), Ollama `v0.40.21`, `hf.co/bartowski/Qwen4-35B-A3B-GGUF:IQ4_XS` (본체 32.2GB, 비전 프로젝터 899MB)
- **메모리와 속도**: `ollama ps` 기준 VRAM **20GB (100% GPU)** 고정, 생성 속도 **65~75 tok/s**, 32K 프리필 **1,617.7 tok/s**
- **기능 테스트**: 한국어 설명, Python LRU 캐시, Thinking 논리 퍼즐, 병렬 툴 콜링, 16K와 32K 니들 검색 모두 통과
- **마리오 게임 원샷 생성**: 1,327줄 단일 HTML이 콘솔 오류 0건으로 실행되지만, 실제 플레이해 보면 **120Hz 화면에서 2배속으로 동작해 속도가 너무 빠르고 스페이스 점프가 자주 씹히는 조작성 문제**가 있음

## 테스트 환경과 설치 {#setup}

`Qwen4-35B-A3B`는 `llama.cpp` b12973이 포함된 Ollama **`v0.40.21`** 이상에서 동작합니다. 기존에 설치돼 있던 `v0.40.18`을 `v0.40.21`로 업데이트한 뒤 진행했습니다.

| 항목 | 값 |
| --- | --- |
| 기기 | Apple M5 Max, 통합 메모리 36GB (Metal 할당 가능 28.1GiB) |
| 디스크 | 1.9TB 중 테스트 전 86GB 남음, 모델 다운로드와 스왑 후 48GB 남음 (98%) |
| 런타임 | Ollama `v0.40.21` (`llamacpp`) |
| 모델 | `hf.co/bartowski/Qwen4-35B-A3B-GGUF:IQ4_XS` (digest `f82b4c0cf4fd`) |

테스트 시점(2026-12-05 새벽)에는 출시 트래픽 때문인지 Ollama 공식 레지스트리의 `qwen4:35b-a3b`가 Cloudflare R2에서 `HTTP/1.1 503 Service Unavailable`을 반환했습니다. 그래서 Ollama에서 Hugging Face의 동일 GGUF를 직접 내려받았습니다. `IQ4_XS`는 공식 `Q4_K_M`(약 37GB)보다 5GB 가벼워 36GB 통합 메모리와 남은 디스크 공간에도 더 유리했습니다.

```bash
# Ollama 버전 확인 (v0.40.21 이상 필요)
ollama --version

# 공식 레지스트리 실행 (Q4_K_M, 약 37GB)
ollama run qwen4:35b-a3b

# 공식 레지스트리 503 시 또는 용량을 5GB 아끼고 싶을 때 (IQ4_XS, 약 32GB)
ollama run hf.co/bartowski/Qwen4-35B-A3B-GGUF:IQ4_XS
```

## 56.4B 모델이 36GB 맥에서 20GB VRAM으로 도는 이유 {#memory}

모델 이름은 `Qwen4-35B-A3B`지만 `ollama show`로 확인한 실제 파라미터는 **56.4B**입니다. 35B MoE 백본(토큰당 활성 3.8B)에 20.5B 규모의 N-gram 임베딩 테이블과 2B 멀티토큰 예측(MTP) 모듈이 더해져 있습니다.

일반적인 56B 밀집 모델이라면 4비트 양자화를 해도 36GB 통합 메모리에서는 실행 자체가 빠듯합니다. 하지만 N-gram 임베딩 테이블은 매 토큰마다 전체 행렬 곱을 하지 않고 필요한 행만 조회하는 구조라 GPU VRAM에 전부 상주시키지 않고 오프로딩할 수 있습니다. 그 결과 32GB 파일인데도 `ollama ps`에서는 **20GB(100% GPU)**만 점유했습니다.

![Qwen4-35B-A3B 메모리 구조와 8K에서 32K 컨텍스트 실측 요약](/assets/images/2026-12-05-qwen4-memory-architecture.png){: w="1200" h="640" }
_56.4B 파라미터 중 35B MoE 백본은 GPU 20GB에 올리고 20.5B N-gram 테이블은 오프로딩한다. 컨텍스트를 32K로 늘려도 VRAM은 20GB로 유지됐다._

```text
NAME                                         ID              SIZE     PROCESSOR    CONTEXT    RUNNER
hf.co/bartowski/Qwen4-35B-A3B-GGUF:IQ4_XS    f82b4c0cf4fd    20 GB    100% GPU     32768      llamacpp
```

다만 통합 메모리 특성상 GPU가 20GB를 잡으면 기존 앱의 메모리가 스왑으로 밀립니다.

| 시점 | macOS 스왑 사용량 | `/` 디스크 여유 |
| --- | ---: | ---: |
| 모델 로드 전 | 29.3 GB | 86 GB (96%) |
| 모델 로드 및 추론 후 | 40.1 ~ 43.8 GB | 48 GB (98%) |

추론 속도 자체는 스왑 영향을 거의 받지 않았지만, 디스크 여유가 50GB 아래로 내려가므로 장기간 쓰려면 기존에 안 쓰는 모델을 정리하는 편이 안전합니다.

## 한국어, 코딩, 추론, 툴 콜링, 32K 컨텍스트 측정 결과 {#benchmark}

Ollama 로컬 REST API(`/api/chat`)로 7가지 항목을 실행해 속도와 품질을 측정했습니다.

| 테스트 | `num_ctx` | Prompt 속도 | 생성 속도 | 출력 토큰 | VRAM | 결과 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 한국어 설명 (`think=false`) | 8,192 | 88.8 tok/s | **75.0 tok/s** | 281 | 20 GB | 자연스럽고 정확함 (4줄 제약은 소폭 초과) |
| Python LRU 캐시 (`think=false`) | 8,192 | 420.5 tok/s | **73.4 tok/s** | 920 | 20 GB | `__slots__`와 sentinel 노드 포함 O(1) 구현 |
| 기사/건달 퍼즐 (`think=true`) | 8,192 | 439.1 tok/s | **73.1 tok/s** | 5,070 | 20 GB | 정답: B 확정 불가 함정 간파, 3세계 표 제시 |
| 병렬 툴 콜링 (3개 중 2개) | 8,192 | 1,044.3 tok/s | **73.7 tok/s** | 73 | 20 GB | `get_weather`, `search_calendar` 동시 호출 성공 |
| 비전 (게임 스크린샷 분석) | 8,192 | 587.5 tok/s | **73.3 tok/s** | 347 | 20 GB | HUD 6개 항목 OCR 100% 정확 (우측 파이프 누락) |
| 16K 니들 검색 (11,567 tok) | 16,384 | **1,654.4 tok/s** | **73.2 tok/s** | 59 | **20 GB** | 코드명, 담당자, 내선 번호 정확 추출 |
| 32K 니들 검색 (24,687 tok) | 32,768 | **1,617.7 tok/s** | **65.7 tok/s** | 50 | **20 GB** | 코드명, 담당자, 내선 번호 정확 추출 |

가장 눈에 띄는 지점은 **32K 컨텍스트에서의 메모리와 프리필 속도**입니다. Qwen4는 Gated DeltaNet 선형 어텐션과 희소 어텐션을 섞은 하이브리드 구조를 쓰는데, 그 덕분에 컨텍스트를 8K에서 32K로 4배 늘려도 `ollama ps` 기준 VRAM이 **20GB로 동일**했습니다. 24,687토큰 문서 중간에 숨긴 비밀 코드명(`ORION-7492-SEOUL`)과 담당자 정보를 찾는 데 걸린 전체 시간은 모델 재로딩(4.78초)을 포함해 21.01초였습니다.

논리 추론(`think=true`) 테스트에서는 의도적으로 조건이 부족한 함정 퍼즐("A: 우리 중 적어도 한 명은 건달이다 / B: A와 나는 같은 종류다 / C: 침묵")을 넣었습니다. 5,070토큰을 생각하는 동안에도 생성 속도가 73.1 tok/s를 유지했고, A만 기사로 확정되며 B는 기사, 건달 모두 가능하다는 결론과 레이먼드 스멀리안 원형 퍼즐과의 차이까지 정확히 짚어냈습니다.

병렬 툴 콜링 테스트에서는 `get_weather`, `calculate`, `search_calendar` 3개 도구를 넘기고 "판교 현재 날씨(섭씨)와 2026년 12월 7일 일정을 같이 조회해 줘"라고 요청했습니다. 1.39초 만에 `get_weather(city="판교", unit="celsius")`와 `search_calendar(date="2026-12-07")` 두 함수를 정확히 병렬 호출했습니다.

### 테스트별 품질 판단과 실제 출력 원문 {#benchmark-outputs}

실제 출력 원문을 기준으로 본 각 항목의 품질 판단은 다음과 같습니다.

- **한국어 설명**: 문장이 자연스럽고 MoE의 "활성 메모리 절약 대 상주 메모리 증가" 트레이드오프를 정확히 짚었습니다. 다만 "4줄 이내" 제약을 넘겼고, `확보,별도의` 같은 띄어쓰기 누락과 `총 400B+`처럼 Qwen4-35B와 무관한 임의 예시가 섞였습니다.
- **Python LRU 캐시 코딩**: `__slots__`와 `head`, `tail` sentinel 노드를 활용해 경계 조건 분기 없이 깔끔한 O(1) 코드를 한 번에 작성했습니다. 엣지 케이스 처리와 가독성 모두 바로 써도 무리가 없는 수준입니다.
- **기사/건달 논리 추론**: 조건이 부족한 함정 문제를 억지로 찍지 않고, A만 확정되며 B는 두 경우 모두 성립한다는 점을 3가지 세계 표로 정확히 증명했습니다. 다만 5,070토큰(약 70초)을 사용해 단순 퍼즐 대비 사고 길이가 긴 편입니다.
- **병렬 툴 콜링**: 불필요한 `calculate`는 배제하고 `get_weather`와 `search_calendar` 두 함수만 정확한 스키마와 인자(`판교`, `celsius`, `2026-12-07`)로 1.39초 만에 동시 호출했습니다.
- **32K 긴 컨텍스트 니들 검색**: 24,687토큰 문서 정중앙에 숨긴 코드명, 담당자, 내선 번호를 누락이나 환각 없이 정확히 추출했습니다.

아래 항목을 펼치면 모델이 실제로 생성한 응답 원문을 그대로 확인할 수 있습니다.

<details markdown="1">
<summary><strong>1. 한국어 설명 (think=false, 281토큰, 75.0 tok/s)</strong></summary>

**프롬프트**: `Qwen4의 N-gram 임베딩 테이블과 MoE 구조가 로컬 실행 메모리 효율에 어떤 장단점을 주는지 한국어로 4줄 이내로 핵심만 설명해줘.`

**모델 출력 원문**:

> **장점:**
> - **MoE**: 전체 파라미터 중 일부 전문가(Expert)만 활성화하여, 추론 시 실제 연산·메모리 사용량을 대폭 절감. 총 파라미터가 커도 활성 메모리는 효율적.
> - **N-gram 임베딩 테이블**: 룩업 기반이라 추가 연산 없이 문맥 임베딩을 확보,별도의 인코더 계산 비용을 줄일 수 있음.
>
> **단점:**
> - **MoE**: 모든 전문가 가중치를 VRAM에 상주시켜야 하므로, **총 모델 메모리(디스크/VRAM 상주량)는 매우 커짐**. 예: 총 400B+ 파라미터 전부 로드 필요 → 소비급 GPU에서는 불가.
> - **N-gram 테이블**: 테이블 크기가 어휘·N-gram 범위에 따라 빠르게 팽창할 수 있어, **임베딩 자체의 메모리 오버헤드**가 무시 못 할 수준.
>
> **요약**: MoE는 "활성 메모리"는 절약하지만 "상주 메모리"는 크고, N-gram 테이블은 룩업 효율과 별개로 테이블 크기가 메모리 부담의 핵심 변수입니다.

</details>

<details markdown="1">
<summary><strong>2. Python LRU 캐시 코딩 (think=false, 73.4 tok/s)</strong></summary>

**프롬프트**: `Python으로 LRU 캐시를 OrderedDict 없이 이중 연결 리스트와 딕셔너리만으로 O(1) get/put 구현하고, 핵심 코드만 간결하게 보여줘.`

**모델 출력 원문**:

```python
class Node:
    """이중 연결 리스트 노드"""
    __slots__ = ('key', 'val', 'prev', 'next')

    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None


class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.map = {}                          # key → Node
        # sentinel(가짜) 노드: prev/next 경계 처리를 단순화
        self.head = Node()                     # HEAD (가장 최근 쪽)
        self.tail = Node()                     # TAIL (가장 오래된 쪽)
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: Node):
        """리스트에서 노드를 분리"""
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_front(self, node: Node):
        """HEAD 바로 뒤에 노드 삽입 (가장 최근)"""
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def _move_to_front(self, node: Node):
        self._remove(node)
        self._add_front(node)

    def get(self, key: int) -> int:
        if key not in self.map:
            return -1
        node = self.map[key]
        self._move_to_front(node)              # 접근 → 최근으로
        return node.val

    def put(self, key: int, value: int):
        if key in self.map:
            node = self.map[key]
            node.val = value
            self._move_to_front(node)
            return

        node = Node(key, value)
        self.map[key] = node
        self._add_front(node)

        if len(self.map) > self.cap:
            lru = self.tail.prev
            self._remove(lru)
            del self.map[lru.key]
```

</details>

<details markdown="1">
<summary><strong>3. 기사/건달 논리 추론 (think=true, 5,070토큰, 73.1 tok/s)</strong></summary>

**프롬프트**: `A, B, C 세 사람이 각각 참말만 하는 기사 또는 거짓말만 하는 건달입니다. A가 '우리 중 적어도 한 명은 건달이다'라고 말했고, B가 'A와 나는 같은 종류다'라고 말했습니다. C는 아무 말도 하지 않았습니다. A와 B는 각각 기사인가요, 건달인가요? 논리적으로 답해주세요.`

**모델 출력 원문** *(내부 Thinking 16,264자 후 최종 답변)*:

> **1단계: A의 신분은 확정됩니다**
> A가 건달이라고 가정해 봅시다. 그렇다면 A의 말 "우리 중 적어도 한 명은 건달이다"는 거짓이어야 합니다. 거짓이면 그 부정, 즉 "우리 중 건달이 아무도 없다(모두 기사다)"가 참입니다. 그런데 A 자신이 건달이라 가정했으므로 모순입니다.
> **∴ A는 기사입니다.**
>
> **2단계: A의 말은 참이므로**
> A가 기사이므로 "적어도 한 명은 건달"이 참입니다. A는 기사이므로, B와 C 중 적어도 한 명은 건달입니다.
>
> **3단계: B의 발화 검토**
> B의 말: "A와 나는 같은 종류다"
> - (경우 1) B가 기사인 경우: 발화가 참 → A도 기사. 모순 없음. C가 건달이면 성립 → `(A기사, B기사, C건달)`
> - (경우 2) B가 건달인 경우: 발화가 거짓 → A와 B는 서로 다른 종류. 모순 없음 → `(A기사, B건달, C기사)`, `(A기사, B건달, C건달)`
>
> **결론**: A는 기사로 유일하게 확정되지만, B는 기사인지 건달인지 확정할 수 없습니다.

| 경우 | A | B | C |
| --- | --- | --- | --- |
| 1 | 기사 | 기사 | 건달 |
| 2 | 기사 | 건달 | 기사 |
| 3 | 기사 | 건달 | 건달 |

</details>

<details markdown="1">
<summary><strong>4. 병렬 툴 콜링 (think=false, 1.39초, 73.7 tok/s)</strong></summary>

**프롬프트**: `판교 현재 날씨(섭씨) 확인해 주고, 2026년 12월 7일 일정도 같이 조회해 줘.` (제공 도구: `get_weather`, `calculate`, `search_calendar`)

**모델 반환 `tool_calls` 원문**:

```json
[
  {
    "id": "srTE2RPZD1qsZCpssTd4eqGaKSvaaCKp",
    "function": {
      "index": 0,
      "name": "get_weather",
      "arguments": {
        "city": "판교",
        "unit": "celsius"
      }
    }
  },
  {
    "id": "wpJULsMroSxzwrPXM7PG2NUFGAVfGADz",
    "function": {
      "index": 1,
      "name": "search_calendar",
      "arguments": {
        "date": "2026-12-07"
      }
    }
  }
]
```

</details>

<details markdown="1">
<summary><strong>5. 32K 긴 컨텍스트 니들 검색 (24,687토큰 입력, 프리필 1,617.7 tok/s, 생성 65.7 tok/s)</strong></summary>

**입력 구성**: 분산 시스템과 KV 캐시 관련 한국어 기술 문단을 300회 반복한 24,687토큰 문서의 정중앙에 아래 문장 한 줄을 삽입한 뒤 추출을 요청했습니다.

`비밀 프로젝트 코드명은 'ORION-7492-SEOUL'이며, 최종 배포 담당자는 김준호(내선 8841)이다.`

**모델 출력 원문**:

> 요청하신 정보를 추출해 드리겠습니다.
>
> - **비밀 프로젝트 코드명:** ORION-7492-SEOUL
> - **최종 배포 담당자:** 김준호 (내선 8841)

</details>

## 마리오 스타일 2D 플랫포머 원샷 생성과 직접 플레이 {#mario}

외부 라이브러리, 이미지, 폰트 없이 단일 `index.html`로 마리오 스타일 2D 횡스크롤 게임을 만드는 프롬프트를 `think=false`, `num_ctx=16384`, `num_predict=14000`, `temperature=0.4`로 실행했습니다.

- **생성 지표**: **1,327줄 (32.2KB, 12,417토큰)**, 생성 속도 **70.8 tok/s**, 총 185.29초, `done_reason: "stop"`
- **Playwright 실행 검증**: 헤드리스 Chrome에서 `Enter` 시작, 우측 이동과 점프 반복, `P` 일시정지까지 실행한 결과 **콘솔과 페이지 오류 0건**이었습니다.

아래 화면을 클릭한 뒤 `Enter`를 누르면 모델이 생성한 원본 게임을 바로 플레이할 수 있습니다. ([새 탭에서 크게 열기](/assets/demos/2026-12-05-qwen4-mario.html))

<div style="position:relative;width:100%;max-width:860px;aspect-ratio:16/10;border:1px solid #333;border-radius:8px;overflow:hidden;margin:1.2rem 0;background:#0b0b1a;">
  <iframe src="/assets/demos/2026-12-05-qwen4-mario.html"
    title="Qwen4-35B-A3B가 생성한 2D 플랫포머 게임 크리스탈 러너"
    loading="lazy"
    style="width:100%;height:100%;border:0;"></iframe>
</div>
_게임 화면을 한 번 클릭해 포커스를 맞춘 뒤 Enter로 시작한다. 조작: 좌우 화살표 이동, Space 또는 위 화살표 점프, Shift 달리기, P 일시정지._

Playwright로 캡처한 화면은 아래와 같습니다.

![크리스탈 러너 타이틀 화면](/assets/images/2026-12-05-qwen4-mario-title.png){: w="1024" h="640" }
_원샷으로 생성된 타이틀 화면 "크리스탈 러너". 오리지널 시안 크리스탈 주인공과 조작 안내가 깔끔하게 배치됐다._

![크리스탈 러너 인게임 시작 화면](/assets/images/2026-12-05-qwen4-mario-start.png){: w="1024" h="640" }
_인게임 시작 화면. 상단 HUD, 주인공, 붉은 원형 적, 벽돌과 물음표 블록, 회전 코인, 초록 파이프가 모두 코드로 그려졌다._

![크리스탈 러너 게임 오버 화면](/assets/images/2026-12-05-qwen4-mario-gameover.png){: w="1024" h="640" }
_자동 테스트 스크립트가 초반 구덩이에 연속으로 빠져 목숨이 3에서 0이 된 뒤 표시된 게임 오버 화면._

### 직접 플레이해 보니 조작성이 불편한 이유 {#mario-controls}

화면 구성과 콘솔 오류 0건은 인상적이지만, 실제로 키보드를 잡고 플레이해 보면 **조작감이 꽤 불편합니다.** 대표적으로 **속도가 지나치게 빠르고**, **스페이스 키로 점프가 잘 안 되는 경우**가 자주 생깁니다. 생성된 코드를 열어 확인해 보니 원인이 명확했습니다.

1. **120Hz 맥북 화면에서 2배속으로 동작하는 게임 루프**
   게임 루프가 `dt`(프레임 간 경과 시간) 보정 없이 `requestAnimationFrame` 한 틱마다 고정 픽셀만큼 이동하고 중력을 더합니다.

   ```javascript
   function gameLoop(){
     update();
     draw();
     requestAnimationFrame(gameLoop);
   }
   ```

   60Hz 모니터를 가정한 `maxSpeed = 5`, `gravity = 0.45` 같은 상수가 120Hz ProMotion 맥북 디스플레이에서는 초당 120번 실행됩니다. 이동, 점프, 낙하, 적의 움직임이 전부 **2배속**으로 빨라져 정밀한 착지가 어렵습니다.

2. **점프 버퍼와 코요테 타임이 없는 엄격한 점프 판정**
   점프 조건이 아래 한 줄로만 작성되어 있습니다.

   ```javascript
   if ((justPressed['Space'] || justPressed['ArrowUp'] || justPressed['KeyW']) && player.onGround) {
     player.vy = jumpForce;
     player.onGround = false;
     ...
   }
   ```

   착지하기 딱 1프레임 전에 스페이스를 누르면 `player.onGround`가 `false`라 입력이 버려지고(점프 버퍼 없음), 발판 끝을 아주 살짝 지나친 순간에 눌러도 즉시 `onGround`가 `false`가 되어 점프가 씹힙니다(코요테 타임 없음). 2배속으로 빠르게 달리는 상황과 겹치면서 체감상 "스페이스 점프가 잘 안 먹힌다"는 느낌을 크게 줍니다.

3. **레벨 디자인의 어색한 배치**
   시작 발판 바로 앞에 2타일 구덩이가 있어 초반 난이도가 갑작스럽고, 화면 우측의 초록 파이프 기둥 위에 바닥 타일이 겹쳐 얹혀 있는 부분도 보입니다.

원샷으로 1,300줄짜리 무오류 게임을 뽑아내는 능력은 뛰어나지만, 실제 손맛을 잡으려면 `dt` 기반 물리 정규화와 점프 버퍼, 코요테 타임 추가를 후속 프롬프트로 지시해야 합니다.

## 자기가 만든 게임 화면을 비전으로 분석해 보기 {#vision}

Playwright가 캡처한 인게임 시작 화면(`02-start.png`)을 그대로 Qwen4의 비전 입력(`images`)으로 넣고, 상단 HUD 읽기, 화면 요소 묘사, 개선할 점 1~2가지를 한국어로 물었습니다.

![Qwen4 비전 테스트 인식 성공 영역과 누락 영역 비교](/assets/images/2026-12-05-qwen4-vision-annotated.png){: w="1024" h="640" }
_상단 HUD 6개 텍스트와 주인공, 붉은 적, 코인과 물음표 블록은 정확히 읽었지만 우측 초록 파이프 2개는 인식에서 빠졌다._

- **잘한 점**: 상단 HUD의 6개 항목(`점수: 0`, `코인: 0`, `목숨: 3`, `시간: 300`, `스테이지: 1`, `수정 동굴`)을 한 글자도 틀리지 않고 정확히 읽었습니다. 좌측 하단 주인공, 중앙 플랫폼의 붉은 적, 공중 코인과 물음표 블록, 바닥 구덩이도 정확히 묘사했습니다.
- **아쉬운 점**: 화면 우측에 초록색 파이프가 이미 2개 있는데도, 개선점 항목에서 "파이프 등 다양한 지형 요소가 추가되면 좋겠다"고 답했습니다. 작은 텍스트 OCR은 뛰어났지만 화면 가장자리 오브젝트 인식을 놓쳤습니다.

<details markdown="1">
<summary><strong>비전 테스트 실제 출력 원문 보기 (347토큰, 73.3 tok/s)</strong></summary>

> 1) **상단 HUD에 표시된 항목과 값**
> - **점수:** 0
> - **코인:** 0
> - **목숨:** 3
> - **시간:** 300
> - **스테이지:** 1
> - **우측 텍스트:** 수정 동굴 (현재 스테이지 이름으로 추정)
>
> 2) **화면 속 요소 묘사**
> - **주인공:** 화면 좌측 하단에 있는 눈과 입이 있는 하얀색/하늘색의 작은 네모난 캐릭터입니다.
> - **적:** 중앙 공중 플랫폼 위에 있는 눈이 달린 붉은색 타원형(버섯 모양)의 적입니다.
> - **장애물:** 발판을 사이사이 끊어지게 하는 지형의 틈(구덩이)이 장애물로 작용합니다.
> - **아이템:** 공중 블록 위와 위에 떠 있는 노란색 동전(코인)과, 물음표가 적힌 히트 블록이 있습니다.
>
> 3) **어색하거나 개선할 점**
> - **배경과 전경의 간격 부족:** 배경의 산 봉우리들이 바닥(갈색 블록)과 딱 맞닿아 있어, 깊이감(원근감)이 부족하고 배경이 답답하게 느껴집니다.
> - **단조로운 발판 디자인:** 지면과 공중의 발판이 모두 동일한 질감의 갈색 블록으로만 이루어져 있어 시각적 단조로움이 있으며, 벽이나pipe(파이프) 등 다양한 지형 요소가 추가되면 좋겠습니다.

</details>

## 잘 안 될 때와 남은 과제 {#troubleshooting}

- **`ollama pull qwen4:35b-a3b`가 `status 503`으로 실패할 때**: 출시 직후처럼 공식 레지스트리 R2에 트래픽이 몰릴 때 발생합니다. `ollama run hf.co/bartowski/Qwen4-35B-A3B-GGUF:IQ4_XS`처럼 Hugging Face GGUF를 직접 지정하면 바로 받을 수 있습니다.
- **구버전 Ollama에서 모델 로드가 안 될 때**: `Qwen4-35B-A3B`는 `v0.40.21` 이상이 필요합니다.
- **디스크 여유 공간 부족**: 테스트만 마쳤다면 아래 명령으로 32GB를 바로 회수할 수 있습니다.

```bash
ollama rm hf.co/bartowski/Qwen4-35B-A3B-GGUF:IQ4_XS
```

이번 테스트에서 아직 확인하지 못한 항목도 남겨 둡니다. 마리오 게임의 스테이지 2 진입과 깃발 클리어 화면은 수동 완주를 하지 않아 미검증 상태이며, 64K 이상 초장문 컨텍스트, 비디오 입력, Apple Silicon용 MLX(`oQ4e-mtp`) 빌드와의 속도 비교는 다음 테스트로 미뤘습니다.
