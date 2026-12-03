---
title: "[Part 2] LLM + RAG 기초 공부2"
excerpt: "사내규정 예시를 통한 LLM RAG 공부"
categories: llm
tags:
  - Python
  - LLM
  - RAG
  - LlamaIndex
  - 머신러닝
  - chunk_size
  - overlap
  - top_k
  - 최근접 이웃 탐색
toc: true
toc_sticky: true
---

LLM에게 사내 규정을 물어보면 어떻게 될까? 답은 그럴듯하게 나온다. 하지만 그 답이 우리 회사 규정과 맞는지는 알 수 없다. 모델은 우리 회사 문서를 본 적이 없기 때문이다.

이 글은 이 문제를 RAG와 LlamaIndex로 푸는 기초 과정을 6단계로 정리한다. 모든 단계는 같은 시나리오를 이어서 쓴다. 가상의 사내 휴가 규정에 "입사 첫 해 연차는 며칠인가?"를 묻는 상황이다. 주제를 바꾸지 않고 같은 문서를 단계마다 더 깊게 다룬다.

<br>

### 머신러닝과 대응시켜 보기

머신러닝을 해봤다면 RAG 파이프라인은 낯설지 않다. 각 단계가 ML 작업 흐름과 거의 일대일로 대응된다.

언듯 보면 비슷해 보이지만 결정적인 차이가 하나 있다. RAG는 모델 가중치를 바꾸지 않는다는 점이다. 즉, 학습이 아니라 검색이 핵심이다. 이 차이를 기억하면 뒤의 내용이 훨씬 쉬워진다.

---

## 1. LLM과 RAG, LlamaIndex의 역할

LLM이 모르는 내용을 물으면 어떻게 해야 할까? 물론 모델을 다시 학습시키는 방법도 있지만 규정이 바뀔 때마다 학습을 계속 반복할 수는 없다. 더 단순한 방법은 답하기 전에 관련 문서를 먼저 찾아서 질문과 함께 건네는 것이다. 오픈북 시험과 같다. 이를 조금 그럴싸한 말로 `검색 증강 생성(RAG)`이라고 한다.

<br>

### 용어 정리

| 용어 | 설명 |
| :--- | :--- |
| **LLM** | 텍스트 등의 입력을 받아 출력을 생성하는 언어 모델 |
| **RAG** | 검색한 근거를 활용하는 생성 방식 |
| **LlamaIndex** | 문서 로드, 분할, 색인, 질의를 연결해 주는 프레임워크. 모델이 아니다 |
| **인덱싱** | 나중에 검색할 수 있도록 문서를 준비하는 과정 |
| **쿼리** | 자료에 보내는 질문이나 검색 요청 |

<br>

### 전체 흐름

RAG는 두 단계로 나뉜다. 준비 단계는 문서가 바뀌지 않는 한 한 번만 하면 된다. 질문 단계는 질문이 들어올 때마다 반복된다.

