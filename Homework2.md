두번째 과제물 위키문서

* 학기별 이수 조회에서는 각 학기에 이수한 학점과 이수한 과목들을 조회해 볼 수 있는 페이지이다.
* 이수 구분별 학점내역은 현재까지 신청한 과목들을 이수구분에 맞추어 현황을 보여주는 페이지이다.
* 수강신청 페이지에서는 2017년 1학기에 대한 수강신청으로 과목코드, 과목명, 구분, 학점을 입력하여 수강신청 할 수 있다.
* 수강신청 현황 조회에서는 2017년 1학기에 신청한 과목들을 조회해 볼 수 있다.

***
* Controller는 HomeController,ListsController,ViewController 이렇게 세 가지 컨트롤러가 존재하는데, HomeController에서는 처음에 보여질 메인페이지를 보여주는 역할을 하고, ListsController는 메인페이지에서 선택하는 것에 따른 결과(View)를 리턴하여 각 페이지를 보여주는 역할을 하며, ViewController에서는 학기별 이수한 과목들을 조회 할경우 그에 따른 결과 목록을 viewlist에 담아서(Sjlist라는 변수에) viewlist를 보여주는 역할을 한다.

* Model에는 Sjlist2라는 테이블의 생성자와 구성요소의 get,set메소드가 정의되어있다.

* DAO에 SjlistDAO에서는 쿼리문을 사용하여 데이터베이스 안의 값을 가져오거나 삭제하는 역할을 하며, 1학기 과목에 대한 쿼리문 , 학기 과목 쿼리문, 전체 과목 쿼리문, 과목 코드에 따른쿼리문 등이 구현되어있다.

* Service에서는 Controller에서 호출되는 메소드들이 구현되어 있는데 이는 각각 Dao의 메소드의 호출을 위임받았다.

(결국 Controller는 Service의 메소드를 호출하고 Service는 Dao의 메소드를 리턴하기 때문에 Controller에서 Dao메소드를 사용할 수 있게 되는 것이다.)

***

* View의 구성

* 메인페이지(home.jsp)
* 학기별 이수 조회 페이지(list.jsp)
* 학기별 이수 과목 조회(viewlist.jsp)
* 이수 구분별 조회 페이지(list2.jsp)
* 수강신청 페이지(listin.jsp)
* 수강신청 완료 페이지(addok.jsp)
* 수강신청 현황 조회 페이지(listcheck.jsp)

