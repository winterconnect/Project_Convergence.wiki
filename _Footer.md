
참고사이트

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
