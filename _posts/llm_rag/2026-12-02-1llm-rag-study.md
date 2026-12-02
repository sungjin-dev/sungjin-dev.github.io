---
title: "[LLM RAG] Attention 논문이 대박인 이유"
excerpt: "기존 순환신경망 RNN의 한계와 구세주 트랜스포머의 등장"
categories: llm
tags:
  - Python
  - LLM
  - RAG
  - N-gram
  - Attention
  - Transformer
  - NLP
  - Bigram
  - 데이터 희소성
  - 순환 신경망
  - RNN
  - 은닉 상태
  - LSTM
  - GRU
  - 역전파
  - 기울기 소실
  - YOLO
  - 머신러닝
  - 트랜스포머
  - 어탠션
toc: true
toc_sticky: true
--- 

LLM과 RAG를 이해하려면 N-gram → 언어 모델(Language Model) → Attention → Transformer 순서로 연결해서 이해하는 것이 좋다.

N-gram과 Bigram은 Attention의 직접적인 구성 요소는 아니지만 자연어 처리(NLP)가 발전해 온 과정을 이해하는 데 중요한 개념이다. 

두 개념 모두 문장 안에서 단어가 어떤식으로 관계를 맺는지 다룬다는 공통점이 있지만, 접근 방식은 사뭇 다르다. 

## 1. N-gram이란?

N-gram은 문장에서 연속된 N개의 단어 또는 토큰을 하나의 묶음으로 취급하는 방법이다.

구글에 검색해보면 다음과 같이 정의내린다. 

**엔그램(N-gram)**은 **텍스트나 시퀀스 데이터를 연속된 N개 단위로 묶어 분석하는 자연어 처리 기법**이며, 
**N-gram 언어모델**은 앞선 N-1개 단어를 바탕으로 다음 단어가 나타날 확률을 계산합니다. [1, 2, 3, 4, 5]

굳이 인간이 쓰는 말을 `자연어`라고 구분짓는 이유는 컴퓨터의 입장에서 인간의 언어는 프로그래밍 언어, 즉 코드와 달리 이해할 수 없기 때문이다. 

그렇기 때문에 컴퓨터가 인간의 자연어를 이해하고 분석하거나 생성하도록 만드는 인공지능 분야를 **자연어 처리(NLP)**라고 한다. 

그냥 기본적인 상식정도로만 알아두자. 


N-gram은 쉽게 말해 문장을 일정한 크기로 잘라서 단어 사이의 패턴을 분석한다. 

예를 들어 다음 문장을 보자.

`나는 오늘 학교에 간다.`

공백을 기준으로 단어를 분리하면 다음과 같다

`나는 / 오늘 / 학교에 / 간다`

<N의 크기에 따른 비교>

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 560" width="100%" style="max-width: 800px; font-family: -apple-system, BlinkMacSystemFont, 'Malgun Gothic', '맑은 고딕', sans-serif; display: block;">
  <!-- 전체 배경 카드 -->
  <rect x="1" y="1" width="798" height="558" rx="16" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.5"/>

  <!-- ================= Section 1: Unigram ================= -->
  <text x="32" y="54" font-size="23" font-weight="700" fill="#111827">Unigram (1-gram)</text>
  
  <!-- 알약 뱃지들 -->
  <g transform="translate(32, 74)">
    <rect x="0" y="0" width="60" height="32" rx="16" fill="#e0f2fe"/>
    <text x="30" y="21" font-size="15" font-weight="600" fill="#0284c7" text-anchor="middle">나는</text>

    <rect x="70" y="0" width="60" height="32" rx="16" fill="#e0f2fe"/>
    <text x="100" y="21" font-size="15" font-weight="600" fill="#0284c7" text-anchor="middle">오늘</text>

    <rect x="140" y="0" width="74" height="32" rx="16" fill="#e0f2fe"/>
    <text x="177" y="21" font-size="15" font-weight="600" fill="#0284c7" text-anchor="middle">학교에</text>

    <rect x="224" y="0" width="60" height="32" rx="16" fill="#e0f2fe"/>
    <text x="254" y="21" font-size="15" font-weight="600" fill="#0284c7" text-anchor="middle">간다</text>
  </g>
  
  <text x="32" y="146" font-size="16" fill="#4b5563">단어 하나씩 독립적으로 분석</text>
  <line x1="32" y1="184" x2="768" y2="184" stroke="#e5e7eb" stroke-width="1"/>

  <!-- ================= Section 2: Bigram ================= -->
  <text x="32" y="236" font-size="23" font-weight="700" fill="#111827">Bigram (2-gram)</text>
  
  <g transform="translate(32, 256)">
    <rect x="0" y="0" width="98" height="32" rx="16" fill="#dcfce7"/>
    <text x="49" y="21" font-size="15" font-weight="600" fill="#15803d" text-anchor="middle">나는 오늘</text>

    <rect x="108" y="0" width="112" height="32" rx="16" fill="#dcfce7"/>
    <text x="164" y="21" font-size="15" font-weight="600" fill="#15803d" text-anchor="middle">오늘 학교에</text>

    <rect x="230" y="0" width="112" height="32" rx="16" fill="#dcfce7"/>
    <text x="286" y="21" font-size="15" font-weight="600" fill="#15803d" text-anchor="middle">학교에 간다</text>
  </g>
  
  <text x="32" y="328" font-size="16" fill="#4b5563">연속된 두 단어를 하나의 묶음으로 분석</text>
  <line x1="32" y1="366" x2="768" y2="366" stroke="#e5e7eb" stroke-width="1"/>

  <!-- ================= Section 3: Trigram ================= -->
  <text x="32" y="418" font-size="23" font-weight="700" fill="#111827">Trigram (3-gram)</text>
  
  <g transform="translate(32, 438)">
    <rect x="0" y="0" width="150" height="32" rx="16" fill="#f3e8ff"/>
    <text x="75" y="21" font-size="15" font-weight="600" fill="#7e22ce" text-anchor="middle">나는 오늘 학교에</text>

    <rect x="160" y="0" width="150" height="32" rx="16" fill="#f3e8ff"/>
    <text x="235" y="21" font-size="15" font-weight="600" fill="#7e22ce" text-anchor="middle">오늘 학교에 간다</text>
  </g>
  
  <text x="32" y="510" font-size="16" fill="#4b5563">연속된 세 단어를 하나의 묶음으로 분석</text>
