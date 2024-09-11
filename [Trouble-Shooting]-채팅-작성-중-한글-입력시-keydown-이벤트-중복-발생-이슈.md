## 🚨 Trouble
한글로 채팅글 작성 시 가장 끝 글자가 중복되어 제출되는 문제 발생

## 🛠 Attempt

**문제 원인 : IME composition**

IME는 영어가 아닌 한글, 일본어, 중국어와 같은 언어를 다양한 브라우저에서 지원하도록 변환시켜주기 위한 OS단계의 어플리케이션. 

그러나 IME과정에서 keydown 이벤트가 발생하면, OS와 브라우저에서 해당 이벤트를 모두 처리하므로 keydown이벤트가 중복으로 발생하게 됨. 즉, IME를 통해 언어를 변환하는 과정(composition)에서 keydown 이벤트는 OS뿐만 아니라 브라우저에서도 처리되기 때문에 중복으로 발생됨.


## 🔓 Solution

**nativeEvent 어트리뷰트 사용하기**

리액트에서는 event target에 KeyboardEvent.isComposing이라는 프로퍼티를 제공함. composition Session 중에 event가 발생하는지 여부를 불리언 값으로 반환함. 

즉, 한글 등 비영어권 언어를 표현하는 과정에서 이 값을 참조하면 true 값을 반환하기 때문에 true일 때 return; 시켜 event를 종료 시켜줌.