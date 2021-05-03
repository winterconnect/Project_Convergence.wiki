
### 참고사이트

KoChat: https://github.com/hyunwoongko/kochat
chatbot 구현(공주대): http://cedartrees.co.kr/index.php/author/dlgndud/
보이스봇 설명: https://blog.lgcns.com/1863


### Chatbot Inteface Flow



음성인식 영역 

------

1. Messaging Platform : "햄버거 주문해줘" (안드로이드 토크백으로 음성인식, STT)
2. Chatbot Server : 서버로 내용이 들어옴 (안드로이드-AWS)

----------



자연어처리 영역(챗봇)

------

1. NLU Server(Understand) : 

   - intent, entity 파악 (intent: 주문)

2. Context Analyzer: 주문 관련 Slot 분석

   ex) Entity: 메뉴 Null, 세트 Null, 음료 Null

--------



음성인식 영역

--------

1. Null? Response Generator: 어떤 메뉴를 원하시나요? (안드로이드-AWS, TTS)
2. Slot ok? Service Manager: 주문 처리가 완료되었습니다. (안드로이드-AWS, TTS)

----




### 1단계: Intent(의도) 파악

Intent 분류: 사용자에게 문장을 입력받았을 때, 어떤 기능을 실행해야 하는지 알아채야 함

(Text Classification)



- 분류되지 않은 의도의 문장을 말할 것을 대비해 폴백(Fallback) 검출전략 필요

챗봇빌더들은 보통, 문장 벡터와 기존 데이터셋의 문장벡터 간 코사인 유사도를 비교

각도가 임계치 이상이면 Fallback

아니면 가장 가까운 클래스로 데이터 샘플 분류





### 2단계: Entity(개체) 인식

개체명인식(NER, Named Entity Recognition) = Entity Tagging

의도를 파악해서 어떤 API를 호출할지 알아냈다면, 파라미터를 찾아내야 함

사용자의 말에서 모든 파라미터를 찾아내지 못했다면 다시 되물어서 찾아내야 함



- 필수 Entity: 스토리를 이어나가기 위해 필수

- 엑스트라 Entity





슬롯이 모두 채워진 후,

미리 만들어둔 템플릿 문장에 해당 실행결과를 삽입하여 사용자에게 response



(모두 파악되면)



### 3단계: 서비스 연결