</svg>


**앤그램의 바이그램(Bigram) 예시**

- 문장: `"나는 밥을 먹었다"`
- 토큰 분리: `"나는"`, `"밥을"`, `"먹었다"`
- 바이그램 쌍: `("나는", "**밥을**")`, `("**밥을**", "먹었다")` [1]
- 
이런식으로 포개지는 부분 overlap을 설정하는 방식이다. 
igram은 단순히 두 단어를 묶는 것에서 끝나지 않는다. 
대표적인 활용 방법은 **다음에 등장할 단어를 확률적으로 예측하는 것**

예를 들어 나는 다음에 밥을이 등장할 확률을 계산하는 식이야.
초기 통계적 언어 모델의 대표적인 접근 방식이었다. 

즉, N의 크기가 커질수록 더 긴 문맥을 하나의 단위로 살펴보게 된다. 

그러면 직관적으로 N이 크면 좋은거 아닌가 이런 생각을 할 수도 있고 어떤 Trade-off가 있는건 아닐까 의문이 들 수 있다. 

### **데이터 희소성(Data Sparsity)**

N의 크기가 커질수록 조합 가능한 단어의 경우의 수가 급격히 증가한다. 

예를 들어:

- Bigram: 두 단어 조합
- Trigram: 세 단어 조합
- 5-gram: 다섯 단어 조합

학습 데이터에 특정 조합이 등장하지 않으면 해당 조합의 확률을 계산하기 어렵다. 

이를 **데이터 희소성(Data Sparsity)** 문제라고 일컫는다. 

### **메모리와 계산량 증가**

N이 커질수록 저장하고 관리해야 할 단어 조합도 많아진다. 

결국 N-gram은 문맥을 길게 고려하려고 할수록 데이터와 자원 측면에서 부담이 커지는 구조이다. 


### 그밖의 문제 1 : **문맥의 한계**

Bigram은 바로 앞의 한 단어만 참고한다. 

예를 들어 다음 문장을 보자.

> 나는 어제 친구와 함께 도서관에 갔다. 오늘도 그곳에 갈 예정이다.

`그곳`이 무엇을 의미하는지 이해하려면 앞부분의 `도서관`이라는 정보를 참고해야 해.

하지만 바로 앞 단어만 참고하는 Bigram은 이러한 관계를 파악하기 어렵다. 


## 4. Attention은 무엇일까?

2017년에 Attention is All You Need라는 논문이 발표된다. 

유튜브에서 우연히 EBS영상을 하나 보았는데 해당 논문 저자들과 인터뷰한 내용이었다. 

그 탄생 비화와 연구 과정을 보면 주역들이 참 대단하고 멋있고 경외심까지 드는데, 보면서 인상깊었던 2가지 포인트는 다음과 같다.  

첫 번째는 개인의 특출난 재능, 능력이 아닌 **팀플 협업의 결과**라는 점
두 번째는 때로는 무언가를 계속 더하는것 보다 **과감히 빼는 것**이 더 성공적이라는 점이다. 
뒤에서 정리하겠지만 `Attention`은 보조 장치에 불과했으나 오로지 어탠션만으로 구현한 트랜스포머가 탄생하게 된다. 

