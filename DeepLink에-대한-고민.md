# 딥링크에 대한 고민(딩링크가 필요할지도 생각해보기 - 광고 캠페인?)
0. 앱 설치 여부 판별(벡엔드에서) 스토어로 연결 혹은 앱 시작
1. SceneDelegate의 URL delegate 메소드에서 URL 파싱
2. 로그인 여부 판별
2-1. 로그인 안되어 있으면 로그인 화면(링크를 저장해서 로그인 후, 띄울껀지 링크 날려버릴건지 결정)
2-2. 로그인 되어 있으면, 해당 피처화면 Coordinator에서 열기 Main -> Feature
3. 이전 flow가 필요하면 Navigation Stack에 넣어줄건지 말지 결정.
3-1. Navigation Stack에 넣어줄거면 이전화면 거쳐서 animation으로 보여줄건지, animation 없이 바로 이동할 건지 결정.