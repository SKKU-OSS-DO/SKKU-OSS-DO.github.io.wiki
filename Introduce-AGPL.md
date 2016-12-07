![AGPL](https://upload.wikimedia.org/wikipedia/commons/0/06/AGPLv3_Logo.svg)

# GNU Affero GPL v3.0
Affero 일반 공중 라이센스라고 하며 공식적으로는 FSF(자유 소프트웨어 재단)에서 현재 관리하고 있는 Affero GPL와, 비공식적으로 Affero, inc.에서 만든 Affero 라이센스를 의미한다. 2002년 3월에 Affero, inc.에서 GNU 일반 공중 라이센스 버전 2(GPLv2)를 기반으로 하여 Affero 일반 공중 라이센스 버전 1을 만들었다.
Affero GPL의 핵심은 응용 프로그램 서비스 제공 업체(ASP)가 기존 GPL의 카피 레프트 조항의 허점을 이용하는 것을 막기 위해 나왔으며 웹 어플리케이션과 같이 AGPL 라이센스를 가지고 있는 것이 네트워크 내에서 서비스 된다면 전체 코드를 제공해야 된다는 것이다.
##링크  
* [Affero GPL - GNU 홈페이지] (https://www.gnu.org/licenses/agpl-3.0.html)  
* [Affero 홈페이지] (http://affero.org/) (GNU에게 라이센스 관리를 넘김)  
* [GNU Affero wiki] (https://en.wikipedia.org/wiki/GNU_Affero_General_Public_License)  
* [Affero wiki] (https://en.wikipedia.org/wiki/Affero_General_Public_License)  
* [한국 GNU 사이트] (http://korea.gnu.org)
* [AGPL 번역 - 한국 GNU] (http://korea.gnu.org/documents/copyleft/oagpl.ko.html)

##목차  
1. [유래](#history)  
2. [AGPL 특징](#agpl)  
3. [실효성(예제 사례)](#example)
4. [단점](#dis)
5. [LGPL과의 관계](#lgpl)

<a name="history"/>
## 유래
2000년에 헨리 풀과 리차드 스톨만은 GPL v2의 ASP 허점으로 인해 해결하는 방법을 논의하였다. 2001년 헨리 풀은 Affero, inc.를 설립하였고 Affero의 코드를 사용하여 웹 서비스를 만드는 다른 회사때문에 새로운 라이센스를 필요로 하였다. 2002년 자신의 코드를 출력하는 프로그램인 quine에서 아이디어를 얻었다. 2002년 3월 Affero, Inc.는 Affero 프로젝트에 사용할 AGPL v1를 배포하였다. 
자유 소프트웨어 재단은 GPL v3에 AGPL v1의 특별한 규정으 포함하길 원하였지만 각 라이센스 특수성을 인정하여 AGPL, GPL을 독립적으로 배포하였다. 최종적으로 AGPL v1과의 관계로 인해 Affero의 이름을 유지하며 GNU GPL v3와 버전 번호를 맞추어 최종적으로 GUN AGPL v3를 2007년 11월 19에 FSF에 의해 배포하게 된다. AGPL은 GPL v3와 상호 호환성의 형태를 위한 조항(각 라이센스의 13항)을 가지고 있다.

<a name="agpl">
## AGPL 특징  
AGPL은 GPL 3판에 추가될 내용을 먼저 담고 있는 사용허가서의 하나이며 형식면에서 볼 때 AGPL은 GPL을 그대로 차용한 후에 제2조에 하나의 조항을 추가해서 만든 것이다. 추가된 제2조 4항은 다음과 같다.  

    제 4 항. 프로그램이 컴퓨터 네트워크를 통해 대화형으로 작동되도록 의도된 것이었고  
    양도받은 특정 판(version)이 이를 사용하는 어떠한 사용자에 대해서도 전체 원시 코드의  
    전송을 요청할 수 있는 기능을 제공하고 있다면, 프로그램을 개작하거나 2차적 프로그램을  
    창작할 때 이러한 기능을 제외시킬 수 없습니다. 또한 개작된 프로그램이나 2차적 프로그램의  
    전체 원시 코드의 전송을 HTTP로 즉시 요청할 수 있는 기회를 컴퓨터 네트워크를 통해  
    프로그램을 작동시키는 모든 사용자에게 동등하게 제공해야 합니다.  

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

<a name="dis"/>
##단점 
AGPL은 앞에서 보신 것처럼 제약이 많습니다. AGPL에 조금이라도 관련된 소스를 사용하게 되면 전체 코드를 공개해야 하기 때문입니다.


<a name="lgpl"/>
##LGPL
* LGPL이 나오게 된 계기

상용 Library와 동일한 기능을 제공하는 Library에 GNU와 같은 엄격한 라이센스를 적용하게 되면, 개발자들이 Library의 사용을 안하게 됩니다. 오히려 이미 널리 사용되고 있는 상용 Library와 동일한 기능을 제공하는 Library를 LGPL로 배포하여 그 사용을 장려하고 사실상의 표준으로 유도하는 점과 관련된 다른 오픈 소스 소프트웨어를 보다 더 많이 사용할 수 있도록 하겠다는 것이 LGPL을 만든 FSF의 전략이다.

* LPGL 규정 

1. 소프트웨어를 배포하는 경우 LGPL에 의해 배포된다는 사실 명시
2. LGPL Library의 일부를 수정하는 경우 수정한 Library를 LGPL에 의해 소스 코드 공개
3. LGPL Library에 응용프로그램을 링크시킬(Static과 Dynamic Linking 모두) 경우 해당 응용프로그램의 소스를 공개할 필요 없음. 다만 사용자가 Library 수정 후 동일한 실행 파일을 생성할 수 있도록 Static Linking시에는 응용프로그램의 Object Code를 제공해야 함