백문여불여일견이라고 자세한 내용은 EBS 영상을 꼭 시청해보길 추천한다. 

### a. 논문 이전의 상황

논문 이전의 언어 처리 모델은 단어를 순서대로 읽는 `순환 신경망(RNN)`이 주류였다. 사람이 한 단어씩 읽어내려가는 것과 흡사하다. 

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 840 360" width="100%" style="max-width: 840px; font-family: -apple-system, BlinkMacSystemFont, 'Malgun Gothic', '맑은 고딕', sans-serif; display: block;">
  <defs>
    <!-- 다크 배경 그라데이션 -->
    <radialGradient id="bg-glow" cx="55%" cy="35%" r="65%">
      <stop offset="0%" stop-color="#172421"/>
      <stop offset="55%" stop-color="#111517"/>
      <stop offset="100%" stop-color="#0b0d0e"/>
    </radialGradient>

    <!-- 에메랄드 글로우 필터 -->
    <filter id="emerald-glow" x="-30%" y="-30%" width="160%" height="160%">
      <feGaussianBlur stdDeviation="5" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- 연결 호(Arc) 화살표 마커 -->
    <marker id="arc-arrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#6ee7b7"/>
    </marker>
  </defs>

  <!-- 전체 카드 배경 -->
  <rect x="1" y="1" width="838" height="358" rx="16" fill="url(#bg-glow)" stroke="#1e293b" stroke-width="1.5"/>

  <!-- 상단 타이틀 -->
  <text x="36" y="44" font-size="18" font-weight="700" fill="#f8fafc">순환 신경망(RNN)의 순차적 문맥 처리 원리</text>
  <text x="36" y="66" font-size="13" fill="#94a3b8">앞선 단어의 은닉 상태(기억)가 누적되어 다음 올 가장 자연스러운 단어를 예측</text>

  <!-- ================= 토큰 카드 영역 ================= -->
  <g transform="translate(36, 108)">
    <!-- 1. 가을이 (초기 문맥: 은은한 민트빛) -->
    <rect x="0" y="0" width="112" height="58" rx="14" fill="#182b27" stroke="#2c4c45" stroke-width="1.5"/>
    <text x="56" y="37" font-size="23" font-weight="700" fill="#99b8b0" text-anchor="middle">가을이</text>

    <!-- 2. 와서 (누적 문맥: 중간 밝기 민트빛) -->
    <rect x="128" y="0" width="104" height="58" rx="14" fill="#20423b" stroke="#3b7a6d" stroke-width="1.5"/>
    <text x="180" y="37" font-size="23" font-weight="700" fill="#cce7e0" text-anchor="middle">와서</text>

    <!-- 3. 단풍이 (강화된 문맥: 선명한 에메랄드) -->
    <rect x="248" y="0" width="112" height="58" rx="14" fill="#2b7a66" stroke="#4ade80" stroke-width="1.5"/>
    <text x="304" y="37" font-size="23" font-weight="700" fill="#ecfdf5" text-anchor="middle">단풍이</text>

    <!-- 4. 물들자 (현재 예측 완료 토큰: 네온 에메랄드 강조) -->
    <rect x="376" y="0" width="116" height="58" rx="14" fill="#34d399" stroke="#a7f3d0" stroke-width="2" filter="url(#emerald-glow)"/>
    <text x="434" y="37" font-size="24" font-weight="800" fill="#ffffff" text-anchor="middle">물들자</text>

    <!-- 5. 은행을 (문맥상 배제된 후보: 어두운 비활성) -->
    <rect x="514" y="6" width="104" height="46" rx="12" fill="#141719" stroke="#262b30" stroke-width="1.2" opacity="0.65"/>
    <text x="566" y="35" font-size="19" font-weight="600" fill="#52525b" text-anchor="middle">은행을</text>

    <!-- 6. 털었다 (문맥상 배제된 후보: 어두운 비활성) -->
    <rect x="632" y="6" width="104" height="46" rx="12" fill="#121416" stroke="#1f2328" stroke-width="1.2" opacity="0.45"/>
    <text x="684" y="35" font-size="19" font-weight="600" fill="#3f3f46" text-anchor="middle">털었다</text>

    <!-- ================= 하단 순환 연결 호 (점선 글로우 아크) ================= -->
    <!-- Arc 1: 가을이 -> 와서 -->
    <path d="M 56 64 Q 118 106 176 66" fill="none" stroke="#6ee7b7" stroke-width="2.5" stroke-dasharray="3 4" stroke-linecap="round" filter="url(#emerald-glow)" marker-end="url(#arc-arrow)"/>
    
    <!-- Arc 2: 와서 -> 단풍이 -->
    <path d="M 184 64 Q 242 106 300 66" fill="none" stroke="#6ee7b7" stroke-width="2.5" stroke-dasharray="3 4" stroke-linecap="round" filter="url(#emerald-glow)" marker-end="url(#arc-arrow)"/>
    
    <!-- Arc 3: 단풍이 -> 물들자 -->
    <path d="M 308 64 Q 371 106 430 66" fill="none" stroke="#a7f3d0" stroke-width="2.8" stroke-dasharray="3 4" stroke-linecap="round" filter="url(#emerald-glow)" marker-end="url(#arc-arrow)"/>
  </g>

  <!-- ================= 번역/생성 결과 출력 라인 ================= -->
  <text x="420" y="256" font-size="20" font-family="'D2Coding', 'Fira Code', Consolas, monospace" font-weight="600" fill="#4ade80" text-anchor="middle" letter-spacing="0.5" filter="url(#emerald-glow)">
    When autumn came and the leaves turned,
  </text>

  <!-- 하단 캡션 바 -->
  <line x1="36" y1="292" x2="804" y2="292" stroke="#1e293b" stroke-width="1"/>
  <g transform="translate(36, 312)">
    <circle cx="8" cy="6" r="5" fill="#34d399"/>
    <text x="22" y="10" font-size="13" fill="#cbd5e1">활성 경로: 앞선 토큰의 은닉 상태가 이어지며 높은 확률로 채택된 문맥</text>

    <circle cx="465" cy="6" r="5" fill="#3f3f46"/>
    <text x="479" y="10" font-size="13" fill="#64748b">비활성 후보: 문맥 확률이 낮아 탈락</text>
  </g>
