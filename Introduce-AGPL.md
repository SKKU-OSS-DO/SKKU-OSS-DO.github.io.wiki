# GNU Affero GPL v3.0
Affero 일반 공중 라이센스라고 하며 공식적으로는 FSF(자유 소프트웨어 재단)에서 현재 관리하고 있는 Affero GPL와, 비공식적으로 Affero, inc.에서 만든 Affero 라이센스를 의미한다. 2002년 3월에 Affero, inc.에서 GNU 일반 공중 라이센스 버전 2(GPLv2)를 기반으로 하여 Affero 일반 공중 라이센스 버전 1을 만들었다.
Affero GPL의 핵심은 응용 프로그램 서비스 제공 업체(ASP)가 기존 GPL의 카피 레프트 조항의 허점을 이용하는 것을 막기 위해 나왔으며 웹 어플리케이션과 같이 AGPL 라이센스를 가지고 있는 것이 네트워크 내에서 서비스 된다면 전체 코드를 제공해야 된다는 것이다.
##링크  
* [Affero GPL - GNU 홈페이지] (https://www.gnu.org/licenses/agpl-3.0.html)  
* [Affero 홈페이지] (http://affero.org/) (GNU에게 라이센스 관리를 넘김)  
* [Affero wiki] (https://en.wikipedia.org/wiki/Affero_General_Public_License)  

##목차  
1. [유래](#history)  
2. [GPL과의 관계](#gpl)  
3. [실효성(예제 사례)](#example)

<a name="history"/>
## 유래
헨리 풀이 만듬

<a name="gpl"/>
## GPL과의 관계
AGPL은 GPL v3와 상호 호환성의 형태를 위한 조항(각 라이센스의 13항)을 가지고 있다.

<a name="example"/>
## 실효성
<예제 상황>

1. AGPL을 따르는 오픈소스를 링크하여 Linux에서 드라이버를 작성 한다.

2. 작성된 Linux용 드라이버를 서비스하는 프로그램에서 호출하여 사용 한다.

3. 네트워크를 통해서 사용자가 서비스하는 프로그램에 접속하여 서비스를 받는다.

위의 경우 소스코드를 라이브러리 형태로 포함만 하였어도 Linux 드라이버 또한 AGPL 저작물이 됩니다.
또한, Linux용 드라이버를 호출하여 사용하는 서비스 프로그램의 경우 
AGPL 저작물인 Linux 드라이버를 사용하고 있기 때문에 결합된 프로그램 전체가 AGPL이 적용 됩니다.

결론. 서비스 프로그램 전체가 AGPL을 적용 받습니다.