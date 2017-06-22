
***
1. 로드 맵<BR>
 -개발계획<BR>
   1. 리눅스 버젼의 오목게임만들기<BR>
   2. 게임을 위한 기능들 추가(EX) 타이머, 렌주룰, GUI<BR>
   3. AI 추가<BR><BR><BR>
 -버전 별 진행 상황<BR>
   Version 1 윈도우로 돌아가는 오목파일, 리눅스용 conio 파일 추가<BR>
   Version 2 리눅스버젼 특수문자로 바꿈, Makefile 추가<BR>
   Version 3 오목이란 게임이 정상 작동하도록 수정<BR>
   Version 4 세부적 수정 사항들 수정<BR>
   Version 5 (예정) 렌주룰, 타이머 적용<BR>
   Version 6 (예정) GUI 적용<BR>
2. 개발자 관점에서의 프로젝트 설명<BR>
  -자료구조 Array를 이용하여 바둑판 구현<BR>
  -프로젝트 구조<BR>
  　　　　　　　　　Omok(게임)<BR>
　　　　　　　　　　Makefile<BR>
　　　　　　　　　　　main.c<BR>
　　　　　　omokfunction.c conio.c<BR>
　　　　　　　　omok.h   conio.h<BR>
           
  -알고리즘 바둑판의 값의 변경을 통한 돌의 위치 확인 하고 그리고 승패 결정<BR>
  -기본기능 Reset, Exit, play 기능<BR>
  -추가기능 (예정)렌주룰, 타이머, GUI, AI<BR>
***