</svg>

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 820 440" width="100%" style="max-width: 820px; font-family: -apple-system, BlinkMacSystemFont, 'Malgun Gothic', '맑은 고딕', sans-serif; display: block;">
  <defs>
    <!-- 화살표 마커 정의 -->
    <marker id="arrow-gray" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="#64748b"/>
    </marker>
    <marker id="arrow-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="#7c3aed"/>
    </marker>
  </defs>

  <!-- 전체 배경 카드 -->
  <rect x="1" y="1" width="818" height="438" rx="16" fill="#ffffff" stroke="#e2e8f0" stroke-width="1.5"/>

  <!-- 상단 타이틀 -->
  <text x="32" y="46" font-size="20" font-weight="700" fill="#0f172a">순환 신경망 (RNN: Recurrent Neural Network) 구조</text>
  <text x="32" y="70" font-size="14" fill="#64748b">이전 시점의 은닉 상태(h)를 다음 시점으로 전달하여 시퀀스(순서) 데이터를 처리</text>
  <line x1="32" y1="88" x2="788" y2="88" stroke="#e2e8f0" stroke-width="1"/>

  <!-- ================= 좌측: 순환 구조 (Folded) ================= -->
  <text x="145" y="122" font-size="15" font-weight="700" fill="#334155" text-anchor="middle">1. 순환 구조 (Folded)</text>

  <!-- 출력 y_t -->
  <rect x="115" y="148" width="60" height="34" rx="17" fill="#dcfce7"/>
  <text x="145" y="170" font-size="15" font-weight="700" fill="#15803d" text-anchor="middle">y<tspan dy="3" font-size="11">t</tspan></text>
  <line x1="145" y1="224" x2="145" y2="188" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>

  <!-- 은닉층 셀 (RNN Cell) -->
  <rect x="95" y="224" width="100" height="64" rx="12" fill="#f3e8ff" stroke="#a855f7" stroke-width="2"/>
  <text x="145" y="253" font-size="15" font-weight="700" fill="#6b21a8" text-anchor="middle">RNN Cell</text>
  <text x="145" y="273" font-size="13" font-weight="600" fill="#7e22ce" text-anchor="middle">(h<tspan dy="3" font-size="10">t</tspan><tspan dy="-3">)</tspan></text>

  <!-- 자기 순환 루프 화살표 -->
  <path d="M 195 244 C 245 215, 245 297, 199 268" fill="none" stroke="#7c3aed" stroke-width="2.2" marker-end="url(#arrow-purple)"/>
  <text x="242" y="260" font-size="12" font-weight="600" fill="#7c3aed">h<tspan dy="3" font-size="10">t-1</tspan></text>

  <!-- 입력 x_t -->
  <rect x="115" y="330" width="60" height="34" rx="17" fill="#e0f2fe"/>
  <text x="145" y="352" font-size="15" font-weight="700" fill="#0369a1" text-anchor="middle">x<tspan dy="3" font-size="11">t</tspan></text>
  <line x1="145" y1="330" x2="145" y2="294" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>

  <!-- 중앙 세로 구분선 -->
  <line x1="290" y1="112" x2="290" y2="380" stroke="#e2e8f0" stroke-width="1.5" stroke-dasharray="4 4"/>
  <text x="315" y="250" font-size="13" font-weight="600" fill="#94a3b8" text-anchor="middle">펼침</text>
  <line x1="302" y1="260" x2="328" y2="260" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrow-gray)"/>

  <!-- ================= 우측: 펼쳐진 구조 (Unfolded) ================= -->
  <text x="560" y="122" font-size="15" font-weight="700" fill="#334155" text-anchor="middle">2. 시간 흐름에 따라 펼쳐진 구조 (Unfolded)</text>

  <!-- 초기 은닉 상태 h_0 -->
  <text x="362" y="260" font-size="13" font-weight="600" fill="#7c3aed" text-anchor="middle">h<tspan dy="3" font-size="10">0</tspan></text>
  <line x1="376" y1="256" x2="404" y2="256" stroke="#7c3aed" stroke-width="2" marker-end="url(#arrow-purple)"/>

  <!-- [Time t-1] -->
  <g transform="translate(410, 0)">
    <rect x="15" y="148" width="60" height="34" rx="17" fill="#dcfce7"/>
    <text x="45" y="170" font-size="15" font-weight="700" fill="#15803d" text-anchor="middle">y<tspan dy="3" font-size="11">t-1</tspan></text>
    <line x1="45" y1="224" x2="45" y2="188" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>

    <rect x="0" y="224" width="90" height="64" rx="12" fill="#f3e8ff" stroke="#a855f7" stroke-width="2"/>
    <text x="45" y="253" font-size="14" font-weight="700" fill="#6b21a8" text-anchor="middle">RNN</text>
    <text x="45" y="273" font-size="13" font-weight="600" fill="#7e22ce" text-anchor="middle">h<tspan dy="3" font-size="10">t-1</tspan></text>

    <rect x="15" y="330" width="60" height="34" rx="17" fill="#e0f2fe"/>
    <text x="45" y="352" font-size="15" font-weight="700" fill="#0369a1" text-anchor="middle">x<tspan dy="3" font-size="11">t-1</tspan></text>
    <line x1="45" y1="330" x2="45" y2="294" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>
  </g>

  <!-- 연결 화살표 (t-1 -> t) -->
  <line x1="500" y1="256" x2="544" y2="256" stroke="#7c3aed" stroke-width="2.2" marker-end="url(#arrow-purple)"/>
  <text x="522" y="246" font-size="12" font-weight="600" fill="#7c3aed" text-anchor="middle">h<tspan dy="3" font-size="10">t-1</tspan></text>

  <!-- [Time t] -->
  <g transform="translate(550, 0)">
    <rect x="15" y="148" width="60" height="34" rx="17" fill="#dcfce7"/>
    <text x="45" y="170" font-size="15" font-weight="700" fill="#15803d" text-anchor="middle">y<tspan dy="3" font-size="11">t</tspan></text>
    <line x1="45" y1="224" x2="45" y2="188" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>

    <rect x="0" y="224" width="90" height="64" rx="12" fill="#f3e8ff" stroke="#a855f7" stroke-width="2"/>
    <text x="45" y="253" font-size="14" font-weight="700" fill="#6b21a8" text-anchor="middle">RNN</text>
    <text x="45" y="273" font-size="13" font-weight="600" fill="#7e22ce" text-anchor="middle">h<tspan dy="3" font-size="10">t</tspan></text>

    <rect x="15" y="330" width="60" height="34" rx="17" fill="#e0f2fe"/>
    <text x="45" y="352" font-size="15" font-weight="700" fill="#0369a1" text-anchor="middle">x<tspan dy="3" font-size="11">t</tspan></text>
    <line x1="45" y1="330" x2="45" y2="294" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>
  </g>

  <!-- 연결 화살표 (t -> t+1) -->
  <line x1="640" y1="256" x2="684" y2="256" stroke="#7c3aed" stroke-width="2.2" marker-end="url(#arrow-purple)"/>
  <text x="662" y="246" font-size="12" font-weight="600" fill="#7c3aed" text-anchor="middle">h<tspan dy="3" font-size="10">t</tspan></text>

  <!-- [Time t+1] -->
  <g transform="translate(690, 0)">
    <rect x="15" y="148" width="60" height="34" rx="17" fill="#dcfce7"/>
    <text x="45" y="170" font-size="15" font-weight="700" fill="#15803d" text-anchor="middle">y<tspan dy="3" font-size="11">t+1</tspan></text>
    <line x1="45" y1="224" x2="45" y2="188" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>

    <rect x="0" y="224" width="90" height="64" rx="12" fill="#f3e8ff" stroke="#a855f7" stroke-width="2"/>
    <text x="45" y="253" font-size="14" font-weight="700" fill="#6b21a8" text-anchor="middle">RNN</text>
    <text x="45" y="273" font-size="13" font-weight="600" fill="#7e22ce" text-anchor="middle">h<tspan dy="3" font-size="10">t+1</tspan></text>

    <rect x="15" y="330" width="60" height="34" rx="17" fill="#e0f2fe"/>
    <text x="45" y="352" font-size="15" font-weight="700" fill="#0369a1" text-anchor="middle">x<tspan dy="3" font-size="11">t+1</tspan></text>
    <line x1="45" y1="330" x2="45" y2="294" stroke="#64748b" stroke-width="2" marker-end="url(#arrow-gray)"/>
  </g>

  <!-- 하단 범례 (Legend) -->
  <line x1="32" y1="392" x2="788" y2="392" stroke="#e2e8f0" stroke-width="1"/>
  <g transform="translate(32, 408)">
    <rect x="0" y="0" width="14" height="14" rx="7" fill="#e0f2fe" stroke="#0369a1" stroke-width="1"/>
    <text x="22" y="12" font-size="13" fill="#475569">x<tspan dy="2" font-size="10">t</tspan><tspan dy="-2">: 현재 시점 입력값</tspan></text>

    <rect x="165" y="0" width="14" height="14" rx="4" fill="#f3e8ff" stroke="#a855f7" stroke-width="1"/>
    <text x="187" y="12" font-size="13" fill="#475569">h<tspan dy="2" font-size="10">t</tspan><tspan dy="-2">: 은닉 상태 (이전 기억 + 현재 입력)</tspan></text>

    <rect x="430" y="0" width="14" height="14" rx="7" fill="#dcfce7" stroke="#15803d" stroke-width="1"/>
    <text x="452" y="12" font-size="13" fill="#475569">y<tspan dy="2" font-size="10">t</tspan><tspan dy="-2">: 현재 시점 출력값</tspan></text>
  </g>