<svg viewBox="0 0 680 236" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="RAG 전체 흐름: 준비 단계와 질문 단계">
<style>
.t{font:12px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.h{font:600 13.5px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.c{text-anchor:middle}
.e{text-anchor:end}
.g{fill:#eceff1;stroke:#90a4ae;stroke-width:1}
.ok{fill:#e3f4ea;stroke:#2e8b57;stroke-width:1}
.hi{fill:#fde8e4;stroke:#d9573f;stroke-width:1}
.ar{stroke:#78909c;stroke-width:1.5;fill:none}
.ah{fill:#78909c}
@media (prefers-color-scheme: dark){
.t,.h{fill:#e6edf3}
.g{fill:#2d333b;stroke:#768390}
.ok{fill:#16372a;stroke:#57ab7a}
.hi{fill:#4a2620;stroke:#e5765f}
.ar{stroke:#9aa7b2}
.ah{fill:#9aa7b2}
}
</style>
<defs><marker id="a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" class="ah"/></marker></defs>
<text class="h" x="18" y="22">RAG 전체 흐름</text>
<text class="t" x="18" y="42">준비 단계 · 문서마다 1회</text>
<rect class="ok" x="18" y="48" width="140" height="44" rx="6"/><text class="t c" x="88" y="74">문서 로드</text>
<rect class="ok" x="186" y="48" width="140" height="44" rx="6"/><text class="t c" x="256" y="74">조각 분할</text>
<rect class="hi" x="354" y="48" width="140" height="44" rx="6"/><text class="t c" x="424" y="74">임베딩 변환</text>
<rect class="ok" x="522" y="48" width="140" height="44" rx="6"/><text class="t c" x="592" y="74">벡터 색인 저장</text>
<line class="ar" x1="158" y1="70" x2="184" y2="70" marker-end="url(#a1)"/>
<line class="ar" x1="326" y1="70" x2="352" y2="70" marker-end="url(#a1)"/>
<line class="ar" x1="494" y1="70" x2="520" y2="70" marker-end="url(#a1)"/>
<path class="ar" d="M592 92 V116 H340 V138" marker-end="url(#a1)"/>
<text class="t e" x="584" y="110">저장된 색인 조회</text>
<text class="t" x="18" y="130">질문 단계 · 질문마다 반복 ↻</text>
<rect class="g" x="14" y="140" width="116" height="44" rx="6"/><text class="t c" x="72" y="166">질문 입력</text>
<rect class="hi" x="148" y="140" width="116" height="44" rx="6"/><text class="t c" x="206" y="166">질문 임베딩</text>
<rect class="ok" x="282" y="140" width="116" height="44" rx="6"/><text class="t c" x="340" y="166">유사 조각 검색</text>
<rect class="hi" x="416" y="140" width="116" height="44" rx="6"/><text class="t c" x="474" y="166">LLM 답변 생성</text>
<rect class="g" x="550" y="140" width="116" height="44" rx="6"/><text class="t c" x="608" y="166">답변 출력</text>
<line class="ar" x1="130" y1="162" x2="146" y2="162" marker-end="url(#a1)"/>
<line class="ar" x1="264" y1="162" x2="280" y2="162" marker-end="url(#a1)"/>
<line class="ar" x1="398" y1="162" x2="414" y2="162" marker-end="url(#a1)"/>
<line class="ar" x1="532" y1="162" x2="548" y2="162" marker-end="url(#a1)"/>
<rect class="g" x="18" y="204" width="14" height="14" rx="3"/><text class="t" x="38" y="215">입출력</text>
<rect class="ok" x="100" y="204" width="14" height="14" rx="3"/><text class="t" x="120" y="215">로컬 처리 (저비용)</text>
<rect class="hi" x="250" y="204" width="14" height="14" rx="3"/><text class="t" x="270" y="215">모델 호출 (비용 발생)</text>
</svg>

색은 단계 순서가 아니라 역할을 나타낸다. 임베딩과 LLM 생성은 모델 호출이라 비용이 드는 지점이다. 문서를 바꾸지 않는 한 준비 단계를 다시 돌릴 필요는 없다.

<br>

### 예시: 같은 질문, 두 가지 방식

이 글 전체에서 쓸 시나리오다. 가상의 휴가 규정 `vacation_policy.txt`에는 아래 내용이 들어 있다고 하자.

```text
제5조 (연차휴가)
1. 입사 첫 해에는 1개월 개근 시 1일씩 발생하며 최대 11일을 부여한다.
2. 1년 이상 근속한 직원에게는 15일을 부여한다.
```

| 방식 | 모델이 받는 입력 | 기대 결과 |
| :--- | :--- | :--- |
| LLM 단독 | 질문만 | 일반적인 기준으로 추측한 답. 회사 규정과 다를 수 있다 |
| RAG | 질문 + 제5조 조각 | 규정 근거에 맞춘 답 |

LlamaIndex로는 아래 세 줄이 전체 흐름의 맛보기다. 각 줄의 내부는 이후 장에서 하나씩 풀어 본다.

```python
from llama_index.core import SimpleDirectoryReader, VectorStoreIndex

docs = SimpleDirectoryReader("data").load_data()         # 문서 로드
index = VectorStoreIndex.from_documents(docs)            # 분할 + 임베딩 + 색인
print(index.as_query_engine().query("입사 첫 해 연차는 며칠인가?"))
```

기본 설정에서는 OpenAI 모델을 쓰기 때문에 `OPENAI_API_KEY`가 필요하다. 이 부분은 바로 다음 장에서 다룬다.

<br>

### 생각해 볼 질문

| 질문 | 답 |
| :--- | :--- |
| RAG가 모든 답변의 사실성을 보장하나요? | 아니다. 엉뚱한 조각이 검색되거나 필요한 조각이 빠지면 오답이 나올 수 있다. 검색 품질이 답변 품질의 상한을 정한다 |
| LlamaIndex가 LLM 모델 자체인가요? | 아니다. 모델을 호출하고 문서를 다루는 도구 모음이다. 모델은 따로 지정한다 |

---

## 2. API 키와 환경 변수, LLM 호출

왜 API 키를 코드에 직접 적으면 안 될까? 물론 직접 적는 것이 가장 빠르다. 하지만 그 파일이 Git에 올라가는 순간 키는 공개된 것과 같다. 키는 현관 비밀번호와 같아서 문 앞에 붙여 두지 않는다. 비밀번호는 집 안에 두고, 문을 열 때만 꺼내 쓴다. 이를 설정과 코드의 분리라고 한다.

<br>

### 용어 정리

| 용어 | 정의 |
| :--- | :--- |
| **API** | 프로그램끼리 기능을 요청하는 인터페이스 |
| **API 키** | 계정 권한을 가진 비밀 인증 값 |
| **환경 변수** | 프로세스가 실행 환경에서 읽는 설정 |
| **모델 이름** | 호출할 모델을 지정하는 식별자 |
| **timeout** | 요청 대기 시간을 제한하는 설정 |

<br>

### 키를 코드 밖으로 빼기

프로젝트 루트에 `.env` 파일을 만들고, 반드시 `.gitignore`에 추가한다.

```text
# .env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
```

```text
# .gitignore
.env
```

모델 이름은 시점에 따라 바뀔 수 있으므로 계정에서 사용 가능한 이름으로 교체한다. 코드에 박아 두지 않고 환경 변수로 받는 이유도 여기에 있다.

<br>

### 응답, 오류, 비용 구분하기

호출 결과는 크게 네 가지로 나뉜다.

| 상황 | 대표 증상 | 의미 | 조치 |
| :--- | :--- | :--- | :--- |
| 정상 | `resp.text` 반환 | 호출 성공. 토큰 수만큼 비용 발생 | 사용량 확인 |
| 인증 실패 | `AuthenticationError` (401) | 키가 틀렸거나 만료됨 | 키와 환경 변수 이름 확인 |
| 한도 초과 | `RateLimitError` (429) | 요청이 너무 잦거나 크레딧이 부족함 | 잠시 대기 후 재시도, 결제 상태 확인 |
| 시간 초과 | `APITimeoutError` | 설정한 timeout 안에 응답이 없음 | timeout 조정, 재시도 |

<br>

### 예시: 규정 문서 없이 LLM 호출하기

1장의 질문을 문서 없이 모델에 그대로 보낸다. 이후 장에서 문서를 붙였을 때와 비교하기 위한 기준선이다.

```python
import os
import openai
from dotenv import load_dotenv
from llama_index.llms.openai import OpenAI

load_dotenv()  # .env 내용을 환경 변수로 올린다

if not os.environ.get("OPENAI_API_KEY"):
    raise RuntimeError("OPENAI_API_KEY가 설정되지 않았다")

llm = OpenAI(
    model=os.environ.get("OPENAI_MODEL", "gpt-4o-mini"),
    timeout=30,       # 초 단위. 무한 대기를 막는다
    max_retries=2,
)

try:
    resp = llm.complete("우리 회사 입사 첫 해 연차는 며칠이야?")
    print(resp.text)
except openai.AuthenticationError:
    print("키 오류: 키 값과 환경 변수 이름을 확인한다")
except openai.RateLimitError:
    print("한도 오류: 대기 후 재시도하거나 결제 상태를 확인한다")
except openai.APITimeoutError:
    print("시간 초과: timeout 값을 늘리거나 재시도한다")
```

모델은 우리 회사 규정을 모르므로 일반적인 설명을 내놓을 것이다. 문서를 붙여야 하는 이유가 여기서 드러난다.

<br>

### 생각해 볼 질문

| 질문 | 답 |
| :--- | :--- |
| 키를 파이썬 파일에 직접 적어도 되나요? | 개인 노트북에서 잠깐 쓰는 경우에도 피하는 것이 좋다. 파일을 공유하거나 커밋하는 순간 유출된다. 환경 변수나 `.env`를 쓴다 |
| 로컬 모의 테스트가 실제 계정의 호출 성공을 보장하나요? | 아니다. 모의 테스트는 코드 연결이 맞는지만 확인한다. 키 권한, 한도, 네트워크는 실제 호출로만 확인된다 |

---

## 3. SimpleDirectoryReader로 TXT 읽기

모델에 문서를 건네려면 먼저 문서를 읽어야 한다. 파일을 열어 문자열로 바꾸는 일은 간단해 보인다. 하지만 폴더 안 파일이 여러 개이고 형식이 섞여 있으면 얘기가 달라진다. 이걸 대신 처리해 주는 도구를 데이터 로더라고 한다.

<br>

### 용어 정리

| 용어 | 정의 |
| :--- | :--- |
| **Document** | 텍스트와 메타데이터를 담는 문서 객체 |
| **메타데이터** | 파일 이름 등 문서를 설명하는 정보 |
| **경로** | 파일 또는 폴더의 위치 |
| **인코딩** | 텍스트 파일의 문자 해석 방식 |

<br>

### Document의 구성

| 구성 요소 | 접근 방법 | 예시 |
| :--- | :--- | :--- |
| 텍스트 | `doc.text` | 제5조 (연차휴가) ... |
| 메타데이터 | `doc.metadata` | `file_name`, `file_path`, `file_type` 등 |
| 식별자 | `doc.doc_id` | 자동 생성되는 고유 ID |

<br>

### 예시: 규정 TXT를 Document로 읽기

경로는 실행 위치에 따라 달라지지 않도록 현재 파일 기준으로 만든다. 폴더 전체를 읽을 때는 확장자를 제한하는 것이 안전하다.

```python
from pathlib import Path
from llama_index.core import SimpleDirectoryReader

BASE = Path(__file__).resolve().parent
reader = SimpleDirectoryReader(
    input_dir=BASE / "data",
    required_exts=[".txt"],   # 다른 형식이 섞여 있어도 txt만 읽는다
    encoding="utf-8",         # 한글 파일은 인코딩을 명시하는 것이 좋다
)
docs = reader.load_data()

print(len(docs))                 # 읽은 Document 수
print(docs[0].text[:80])         # 본문 앞부분
print(docs[0].metadata)          # {'file_name': 'vacation_policy.txt', ...}
```

메타데이터는 본문과 별개의 필드다. 다만 기본 설정에서는 메타데이터가 임베딩과 LLM 입력 텍스트에 함께 붙는다. 실제로 모델에 들어가는 형태는 아래처럼 확인할 수 있다.

```python
from llama_index.core.schema import MetadataMode

print(docs[0].get_content(metadata_mode=MetadataMode.NONE))  # 본문만
print(docs[0].get_content(metadata_mode=MetadataMode.LLM))   # 메타데이터 포함
```

<br>

### 생각해 볼 질문

| 질문 | 답 |
| :--- | :--- |
| 읽을 폴더에 아무 파일이나 넣어도 괜찮나요? | 권장하지 않는다. 폴더 안에서 지원하는 형식은 모두 읽히므로 `required_exts`나 `input_files`로 범위를 좁히는 것이 좋다 |
| 메타데이터는 답변 생성용 본문과 같은가요? | 별개의 필드지만, 기본값으로는 모델 입력에 함께 들어간다. 불필요한 정보(경로 등)는 `excluded_llm_metadata_keys`로 빼는 것이 좋다 |

---

## 4. PDF와 Web 텍스트 로드

같은 규정이 이번에는 PDF와 사내 공지 웹페이지로 존재한다고 하자. 파일 형식이 달라도 `SimpleDirectoryReader`에 넣으면 읽히니 끝일까? 그렇지 않다. 읽혔다는 것과 제대로 읽었다는 것은 다르다. 그래서 추출한 텍스트를 원문과 비교하는 단계가 꼭 필요하다.

<br>

### 용어 정리

| 용어 | 정의 |
| :--- | :--- |
| **텍스트 PDF** | 문자 정보를 포함한 PDF |
| **스캔 PDF** | 페이지 이미지 중심의 PDF |
| **OCR** | 이미지 속 문자를 인식하는 별도 과정 |
| **HTML** | 웹 문서의 구조를 표현하는 형식 |

<br>

### 형식별 특징

| 형식 | 읽는 방법 | 흔한 문제 | 점검 방법 |
| :--- | :--- | :--- | :--- |
| 텍스트 PDF | `SimpleDirectoryReader` (기본 PDF 리더, 페이지당 Document 1개) | 표·다단 레이아웃의 순서 깨짐 | 원문과 눈으로 대조 |
| 스캔 PDF | OCR 도구를 별도로 사용 | 텍스트가 비어 있거나 거의 없음 | `len(doc.text.strip())` |
| Web HTML | `SimpleWebPageReader` 등 | 메뉴, 푸터, 광고 문구가 섞임 | 추출 문자열 앞뒤 확인 |

<br>

### 로드 후 점검 순서

<svg viewBox="0 0 680 250" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="PDF와 Web 텍스트 로드 후 점검 순서">
<style>
.t{font:12px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.h{font:600 13.5px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.c{text-anchor:middle}
.g{fill:#eceff1;stroke:#90a4ae;stroke-width:1}
.ok{fill:#e3f4ea;stroke:#2e8b57;stroke-width:1}
.hi{fill:#fde8e4;stroke:#d9573f;stroke-width:1}
.ar{stroke:#78909c;stroke-width:1.5;fill:none}
.ah{fill:#78909c}
@media (prefers-color-scheme: dark){
.t,.h{fill:#e6edf3}
.g{fill:#2d333b;stroke:#768390}
.ok{fill:#16372a;stroke:#57ab7a}
.hi{fill:#4a2620;stroke:#e5765f}
.ar{stroke:#9aa7b2}
.ah{fill:#9aa7b2}
}
</style>
<defs><marker id="a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" class="ah"/></marker></defs>
<text class="h" x="18" y="22">PDF · Web 로드 후 점검 항목</text>
<rect class="g" x="18" y="36" width="300" height="40" rx="6"/><text class="t c" x="168" y="60">doc.text가 거의 비어 있는가?</text>
<line class="ar" x1="318" y1="56" x2="344" y2="56" marker-end="url(#a2)"/>
<rect class="hi" x="346" y="36" width="316" height="40" rx="6"/><text class="t c" x="504" y="60">예: 스캔 PDF 의심, OCR 별도 적용 ↻</text>
<rect class="g" x="18" y="88" width="300" height="40" rx="6"/><text class="t c" x="168" y="112">PDF 원문과 추출 텍스트가 어긋나는가?</text>
<line class="ar" x1="318" y1="108" x2="344" y2="108" marker-end="url(#a2)"/>
<rect class="hi" x="346" y="88" width="316" height="40" rx="6"/><text class="t c" x="504" y="112">예: 레이아웃·표 깨짐, 원문 대조 후 재추출 ↻</text>
<rect class="g" x="18" y="140" width="300" height="40" rx="6"/><text class="t c" x="168" y="164">웹 텍스트에 메뉴·푸터가 섞였는가?</text>
<line class="ar" x1="318" y1="160" x2="344" y2="160" marker-end="url(#a2)"/>
<rect class="hi" x="346" y="140" width="316" height="40" rx="6"/><text class="t c" x="504" y="164">예: 본문 영역만 골라 추출 ↻</text>
<rect class="ok" x="18" y="196" width="644" height="40" rx="6"/><text class="t c" x="340" y="220">모두 아니오: 인덱싱 단계로 진행</text>
</svg>

회색은 점검 질문, 코랄은 추가 작업이 필요한 경우, 초록은 통과를 뜻한다. 질문에 "예"라면 조치 후 다시 점검한다.

<br>

### 예시: 같은 규정을 PDF와 Web에서 읽기

PDF는 3장과 같은 방식으로 읽는다. 스캔 여부는 텍스트 길이로 대략 판단한다.

```python
from llama_index.core import SimpleDirectoryReader

pdf_docs = SimpleDirectoryReader(
    input_files=["data/vacation_policy.pdf"]
).load_data()

for d in pdf_docs:
    n = len(d.text.strip())
    print(d.metadata.get("page_label"), n)   # 페이지별 글자 수
    if n == 0:
        print("  -> 텍스트 없음. 스캔 PDF라면 OCR이 필요하다")
```

웹페이지는 별도 리더 패키지를 설치해서 읽는다.

```python
# pip install llama-index-readers-web html2text
from llama_index.readers.web import SimpleWebPageReader

web_docs = SimpleWebPageReader(html_to_text=True).load_data(
    ["https://example.com/notice/vacation"]
)
text = web_docs[0].text
print(text[:200])    # 앞부분에 메뉴 문구가 섞이지 않았는지 본다
print(text[-200:])   # 뒷부분에 푸터가 섞이지 않았는지 본다
```

문서 전체가 아니라 본문 영역만 필요하다면 `requests`와 `BeautifulSoup`으로 직접 골라낸 뒤 `Document`를 만드는 것이 좋다.

```python
import requests
from bs4 import BeautifulSoup
from llama_index.core import Document

html = requests.get("https://example.com/notice/vacation", timeout=10).text
article = BeautifulSoup(html, "html.parser").find("article")
doc = Document(
    text=article.get_text("\n", strip=True),
    metadata={"source": "https://example.com/notice/vacation"},
)
```

<br>

### 생각해 볼 질문

| 질문 | 답 |
| :--- | :--- |
| PDF 파일이면 모든 글자를 자동으로 읽나요? | 아니다. 텍스트 PDF만 읽힌다. 스캔 PDF는 페이지가 이미지라서 OCR을 따로 거쳐야 한다 |
| 웹 페이지의 전체 문자열이 항상 본문인가요? | 아니다. 메뉴, 푸터, 광고가 함께 추출되기 쉽다. 이런 문구가 임베딩에 섞이면 검색 품질이 떨어진다 |

---

## 5. 문서 분할과 임베딩, 벡터 색인

규정 문서 전체를 통째로 모델에 넘기면 안 될까? 짧은 문서라면 가능하다. 하지만 문서가 수백 쪽이면 입력 한도와 비용이 문제가 된다. 그래서 문서를 작은 조각으로 나누고, 질문과 관련 있는 조각만 골라서 쓴다. 책을 쪽 단위로 잘라 색인 카드에 붙이는 일과 비슷하다.

<br>

### 용어 정리

| 용어 | 정의 |
| :--- | :--- |
| **Node** | 원문에서 나눈 검색용 조각 |
| **임베딩** | 텍스트를 나타내는 수치 벡터 |
| **chunk_size** | 분할할 조각의 목표 크기 설정 |
| **overlap** | 인접 조각 사이에 겹치는 분량 |
| **벡터 색인** | 질문과 가까운 벡터를 찾기 위해 임베딩을 저장한 구조 |

<br>

### Document와 Node의 차이

| 구분 | Document | Node |
| :--- | :--- | :--- |
| 단위 | 파일이나 페이지 단위의 원문 | 검색을 위해 잘라 낸 조각 |
| 크기 | 제한 없음 | chunk_size 기준 |
| 임베딩 | 직접 붙지 않음 | 조각마다 벡터 하나 |
| 출처 추적 | 파일 메타데이터 | `ref_doc_id`로 원본 Document 연결 |

<br>

### 분할 구조

<svg viewBox="0 0 680 256" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Document가 겹침을 포함해 여러 Node로 나뉘는 구조">
<style>
.t{font:12px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.h{font:600 13.5px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.c{text-anchor:middle}
.g{fill:#eceff1;stroke:#90a4ae;stroke-width:1}
.ok{fill:#e3f4ea;stroke:#2e8b57;stroke-width:1}
.hi{fill:#fde8e4;stroke:#d9573f;stroke-width:1}
.ar{stroke:#78909c;stroke-width:1.5;fill:none}
.ah{fill:#78909c}
@media (prefers-color-scheme: dark){
.t,.h{fill:#e6edf3}
.g{fill:#2d333b;stroke:#768390}
.ok{fill:#16372a;stroke:#57ab7a}
.hi{fill:#4a2620;stroke:#e5765f}
.ar{stroke:#9aa7b2}
.ah{fill:#9aa7b2}
}
</style>
<defs><marker id="a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" class="ah"/></marker></defs>
<text class="h" x="18" y="22">Document 하나가 여러 Node로 나뉜다</text>
<rect class="g" x="18" y="34" width="644" height="32" rx="6"/><text class="t c" x="340" y="54">Document: 규정 원문 전체 텍스트</text>
<line class="ar" x1="140" y1="66" x2="140" y2="98" marker-end="url(#a3)"/>
<text class="t" x="150" y="86">분할 (chunk_size, chunk_overlap)</text>
<rect class="ok" x="18" y="100" width="252" height="26" rx="4"/><text class="t c" x="144" y="117">Node 1</text>
<rect class="ok" x="230" y="136" width="252" height="26" rx="4"/><text class="t c" x="356" y="153">Node 2</text>
<rect class="ok" x="442" y="172" width="220" height="26" rx="4"/><text class="t c" x="552" y="189">Node 3</text>
<rect class="hi" x="230" y="100" width="40" height="62" fill-opacity="0.8"/>
<rect class="hi" x="442" y="136" width="40" height="62" fill-opacity="0.8"/>
<text class="t" x="280" y="117">겹침 구간(코랄)은 양쪽 Node에 함께 들어간다</text>
<text class="t" x="18" y="189">Node마다 임베딩 벡터 하나가 붙는다</text>
<line class="ar" x1="552" y1="198" x2="552" y2="212" marker-end="url(#a3)"/>
<rect class="hi" x="18" y="214" width="644" height="30" rx="6"/><text class="t c" x="340" y="233">Node → 임베딩 모델 → 수치 벡터 → VectorStoreIndex에 저장</text>
</svg>

겹침이 필요한 이유는 문장이 조각 경계에서 잘리는 일을 줄이기 위해서다. "입사 첫 해에는 ... 최대 11일을" 까지만 한 조각에 들어가고 "부여한다"가 다음 조각으로 넘어가면 의미가 끊긴다.

<br>

### 설정값 선택 기준

| 설정 | 작게 | 크게 |
| :--- | :--- | :--- |
| chunk_size | 검색이 정밀해지지만 문맥이 부족하다 | 문맥은 풍부하지만 관련 없는 내용이 섞인다 |
| chunk_overlap | 경계에서 문맥이 끊길 위험이 있다 | 중복 저장으로 조각 수와 비용이 늘어난다 |

머신러닝에서 학습률이나 배치 크기를 고르듯, chunk_size도 데이터에 맞춰 실험으로 정하는 하이퍼파라미터다.

<br>

### 예시: 규정 문서 분할하고 색인 만들기

처음에는 실제 API 대신 MockEmbedding으로 분할과 색인 생성이 도는지만 확인한다.

```python
from llama_index.core import VectorStoreIndex, MockEmbedding
from llama_index.core.node_parser import SentenceSplitter

splitter = SentenceSplitter(chunk_size=128, chunk_overlap=20)
nodes = splitter.get_nodes_from_documents(docs)

print(len(nodes))
for n in nodes[:2]:
    print(n.ref_doc_id, "|", n.get_content()[:50])

# 파이프라인 연결 확인용. 벡터에 의미가 없다
index = VectorStoreIndex(nodes, embed_model=MockEmbedding(embed_dim=8))
```

의미 검색 결과를 실제로 확인하려면 진짜 임베딩 모델로 바꾼다.

```python
from llama_index.embeddings.openai import OpenAIEmbedding

embed = OpenAIEmbedding(model="text-embedding-3-small")
index = VectorStoreIndex(nodes, embed_model=embed)

retriever = index.as_retriever(similarity_top_k=2)   # kNN의 k와 같은 역할
for r in retriever.retrieve("입사 첫 해 연차는 며칠인가?"):
    print(round(r.score, 3), r.node.get_content()[:60])
```

제5조가 포함된 조각이 위쪽에 나오는지 확인한다. 나오지 않는다면 chunk_size와 top_k부터 조정하는 것이 좋다.

<br>

### 생각해 볼 질문

| 질문 | 답 |
| :--- | :--- |
| chunk_size 128은 항상 한글 128글자인가요? | 아니다. 기본 분할기는 글자가 아니라 토큰 수를 기준으로 센다. 한글은 한 글자가 여러 토큰이 될 수 있어 실제 글자 수는 더 적다 |
| MockEmbedding으로 의미 검색 품질을 측정해도 되나요? | 안 된다. Mock 벡터는 의미를 담지 않는다. 연결 확인용으로만 쓰고, 품질은 실제 임베딩 모델로 측정한다 |

---

## 6. Settings.llm과 외부 모델 설정

지금까지는 모델을 코드 곳곳에서 따로 지정했다. 코드가 길어지면 어느 모델이 어디에 쓰이는지 놓치기 쉽다. 이걸 한곳에서 정하는 방법이 `Settings`다. 사무실의 기본 프린터와 비슷하다. 따로 지정하지 않으면 모두 기본 프린터로 나간다. 편하지만, 기본값이 바뀌면 모든 출력이 영향을 받는다.

<br>

### 용어 정리

| 용어 | 정의 |
| :--- | :--- |
| **Settings.llm** | 전역 기본 생성 모델 |
| **Settings.embed_model** | 전역 기본 임베딩 모델 |
| **명시적 전달** | 함수 인수로 사용할 모델을 직접 지정 |
| **전역 설정** | 같은 프로세스의 다른 코드에도 영향을 주는 기본값 |

<br>

### 생성 모델과 임베딩 모델

| 구분 | 역할 | 호출 시점 | 지정 위치 |
| :--- | :--- | :--- | :--- |
| 생성 모델 (llm) | 검색된 조각과 질문으로 답변 생성 | 질문 단계 | `Settings.llm` |
| 임베딩 모델 (embed_model) | 텍스트를 벡터로 변환 | 인덱싱과 질문 단계 | `Settings.embed_model` |

임베딩 모델은 색인을 만들 때와 질문할 때 같아야 한다. 모델이 다르면 벡터의 의미 공간이 달라져 검색 결과를 믿을 수 없다.

<br>

### 판단 순서

<svg viewBox="0 0 680 250" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Settings 사용 판단 순서와 실행 모드">
<style>
.t{font:12px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.h{font:600 13.5px 'Pretendard','Apple SD Gothic Neo','Malgun Gothic',sans-serif;fill:#1f2328}
.c{text-anchor:middle}
.g{fill:#eceff1;stroke:#90a4ae;stroke-width:1}
.ok{fill:#e3f4ea;stroke:#2e8b57;stroke-width:1}
.hi{fill:#fde8e4;stroke:#d9573f;stroke-width:1}
.ar{stroke:#78909c;stroke-width:1.5;fill:none}
.ah{fill:#78909c}
@media (prefers-color-scheme: dark){
.t,.h{fill:#e6edf3}
.g{fill:#2d333b;stroke:#768390}
.ok{fill:#16372a;stroke:#57ab7a}
.hi{fill:#4a2620;stroke:#e5765f}
.ar{stroke:#9aa7b2}
.ah{fill:#9aa7b2}
}
</style>
<defs><marker id="a4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" class="ah"/></marker></defs>
<text class="h" x="18" y="22">Settings 사용 판단과 실행 모드</text>
<rect class="g" x="18" y="36" width="300" height="40" rx="6"/><text class="t c" x="168" y="60">스크립트 하나에 모델 하나면 충분한가?</text>
<line class="ar" x1="318" y1="56" x2="344" y2="56" marker-end="url(#a4)"/>
<rect class="ok" x="346" y="36" width="316" height="40" rx="6"/><text class="t c" x="504" y="60">예: Settings.llm에 한 번 지정</text>
<rect class="g" x="18" y="88" width="300" height="40" rx="6"/><text class="t c" x="168" y="112">모듈마다 다른 모델이 필요한가?</text>
<line class="ar" x1="318" y1="108" x2="344" y2="108" marker-end="url(#a4)"/>
<rect class="ok" x="346" y="88" width="316" height="40" rx="6"/><text class="t c" x="504" y="112">예: llm=, embed_model= 인수로 직접 전달</text>
<rect class="g" x="18" y="140" width="300" height="40" rx="6"/><text class="t c" x="168" y="164">Settings 변경 전에 만든 색인이 있는가?</text>
<line class="ar" x1="318" y1="160" x2="344" y2="160" marker-end="url(#a4)"/>
<rect class="hi" x="346" y="140" width="316" height="40" rx="6"/><text class="t c" x="504" y="164">예: embed_model이 다르면 재색인 ↻</text>
<text class="t" x="18" y="192">실행 모드는 환경 변수로 전환한다</text>
<rect class="ok" x="18" y="198" width="316" height="40" rx="6"/><text class="t c" x="176" y="222">USE_MOCK=1: MockLLM · MockEmbedding</text>
<rect class="hi" x="346" y="198" width="316" height="40" rx="6"/><text class="t c" x="504" y="222">USE_MOCK=0: 실제 API 호출 (비용 발생)</text>
</svg>

<br>

### 예시: 모의 모드와 실제 모드 분리하기

2장에서 만든 LLM 호출, 5장에서 만든 임베딩 색인을 한 파일에서 모드만 바꿔 실행한다. 모의 모드에서 코드 연결을 먼저 확인하고, 이상이 없을 때만 실제 API를 부르는 방식이다.

```python
import os
from dotenv import load_dotenv
from llama_index.core import Settings, VectorStoreIndex, MockEmbedding
from llama_index.core.llms import MockLLM

load_dotenv()
USE_MOCK = os.environ.get("USE_MOCK", "1") == "1"

if USE_MOCK:
    Settings.llm = MockLLM()
    Settings.embed_model = MockEmbedding(embed_dim=8)
else:
    from llama_index.llms.openai import OpenAI
    from llama_index.embeddings.openai import OpenAIEmbedding

    Settings.llm = OpenAI(model=os.environ["OPENAI_MODEL"], timeout=30)
    Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")

index = VectorStoreIndex(nodes)   # Settings.embed_model 사용
engine = index.as_query_engine()  # Settings.llm 사용
print(engine.query("입사 첫 해 연차는 며칠인가?"))
```

일부 코드만 다른 모델을 써야 한다면 전역 값을 바꾸지 않고 인수로 직접 넘긴다.

```python
engine = index.as_query_engine(llm=other_llm)   # 이 엔진에만 적용
```

주의할 점이 하나 있다. `Settings`를 아무것도 지정하지 않고 실행하면 기본값으로 OpenAI 모델이 쓰이고 키가 있으면 실제 호출이 일어난다. 의도하지 않은 비용을 막으려면 시작 부분에서 Settings를 명시하는 것이 좋다.

<br>

### 생각해 볼 질문

| 질문 | 답 |
| :--- | :--- |
| Settings.llm에 임베딩 모델을 넣나요? | 아니다. `Settings.llm`은 답변 생성 모델이고, 임베딩 모델은 `Settings.embed_model`에 넣는다. 두 역할은 서로 다른 모델이다 |
| 전역 기본 설정은 언제 주의해야 하나요? | 여러 모듈이 한 프로세스에서 다른 모델을 써야 할 때, 그리고 설정을 바꾼 뒤 이미 만든 색인을 재사용할 때다. 이런 경우에는 명시적 전달이나 재색인이 필요하다 |

---

## 정리

| 장 | 핵심 | 확인할 것 |
| :---: | :--- | :--- |
| 1 | RAG는 검색한 근거로 답하는 방식이다. 모델 학습이 아니다 | 검색 품질이 답변 품질을 좌우한다 |
| 2 | 키와 모델 이름은 환경 변수로 분리한다 | 오류 종류별 대응, timeout |
| 3 | 로더가 파일을 Document로 바꾼다 | 폴더 범위 제한, 메타데이터 노출 |
| 4 | 형식마다 읽는 방식과 한계가 다르다 | 스캔 PDF, 웹 문구 혼입 |
| 5 | Document를 Node로 나누고 벡터로 색인한다 | chunk_size는 토큰 기준, 하이퍼파라미터 |
| 6 | Settings로 모델을 정하되 모드와 범위를 분리한다 | 임베딩 모델 일치, 재색인 |

여섯 장을 관통하는 원칙은 하나다. 각 단계의 결과를 눈으로 확인하고 다음 단계로 넘어가는 것이다. 문서가 제대로 읽혔는지, 조각이 적절히 나뉘었는지, 검색된 조각이 질문과 맞는지를 단계마다 출력해서 확인하는 것이 좋다.
