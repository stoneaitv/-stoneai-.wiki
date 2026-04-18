# LangChain이란?
AI 앱을 쉽게 만들 수 있게 도와주는 Python/JavaScript 프레임워크입니다.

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

<img width="1575" height="1045" alt="image" src="https://github.com/user-attachments/assets/fc51622a-cdbe-46e4-9f12-c9b088189467" />


***

<img width="1789" height="954" alt="image" src="https://github.com/user-attachments/assets/e32547ef-7b35-4da2-bf2a-ed9b270683ad" />

***


<img width="1876" height="932" alt="image" src="https://github.com/user-attachments/assets/1e6188ab-d699-4229-a2f4-32e9a4761e02" />


***

<img width="1884" height="977" alt="image" src="https://github.com/user-attachments/assets/a2b1f99c-53af-447e-a0e6-0229ae12e4ca" />