</svg>

하나씩 하나씩 인덱스를 매겨가면서 리스트안에 나눠진 문자열을 읽어내려가는데 문제는 글이 너무 길어지게 되면 이전에 읽었는 정보를 잊어버린다는 거다. 

### b. 순환 신경망(RNN)의 한계

사실 영상을 보면서 좀 의아했던 건 컴퓨터같은 기계는 메모리만 충분하면 모두 기억하는 줄 알았는데 왜 이런 문제가 발생하는지 궁금했다. 

핵심은 바로 `은닉 상태(Hidden State)`였는데, RNN은 이전 단어를 모두 저장한 후 다음 단계로 넘어가는 구조가 아니라 **이전까지 읽은 정보를 압축해서 다음 단계로 전달**하는 것이다. 

\[
h_t = \tanh(W_hh_{t-1}+W_xx_t+b)
\]
이런 괴랄한 수식도 있는데 그냥 직관적인 감각만 깨우치면 된다. 

① **이전까지 읽은 모든 정보를 제한된 크기의 은닉 상태에 담아야 하는 문제**

예를 들어 1,000개의 단어를 머신러닝이 읽었다고 해서 그 1,000개 단어가 그대로 저장되고 끝이 아니다. 우리의 뇌야 단어를 조합해서 알아서 분석하고 문맥을 추론하겠지만 
컴퓨터에게 그런 기능은 당연히 없다. 

