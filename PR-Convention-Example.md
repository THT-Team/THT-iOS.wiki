## Motivation ⍰

- 로딩뷰 커스텀
- viewModel에 isLoading라는 PassthroughSubject변수 생성
- 네트워크 함수가 호출됐을 때, isLoading ture, 끝나면 false를 던져줌

<br>

## Key Changes 🔑

- QuestionDataViewModel에 isLoading이라는 PassthroughSubject를 생성해서 네트워크 함수 호출 시 true, 끝나면 false를 send함
- 그리고 사용하는 view에서는 isLoading라는 state변수를 만들고 QuestionDataViewModel의 isLoading의 값에 일치시켜서 로딩 뷰를 띄울 지 말지 구분

<img src="https://github.com/Dream-Catch/Balance-Catch-iOS/assets/68800789/58dde853-4c67-4968-93c7-49d28d9d7b8e" width=25%> <img src="https://github.com/Dream-Catch/Balance-Catch-iOS/assets/68800789/49ca71f5-ffda-4537-879a-53732909a7d6" width=25%>



<br>

## To Reviewers 🙏🏻

- [ ] 질문 타입 정하는 화면에서 로딩뷰가 잘 돌아가는지 확인해주세요
- [ ] 질문 좋아요 또는 싫어요 버튼 클릭 시, 로딩뷰가 잘 돌아가는지 확인해주세요(이거는 안 될 겁니다..)

<br>

## Linked Issue 🔗

- [x] #42 
