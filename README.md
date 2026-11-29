# 싱잉볼 동자 키우기 (PWA)

## 폴더 구성
- index.html : 게임 본체
- manifest.webmanifest : 앱 이름, 아이콘, 색상 정보
- sw.js : 오프라인 실행용 서비스 워커
- png 파일들 : 앱 아이콘

## 깃허브 페이지로 올리기
1. github.com 에서 새 저장소(Public)를 만든다. 예: dongja
2. Add file → Upload files 로 이 폴더 안의 모든 파일(8개)을 올리고 Commit.
3. Settings → Pages → Branch 를 main / (root) 로 저장.
4. 1~2분 뒤 https://내아이디.github.io/dongja/ 에서 열린다.

## 게임을 수정했을 때
1. 새 index.html 로 교체한다.
2. sw.js 맨 위 CACHE 버전을 하나 올린다. (dongja-v1 → dongja-v2)
3. 앱을 한두 번 껐다 켜면 새 버전이 적용된다.