따라서 그동안의 읽어내려간 정보를 하나의 벡터로 요약해서 전달하고 전달하는 방식을 통해 비슷하게 구현했던거다. 

그러다 보니 상대적으로 중요하지 않다고 학습된 정보는 희미해지거나 사라질 수 있다. 
YOLO로 객체 탐지를 실습해보거나 배운 사람이라면 더 쉽게 이해할 수 있는데, 만약에 YOLO로 강아지 사람 공 이렇게 학습을 시켰다고 치면, 나중에 고양이만 추가하고 싶다고 
고양이만 학습시키면 이전 학습정보는 점차 잊혀진다. 사람처럼 한번 자전거타는 법을 배웠다고 평생 탈 수 있는게 아니다. 

② **정보가 전달되는 과정에서 영향력이 약해지는 문제**

RNN은 이전 은닉 상태를 다음 단계로 계속 전달하는데, 학습 과정에서 발생하는 대표적인 문제가 `**기울기 소실**(Vanishing Gradient)`이다. 

신경망은 학습할 때 `역전파`(Backpropagation)를 사용한다. 

1. 예측 결과와 정답을 비교한다.
2. 오차(Loss)를 계산한다.
3. 오차가 발생한 원인을 역방향으로 추적한다.
4. 가중치를 조정해서 다음 예측을 개선한다.
   
