# 튜토리얼

##목차  

####1. [목표](#target)  
####2. [WordPress](#wp)  
####3. [Static Output 플러그인](#stout)  
####4. [GitHub 적용](#upload)
####5. [결과](#example)

<a name="target"/>
## 1. 목표

우리의 목표는 WordPress를 통해 Github Page를 꾸미는 데에 있다.
이미 WordPress를 사용 중이여서, 그 웹 페이지를 그대로 Github에 이식하고 싶은 사람이나, 
Github Page를 꾸미려는데 WordPress의 테마를 이용해서 꾸미려는 사람을 그 대상으로 한다.

<a name="wp"/>
## 2. WordPress
중략

<a name="stout"/>
## 3. Static Output 플러그인

플러그인으로 [WP Static HTML Output](https://wordpress.org/plugins/static-html-output-plugin/)을 이용한다.
![플러그인 설치](https://raw.githubusercontent.com/SKKU-OSS-DO/SKKU-OSS-DO.github.io/master/img4wiki/plugin.jpg)
위와 같이 플러그인 페이지에 가서 "Ad New"버튼을 눌러 WP Static HTML Output 플러그인을 설치한 후, 
설치 후에 그 플러그인을 Activate한다.

![플러그인 사용](https://raw.githubusercontent.com/SKKU-OSS-DO/SKKU-OSS-DO.github.io/master/img4wiki/realUse.jpg)
Activate를 한 후에는 위와 같이 Tools탭에 WP Static HTML Output이라는 메뉴가 생성되어 있다.
Generate Zip archive of whole site를 체크한 후에, Base Url에는 루트페이지가 될 주소를 적어준다.
(ex. 이 repo페이지 경우에는 https://skku-oss-do.github.io 라고 적는다.)<br>

"Generate"버튼을 누르고 조금 기다린 후에 Download Archive가 생긴다.
그 링크를 누르면 .zip형태로 파일을 다운할 수 있다.
다운한 파일을 압축 해제해서 살펴보면, 상당히 깊은 디렉토리 구조로 되어 있는데, 
index.html파일이 나올 때까지 들어가면 그 위치가 루트 페이지가 될 위치이다.

<a name="upload"/>
## 4. GitHub 적용
[Github Page tutorial](https://pages.github.com/)
위 페이지에 가서 repo 생성까지 한 후에 그 repo에 
위 3번에서 만든 페이지들을 push해 주면 된다.

<a name="example"/>
## 5. 결과
* [Page1](https://skku-oss-do.github.io/SHG/)
* [Page2](https://skku-oss-do.github.io/KDY/)

## Trouble issue
####1.Simply Static (WP Plugin)
- Mobile Theme 적용 안됨 (12/01_2016)

####2.WP Static Html Output (WP Plugin)
- Shadow DOM으로 이루어 진 홈페이지 경우 index.html(1kb)로 정상적인 사용 불가 (12/03_2016)

####3.HTTrack (windows)
- (Waring) Traffic deny 
- GithubPage (12/07_2016)
'The page at 'https://skku-oss-do.github.io/SHG/' was loaded over HTTPS, but requested an insecure font 'http://fonts.gstatic.com/s/tulpenone/v6/zIBZqHVchKl0ZjPbCjECkvk_vArhqVIZ0nv9q090hN8.woff2'. This request has been blocked; the content must be served over HTTPS.'
=>Change to '//fonts.gstatic.com/s/tulpenone/v6/zIBZqHVchKl0ZjPbCjECkvk_vArhqVIZ0nv9q090hN8.woff2'

####4.Static snapshot (Mac + WP Plugin)
- (Waring) LF will be replaced by CRLF (12/05_2016)



