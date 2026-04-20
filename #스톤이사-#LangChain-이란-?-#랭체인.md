# LangChain이란?
AI 앱을 쉽게 만들 수 있게 도와주는 Python/JavaScript 프레임워크입니다.

<img width="796" height="631" alt="image" src="https://github.com/user-attachments/assets/06d09233-8320-4db0-9c9f-c6f48dff2754" />


## ChatGPT 같은 LLM(대형 언어 모델)은 강력하지만, 실제 서비스를 만들려면 이런 것들이 필요합니다:

### 긴 대화 기억하기
<ul>
  <li>외부 데이터(PDF, DB 등) 검색하기</li>
  <li>여러 AI 기능을 순서대로 실행하기</li>
  <li>검색, 계산 같은 도구 사용하기</li>
</ul>


<h3>실제 활용 예시</h3>

<p><strong>사용자:</strong> "삼성전자 최근 뉴스 요약해줘"</p>

<p><strong>LangChain 흐름:</strong></p>

<ol>
  <li><strong>[Agent]</strong> 웹 검색 도구 선택</li>
  <li><strong>[Tool]</strong> 구글에서 뉴스 검색</li>
  <li><strong>[Chain]</strong> 검색 결과 → LLM에 전달</li>
  <li><strong>[LLM]</strong> 내용 요약</li>
  <li><strong>[Memory]</strong> 대화 기록 저장</li>
</ol>

<p>→ 사용자에게 요약 반환</p>

<h3>핵심 개념 5가지</h3>

<table border="1" cellspacing="0" cellpadding="10" style="border-collapse: collapse; width:100%;">
  <thead>
    <tr>
      <th>개념</th>
      <th>비유</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Model</strong></td>
      <td>엔진</td>
      <td>GPT-4, Claude 등 LLM 연결</td>
    </tr>
    <tr>
      <td><strong>Prompt Template</strong></td>
      <td>양식지</td>
      <td>AI에게 보낼 질문 틀</td>
    </tr>
    <tr>
      <td><strong>Chain</strong></td>
      <td>조립라인</td>
      <td>여러 단계를 순서대로 연결</td>
    </tr>
    <tr>
      <td><strong>Memory</strong></td>
      <td>메모장</td>
      <td>대화 내용을 기억</td>
    </tr>
    <tr>
      <td><strong>Agent</strong></td>
      <td>판단하는 AI</td>
      <td>상황에 따라 스스로 도구를 선택해 실행</td>
    </tr>
  </tbody>
</table>


<div style="font-family: Arial; line-height:1.6;">

  <h3>RAG와의 관계</h3>

  <p>
    RAG(검색 증강 생성) 챗봇을 만들 때 <strong>LangChain</strong>이 특히 많이 쓰입니다:
  </p>

  <div style="border:1px solid #ddd; padding:12px; border-radius:8px; background-color:#f9f9f9;">
    PDF 업로드 → 벡터 DB 저장 → 질문이 오면 관련 내용 검색 → LLM이 답변
  </div>

  <p style="margin-top:10px;">
    이 파이프라인 전체를 <strong>LangChain</strong>으로 몇 줄 만에 구성할 수 있습니다.
  </p>

  <hr style="margin:20px 0;">

  <h4>한계도 있어요</h4>
  <ul>
    <li>추상화가 많아서 디버깅이 어려움</li>
    <li>버전 업데이트가 잦아 코드 깨짐 현상 발생</li>
    <li>간단한 앱은 오히려 과한 선택일 수 있음</li>
  </ul>

  <div style="border-left:4px solid #ccc; padding-left:10px; margin:15px 0; color:#555;">
    최근에는 LangChain보다 더 가벼운 <strong>LangGraph, LlamaIndex</strong> 등도 많이 사용됩니다.
  </div>

  <p>
    더 자세히 알고 싶은 부분(RAG 구현, Agent 동작 방식 등)이 있으면 말씀해 주세요!
  </p>

</div>


<img width="1575" height="1045" alt="image" src="https://github.com/user-attachments/assets/fc51622a-cdbe-46e4-9f12-c9b088189467" />


***

<img width="1789" height="954" alt="image" src="https://github.com/user-attachments/assets/e32547ef-7b35-4da2-bf2a-ed9b270683ad" />

***


<img width="1876" height="932" alt="image" src="https://github.com/user-attachments/assets/1e6188ab-d699-4229-a2f4-32e9a4761e02" />


***

<img width="1884" height="977" alt="image" src="https://github.com/user-attachments/assets/a2b1f99c-53af-447e-a0e6-0229ae12e4ca" />


***


<img width="1291" height="1024" alt="image" src="https://github.com/user-attachments/assets/38e6fb7a-3129-409d-b589-def7d964088b" />

<img width="1334" height="264" alt="image" src="https://github.com/user-attachments/assets/c6eaee25-764f-4762-aeb0-851d48432d82" />

<img width="1326" height="278" alt="image" src="https://github.com/user-attachments/assets/d34ed48e-b185-4b93-ae97-7dac0670cdc1" />

<img width="1361" height="292" alt="image" src="https://github.com/user-attachments/assets/3bac740e-87a4-45e1-9003-46d3cc5eecc4" />

<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
</head>

<body>

<h2>LangGraph란?</h2>

<p class="section-title">한 줄 요약</p>
<div class="highlight">
  LangChain의 Agent를 <strong>"흐름도(그래프)"</strong>로 정밀하게 제어할 수 있는 프레임워크
</div>

<hr>

<p class="section-title">왜 LangGraph가 필요한가?</p>
<p>기존 LangChain Agent의 문제점:</p>

<table>
  <thead>
    <tr>
      <th>문제</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>블랙박스</td>
      <td>Agent가 어떤 판단을 할지 예측하기 어려움</td>
    </tr>
    <tr>
      <td>루프 제어 불가</td>
      <td>반복 횟수, 조건 분기를 세밀하게 못 함</td>
    </tr>
    <tr>
      <td>상태 관리 어려움</td>
      <td>복잡한 대화 흐름에서 상태 추적이 힘듦</td>
    </tr>
    <tr>
      <td>병렬 실행 불가</td>
      <td>여러 작업을 동시에 실행하기 어려움</td>
    </tr>
  </tbody>
</table>

<p style="margin-top:15px;">
  LangGraph는 이 모든 문제를 <strong>그래프 구조</strong>로 해결합니다.
</p>

<hr>

<p class="section-title">핵심 개념: 그래프로 AI 흐름 설계</p>

<p>
  LangGraph는 AI 앱을 <strong>노드(Node)</strong>와 <strong>엣지(Edge)</strong>로 표현합니다.
</p>

<p>
  아래 시각화로 전체 구조를 확인해 보세요:
</p>

</body>
</html>

***

<img width="1021" height="802" alt="image" src="https://github.com/user-attachments/assets/2ae16582-10d3-49dd-8cbe-9a9f3480d292" />