그런데 RNN은 시간 순서대로 연결되어 있기 때문에 역전파도 여러 단계를 거슬러 올라가야 하는 문제가 발생한다. 

이때 각 단계의 미분값이 계속 곱해지면서 값이 작아진다. 

예를 들어 각 단계에서 곱해지는 값이 0.5라고 가정해 보자.

| 단계 | 계산 | 결과 |
| :--- | :--- | :--- |
| **1단계** | $0.5$ | 0.5 |
| **2단계** | $0.5^2$ | 0.25 |
| **5단계** | $0.5^5$ | 0.03125 |
| **10단계** | $0.5^{10}$ | 0.000977 |
| **20단계** | $0.5^{20}$ | 0.00000095 |

쉽게 정리해보면, 다음 나올 단어가 문맥상 뭐가 나오면 좋을지 판단을 해야하는데 그 근거로 이전 과거 정보를 계속 거슬러 올라가다보면 저런식으로 기하급수적인 소실이 된다는거다. 

이해를 위한 단순화된 예시이다. 경제학도 언제나 수요 공급의 논리가 일반적으로 적용되지 않는다. 전제조건 변수 상황에 따라 다르다. 

결국 정리하면 **RNN 모델은 오래전에 등장한 단어가 현재 예측에 어떤 문맥적 영향을 주는지 제대로 학습하기 어렵다**는거다. 

**은닉 상태의 정보 손실**: 순차적으로 정보를 압축하면서 발생하는 문제
**기울기 소실**: 역전파 과정에서 과거 가중치를 제대로 학습하지 못하는 문제

이 두 가지가 서로 연관되어 **장기 의존성(Long-term Dependency) 문제**를 일으키는 것이다. 

이러한 RNN의 문제를 개선하기 위해 `LSTM`과 `GRU` 등장하긴 했으니 획기적으로 문제를 해결하지는 못했다. 


### c. 구세주 Transformer의 등장 

`Attention Is All You Need` 논문은 현재 ChatGPT와 같은 LLM의 기반이 되는 Transformer 구조를 제안한 대표적인 연구이다. 

논문의 핵심은 다음과 같다. 

기존 자연어 처리 모델들은 문장을 순차적으로 처리하거나 합성곱 연산을 활용하는 구조였다. 

- RNN: 순환 신경망
- LSTM: 장기 의존성 문제를 개선한 순환 신경망
- CNN: 합성곱 신경망

논문에서는 이러한 순환 구조와 합성곱 구조를 사용하지 않고 Attention 메커니즘만으로 구성된 `Transformer`를 제안했다.  


Transformer의 핵심 구조

<img width="2461" height="1310" alt="2" src="https://github.com/user-attachments/assets/cf6c76fc-7232-4420-8286-5929fe8a818e" />


Transformer는 크게 두 부분 나눌 수 있다. 

| 구성 | 역할 |
| :--- | :--- |
| **Encoder** | 입력 문맥을 이해하고 표현 |
| **Decoder** | 문맥을 바탕으로 출력 생성 |

그리고 핵심 구성 요소 중 하나가 바로 `Self-Attention`이다.

**Self-Attention**이란 **하나의 문장 안에서 각 토큰이 다른 토큰들과 어떤 관계를 맺는지 계산하는 방식**을 말한다. 

여기서 중요한 개념이 세 가지를 알아야 한다. 

- **Query(Q)**: 내가 어떤 정보를 찾고 있는가?
- **Key(K)**: 각 토큰이 어떤 정보를 가지고 있는가?
-** Value(V)**: 실제로 전달할 정보는 무엇인가?
  
이를 통해 Query와 Key의 유사도를 계산하고, 그 결과를 바탕으로 Value에 가중치를 부여해 새로운 표현을 만들어내는 것이다. 

대표적인 수식은 다음과 같아.
\[
Attention(Q,K,V)=
Softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
\]

이런건 우리같은 범인들은 이해하기 어렵다. 직관적인 감각만 얻고 지나가자. 

1. Query와 Key를 비교한다.
2. 비교 결과를 확률 형태의 가중치로 변환한다.
3. 가중치를 Value에 적용한다.
4. 다른 토큰의 정보를 반영한 새로운 표현을 만든다.
   
이것이 Self-Attention의 기본 원리다.


여기서 Attention을 이해하기 위한 핵심 질문은 다음과 같다. 

"문장을 이해할 때 모든 단어를 동일하게 취급해야 할까?"

예를 들어 다음 문장을 살펴보자.

철수는 사과를 먹었다. 그는 맛있었다고 말했다.

