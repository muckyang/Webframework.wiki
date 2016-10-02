# 회원가입/로그인 프로그램
***


* 회원가입 페이지로 이동한다.(go to register page 클릭)
* 회원가입 정보(아이디, 비밀번호, 이름, 성별, 이메일)를 입력한다. 

(이 때, 한가지라도 입력하지 않는다면 회원가입이 되지않고, 이미 동일한 아이디가 존재하는 경우에도 회원가입이 되지않는다.)
* register 버튼을 클릭하면 가입된 정보가 출력된다.
* 로그인 페이지로 이동한다.(go to login page 클릭)
* 가입한 아이디와 비밀먼호를 입력하면 그 회원의 정보가 출력된다.
* 아이디와 비밀번호가 일치해야만 로그인되며, 불일치 시 error페이지로 이동한다.

***

* 메인 페이지 : index.jsp 
* 회원가입 페이지 : register.jsp
* 회원가입 할 때 동일한 아이디 존재하는 경우 : sameId.jsp
* 회원가입 필요내용 중 하나라도 누락될 경우 : registererror.jsp
* 회원가입 정상적으로 성공 : registersuccess.jsp
* 로그인 페이지 : loginform.jsp
* 로그인 정보 불일치 : loginerror.jsp
* 로그인 성공 : loginsuccess.jsp

***

* Doregister클래스에서 이미 존재하는 아이디가 아니며, 누락된 정보가 없는 경우 회원가입에 성공하고, 이를 service객체에 추가시키고,
registersuccess.jsp에 전달하기위해 request.setAttribute("customer",customer)를 사용하여 key값 customer에 customer값을 저장하여 전달한다.

* Customerservice클래스에서 login 메소드에서 등록된 회원과 loginform에서 입력한 값과 일치하는 회원이 있을때만 정상 로그인이 가능하도록 구현
* instance.findCustomer(id)로 입력한 id와 동일한 id를 갖는 회원을 검색해서 Customer객체인 customera에 넣고 각각의 id와 password가 일치하는지 확인 
* Dologin클래스에서 login 메소드를 호출해 회원목록에 인자값으로 받은 id와 password가 일치하는 회원이 존재한다면 Customer객체에 리턴받아 해당값을 request.setAttribute("customer", customer)을 이용해 success.jsp에 전달한다.
