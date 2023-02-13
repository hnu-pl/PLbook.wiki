Welcome to the PLbook wiki!

# 오탈자 정리
[프로그래밍언어론 Programming Language Theory (with exercises in Haskell)](https://search.shopping.naver.com/book/catalog/37829505620), 도서출판 홍릉, 2013-01-31 초판1쇄 발행, ISBN13 9791156000884

## 초판1쇄 
- p.23: <그림3.1>-(b) 토큰열에서 오탈자까진 아니지만, 의도치 않게 사각형 박스 안의 `3`이 줄바꿈되어 있다. `3`이 가장 오른쪽 끝에 `^`다음에 나타내려는 의도였음 
- pp.25-26: "실용적 편의성을 고려된 ..." ==> "실용적 편의성이 고려된 ..." 원래 p.25에서 문장이 끝나고 p.26에는 그림들만 나오도록 배치하려는 의도였는데, 앞서 p.23에서 의도치 않게 그림 안에 사각형이 줄바꿈되는 바람에 p.26으로 p.25에 끝내려던 본문 문장 끝부분이 침범한 상황
- p.101: **리스트 조건제시법** 바로 밑에 ~~set comprehension~~ 이 부분은 색인 명령어를 실수해 본문으로 잘못 출력되어비린 상황. 그냥 "수학에서 집합 ..." 부터 문장이 시작한다고 보면 됨 
- p.126: `[12]`번 셀 마지막 줄 `step it` 다음에 오는 주석 중에서 `(\w.\v x)` 부분을 `(\w.\v.v x)`로 수정해야
- p.133: ~~Church encoding|see처치 인코딩,~~ 이 부분도 색인 명령어를 실수해 본문으로 잘못 출력되어비린 상황.
- p.205: 아래 그림처럼 자기 자신을 참조하는 화살표가 출력되어야 하는데 제대로 렌더링되지 않았음
  ![p.205 missing self arrow](https://raw.githubusercontent.com/hnu-pl/PLbook/main/imgs/p205arrow.png)