두 번째 문장의 그는이 누구를 가리키는지, 맛있었다가 무엇을 의미하는지 파악하려면 앞 문장의 정보를 참고해야 한다. 

사람은 자연스럽게 문장 내 단어들의 관계를 연결해서 이해하지만 컴퓨터는 하지 못한다. 

예를 들어 다음 문장이 있다고 해보자.

철수는 영희에게 책을 빌려주었다. 그녀는 그 책을 매우 재미있게 읽었다.

'그녀'라는 단어를 처리할 때 Attention은 앞에 있는 '영희'라는 단어와의 연관성을 직접 계산할 수 있다.

즉, RNN처럼 모든 과거 정보를 하나의 은닉 상태에 계속 압축해서 전달할 필요가 없다.


<img width="1290" height="860" alt="1" src="https://github.com/user-attachments/assets/2cd897d1-801b-491b-9fc0-1e13af9580f5" />


| 구분 | N-gram / Bigram | Attention |
| :--- | :--- | :--- |
| **접근 방식** | 연속된 단어 조합 | 단어 간 관련도 계산 |
| **문맥 범위** | 고정된 N-1개 이전 단어 | 입력 범위 내 여러 토큰 |
| **핵심 원리** | 출현 빈도와 확률 | 가중치와 벡터 연산 |
| **학습 방식** | 통계적 확률 추정 | 신경망 학습 |
| **특징** | 구조가 단순함 | 문맥에 따라 관계가 달라짐 |



<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 620" width="100%" style="max-width: 720px; font-family: -apple-system, BlinkMacSystemFont, 'Malgun Gothic', '맑은 고딕', sans-serif; display: block;">
  <!-- 전체 배경 카드 -->
  <rect x="1" y="1" width="718" height="618" rx="16" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.5"/>

  <!-- 상단 타이틀 -->
  <text x="32" y="52" font-size="22" font-weight="700" fill="#111827">NLP 기술 발전 흐름</text>

  <!-- ================= 1. N-gram ================= -->
  <text x="48" y="106" font-size="16" font-weight="500" fill="#4b5563" text-anchor="middle">1</text>
  <line x1="48" y1="118" x2="48" y2="156" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="76" y="106" font-size="18" font-weight="700" fill="#111827">N-gram</text>
  <text x="76" y="138" font-size="16" fill="#374151">주변 단어의 통계적 출현 패턴을 이용한 언어 모델</text>

  <!-- ================= 2. RNN ================= -->
  <text x="48" y="192" font-size="16" font-weight="500" fill="#4b5563" text-anchor="middle">2</text>
  <line x1="48" y1="204" x2="48" y2="242" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="76" y="192" font-size="18" font-weight="700" fill="#111827">RNN</text>
  <text x="76" y="224" font-size="16" fill="#374151">단어를 순차적으로 처리하고 은닉 상태로 과거 정보를 전달</text>

  <!-- ================= 3. LSTM / GRU ================= -->
  <text x="48" y="278" font-size="16" font-weight="500" fill="#4b5563" text-anchor="middle">3</text>
  <line x1="48" y1="290" x2="48" y2="328" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="76" y="278" font-size="18" font-weight="700" fill="#111827">LSTM / GRU</text>
  <text x="76" y="310" font-size="16" fill="#374151">게이트를 통해 장기적인 정보 유지 능력 개선</text>

  <!-- ================= 4. Attention ================= -->
  <text x="48" y="364" font-size="16" font-weight="500" fill="#4b5563" text-anchor="middle">4</text>
  <line x1="48" y1="376" x2="48" y2="414" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="76" y="364" font-size="18" font-weight="700" fill="#111827">Attention</text>
  <text x="76" y="396" font-size="16" fill="#374151">중요한 정보에 선택적으로 집중하는 메커니즘</text>

  <!-- ================= 5. Transformer ================= -->
  <text x="48" y="450" font-size="16" font-weight="500" fill="#4b5563" text-anchor="middle">5</text>
  <line x1="48" y1="462" x2="48" y2="500" stroke="#d1d5db" stroke-width="1.5"/>
  <text x="76" y="450" font-size="18" font-weight="700" fill="#111827">Transformer</text>
  <text x="76" y="482" font-size="16" fill="#374151">Self-Attention을 중심으로 문맥을 처리하는 구조</text>

  <!-- ================= 6. LLM ================= -->
  <text x="48" y="536" font-size="16" font-weight="500" fill="#4b5563" text-anchor="middle">6</text>
  <text x="76" y="536" font-size="18" font-weight="700" fill="#111827">LLM</text>
  <text x="76" y="568" font-size="16" fill="#374151">Transformer 기반으로 대규모 텍스트를 학습한 언어 모델</text>
</svg>


