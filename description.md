https://shutcoding.tistory.com/23

https://velog.io/@hidaehyunlee/ftserver-%EC%84%A0%ED%96%89%EC%A7%80%EC%8B%9D-Docker-Debian-Buster-Nginx-

https://velog.io/@hidaehyunlee/ftserver-%EC%B4%9D-%EC%A0%95%EB%A6%AC-%EB%8F%84%EC%BB%A4-%EC%84%A4%EC%B9%98%EB%B6%80%ED%84%B0-%EC%9B%8C%EB%93%9C%ED%94%84%EB%A0%88%EC%8A%A4-%EA%B5%AC%EC%B6%95%EA%B9%8C%EC%A7%80

`ft_server 는 시스템 관리 개념을 소개하기 위한 과제이다. 스크립트를 이용해 업무를 자동화**하는 것의 중요성을 깨닫게 될 것이다. 이를 위해 `Docker` 기술을 학습하고 완전한 웹 서버를 설치해본다.`

```
일반 지침사항
	1. srcs 라는 폴더 안에 서버 환경설정을 위한 모든 파일을 위치시켜라.
	2. Dockerfile 은 깃 저장소의 루트에 있어야 한다. 이건 당신의 container를 build할 것이다.
	3. docer-compose는 사용할 수 없다. (docker-compose : container실행을 간편히 해주는 것 )
	4. WordPress 웹 사이트에 필요한 모든 파일은 srcs안에 있어야 한다.
필수 사항
	오직 하나의 Docker container 안에 Ngnix 웹 서버를 설치해야 한다.
	이 container의 OS는 Debian Buster여야 한다.
	당신의 웹 서버는 여러 서비스가 연동되어야한다. 여기서 말하는 서비스는 다음을 의미한다 .
	Wordpress 웹사이트
	phpMyAdmin
	MySQL : SQL 데이터베이스는 phpMyAdmin과 워드프레스에서 연동하여 사용이 가능해야 한다.
	당신의 서버는 SSL 프로토콜을 사용해야 한다.
	URL redirection을 처리해야 한다.
	언제든 해제할 수 있는 autoindex가 적용되어야 한다.

```

도커와 컨테이너에 대한 개념 링크 : https://tech.osci.kr/2020/03/03/91690167/#%EC%9E%A5%EC%A0%90

위 링크에서 말하고자 하는 부분은 virtual machine 와 비교해서 말해준다.

`컨테이너는 가상머신과 마찬가지로 애플리케이션을 관련 라이브러리 및 종속 항목과 함께 패키지로 묶어 소프트웨어 서비스 구동을 위한 격리 환경을 마련해 줍니다.`

- 이미지

  컨테이너 실행에 필요한 파일과 설정 값 등을 포함하고 있는 것, 상태값 없음, 변경불가

  **컨테이너는 이미지를 실행한 상태**

  추가되거나 변경 값은 컨테이너에 저장

  같은 이미지에서 여러가지 컨테이너를 생성 가능

  컨테이너가 삭제되어도 이미지는 변하지 않고 그대로 남음

  `이미지  : 컨테이너를 실행하기 위한 모든 정보 가지고 있는 파일. 의존성 파일들 컴파일or설치 필요x`

  새로운 서버가 추가되면 미리 만들어놓은 이미지를 다운받고 컨테이너를 생성하면 되는 것

- dockerfile command

  - FROM

    새 작업할 베이스 이미지 지정

  - LABEL

    이미지에 메타테이터 추가 (버전 정보, 작성자, 코멘트 like 이미지 상세 정보

    ```bash
    docker image inspect --format="{{ .Config.Lables }}" [이미지명]
    ```

    ㄴ> 메타테이터 확인 방법

  - RUN

    새 이미지 레이어를 만들고 명령 실행, 결과 커밋

    같은 결과가 나와도 RUN이 여러 줄 이면 여러 레이어 생성이고 한줄로 작성하면 레이어 하나 생성

  - COPY

    호스트OS의 파일 또는 디렉토리를 컨테이너 안의 경로로 복사

    ft_server 과제를 위해 수정해줬던 설정 파일들을 이 명령어로 미리 src 폴더에 넣어둘 것

  - EXPOSE

    해당 컨테이너가 런타임에 지정된 네트워크 포트에서 수신 대기중이라는 것

    보통 컨테이너 실행자와 도커파일 작성자간 협의된 포트를 명시하기 위함

    이 명령 자체가 작성된 포트를 실행하여 listening 상태로 올려주거나 하지는 않기 때문에, 실제로 포트를 열기 위해선 container run 에서 -p 옵션을 사용해야 한다.

    ```bash
    docker run -p 80:80/tcp -p 80:80/udp ...
    ```

  - 명령어 순서

    `docker pull debian:buster` : 도커로 데비안 이미지 생성

    `docker run -it --name con_debian -p 80:80 -p 443:443 debian:buster`

    - -i 옵션은 interactive(입출력),

    - -t 옵션은 tty(터미널) 활성화

    - 일반적으로 터미널 사용하는 것처럼 컨테이너 환경을 만들어주는 옵션
    - `--name [컨테이너 이름]` 옵션을 통해 컨테이너 이름을 지정할 수 있다. 안하면 랜덤으로 생성?
    - -p 호스트포트번호:컨테이너포트번호 옵션은 컨테이너의 포트를 개방한 뒤 호스트 포트와 연결한다.
    - 컨테이너 포트와 호스트 포트에 대한 개념이 궁금하다면 [여기](https://blog.naver.com/alice_k106/220278762795) 참고.
    - `buster`를 명시하지 않아도 자동으로 최신 버전을 불러온다.

    `apt-get -y install nginx curl` : Nginx, cURL 설치

    `apt-get -y install openssl` : install openssl

    ```bash
    openssl req -newkey rsa:4096
    -days 365
    -nodes -x509
    -subj "/C=KR/ST=Seoul/L=Seoul/O=42Seoul/OU=Lee/CN=localhost"
    -keyout localhost.dev.key
    -out localhost.dev.crt
    ```

    -subj 옵션을 주지 않으면 CSR 생성시 필요한 각 항목에 대해서 사용자 입력을 요구한다.

    

    ​	localhost.dev.key 와 localhost.dev.crt가 생성된다. 옵션들을 하나하나 확인해보면,

    - req : 인증서 요청 및 인증서 생성 유틸.
    - -newkey : 개인키를 생성하기 위한 옵션.
    - -keyout <키 파일 이름> : 키 파일 이름을 지정해 키 파일 생성.
    - -out <인증서 이름> : 인증서 이름을 지정해 인증서 생성.
    - days 365 : 인증서의 유효기간을 작성하는 옵션.

    ```
    CSR ( Certificate Signing Request ) 이란?
    SSL 서버를 운영하는 회사의 정보를 암호화하여 인증 기관으로 보내 인증서를 발급받게 하는 일종의 신청서입니다.
    CSR은 ASCII 텍스트 파일로 생성됩니다.
    CSR을 생성할 때 서버의 식별명을 입력하게 됩니다. 식별명은 각 서버를 공유하게 나타내는 이름으로 다음과 같은 정보를 포함합니다.
    
    Country Name ( 국가코드) [] : KR
    State or Province Name ( 지역 ) [] : Seoul
    Locality Name ( 시/군/구 ) [] : Seocho
    Organization Name ( 회사명 ) [] : Hanbiro Inc
    Organizational Unit Name ( 부서명 ) [] : Linux Team
    Common Name ( 서비스도메인명 ) [] : www.hanbiro.com
    Email Address [] : hanbiro@hanbiro.com
    ```

    

    ```bash
    mv localhost.dev.crt etc/ssl/certs/
    mv localhost.dev.key etc/ssl/private/
    chmod 600 etc/ssl/certs/localhost.dev.crt etc/ssl/private/localhost.dev.key
    ```

    `apt-get -y innstall vim` : install vim to modify `etc/nginx/sites-available/default`

    `vim etc/nginx/sites-available/default`

    - 80번 포트로 수신되면 443 포트로 리다이렉션 시켜준다.
    - 443 포트를 위한 서버 블록에는 ssl on 과 인증서의 경로를 작성해준다. 나머지는 기존에 있던 설정 그대로.

  ---

####  php-fpm 설치 및 nginx 설정

- php : 대표적인 서버 사이드 스크립트 언어

- CGI : 공통 게이트웨이 인터페이스

  nginx는 웹서버이기 때문에 정적 콘텐츠밖에 다루지 못한다. 동적 페이지를 구현하기 위해서는 웹 서버 대신 동적 콘텐츠를 읽은 뒤 html로 변환시켜 웹 서버에게 다시 전달해주는 **외부 프로그램(php 모듈)**이 필요하다. 이런 **연결 과정의 방법 혹은 규약을 정의한 것이 CGI**이다.

- php-fpm (PHP FastCGI Process Manager) : 일반 GCI 보다 빠른 처리가 가능한 FastGCI.

  `php-fpm` 을 통해 **nginx와 php를 연동시켜 우리의 웹 서버가 정적 콘텐츠 뿐만 아니라 동적 콘텐츠를 다룰 수 있도록** 만드는 것이다.

`apt-get install php-fpm` : install php-fpm

`vim /etc/nginx/sites-available/default` : nginx default 파일에 php 처리를 위한 설정을 추가

​																			autoindex 리스트에 `index.php`도 추가

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcKWyHV%2FbtqEnhaYJGO%2F2oRNSYTDARgX9BOhCODyfK%2Fimg.png" alt="a" style="zoom:50%;" />

참고 리소스(웹) : URI 가 지정한 어느 항목

#### nginx autoindex 설정

- autoindex 가 뭔지 알고싶다면 먼저 웹서버가 **리소스 매핑과 접근**을 어떻게 하는지 부터 알아야함

  ```
  일반적으로 웹 서버 파일 시스템의 특별한 한 폴더를 웹 콘텐츠를 위해 사용한다. 이 폴더를 문서루트 혹은 docroot라고 부른다. 리소스 매핑의 가장 단순한 형태는 요청 URI를 dotroot 안에 있는 파일의 이름으로 사용하는 것이다.
  
  만약 파일이 아닌 디렉토리를 가리키는 url에 대한 요청을 받았을 때는, 요청한 url에 대응되는 디렉토리 안에서 index.html 혹은 index.htm으로 이름 붙은 파일을 찾아 그 파일의 콘텐츠를 반환한다. 이를 autoindex 라고 부른다.
  ```

  

#### mariaDB(mysql)설치

```bash
apt-get -y install mariadb-server php-mysql php-mbstring
```

- ft_server 과제에서는 mysql을 설치하라고하지만, 데비안 버스터에서는 `mariaDB`만을 지원한다. mariaDB도 mysql을 기반으로 만들어졌기때문에 mysql 명령어와 완전히 호환된다.
- `php-mysql`은 php에서 mysql에 접근할 수 있게 해주는 모듈이다.
- `php-mbstring`은 2바이트 확장 문자를 읽을 수 있도록 해주는 모듈이다.



#### Wordpress 설치

- 설치 : wget 은 인터넷에 있는 파일 다운해줄 수 있는 툴이다

```bash
wget https://wordpress.org/latest.tar.gz
tar -xvf latest.tar.gz
mv wordpress/ var/www/html/
```



- 권한 설정 

chown : 소유권 변경 

chmod : 권한 변경

```bash
chown -R www-data:www-data /var/www/html/wordpress
```

nginx.conf를 보면 user로 www-data가 작성되어있다. wordpress의 유저 그룹을 그에 맞게 설정해준 것이다.



- wp-config.php 파일 수정

`wp-config-sample.php` 을 복사해 `wp-config.php` 를 만든다.

```bash
cp -rp var/www/html/wordpress/wp-config-sample.php var/www/html/wordpress/wp-config.php 
```

`wp-config.php` 파일의 DB_NAME, DB_USER, DB_PASSWORD 3가지 항목을 수정해준다.

```bash
vim var/www/html/wordpress/wp-config.php 
```

---

### wordpress를 위한 DB 테이블 생성

- db 설정을 위해 mysql을 실행시킨다.

  ```bash
  service mysql start
  ```

- mysql 접속 및 DB 생성

  ```mysql
  mysql # 실행시키면 mysql로 들어가짐
  
  CREATE DATABASE wordpress;
  # `;` 꼭 입력하기;
  ```

  `SHOW DATABASES;` 명령어를 통해 DB목록을 확인할 수 있다.

  그 외 mysql 문법이 궁금하다면 [예제로 익히는 SQL 문법](https://yeosong1.github.io/sql문법) 확인!

- 유저 생성

  ```mysql
  # on mysql
  CREATE USER 'tyou'@'localhost' IDENTIFIED BY 'tyou';
  #create user '계정아이디'@localhost identified by '비밀번호';  를 입력합니다.
  GRANT ALL PRIVILEGES ON wordpress.* TO 'daelee'@'localhost' WITH GRANT OPTION;
  #grant all privileges on 디비이름.* to MySQL아이디@접속서버 identified by '패스워드' with grant option;
  #flush privileges;
  #위는 일반사용자 추가
  ```

  `@'localhost'` 는 로컬 접속만 허용하겠다는 뜻이고 `@'%'`로 작성하면 외부 접속을 허용하겠다는 뜻이다.

- 설정 업데이트

  ```mysql
  # on mysql
  USE wordpress;
  SHOW TABLES;
  ```

  `exit` 로 mysql을 빠져나올 수 있다.

- php7.3-fpm 재시작

  ```bash
  service php7.3-fpm restart
  ```

  php-mysql로 php 설정이 변경되었기 때문.

## phpMyAdmin 설치

### 설치 및 압축해제

```bash
apt-get install -y wget
wget https://files.phpmyadmin.net/phpMyAdmin/5.0.2/phpMyAdmin-5.0.2-all-languages.tar.gz
tar -xvf phpMyAdmin-5.0.2-all-languages.tar.gz
mv phpMyAdmin-5.0.2-all-languages phpmyadmin
mv phpmyadmin /var/www/html/
```

- phpMyAdmin 은 wget으로 설치한다.
- 압축 해제 후 폴더 이름을 `phpmyadmin` 으로 바꿔서 우리 서버의 루트 디렉토리(/var/www/html)에 위치시킨다.

### 쿠키 권한을 위한 blowfish 암호 설정

- `phpmyadmin` 폴더에 들어가보면 정말 많은 파일들이 있다. 그 중 config.sample.inc.php을 복사해 `config.inc.php` 파일을 만든다.

  ```bash
  cp -rp var/www/html/phpmyadmin/config.sample.inc.php var/www/html/phpmyadmin/config.inc.php 
  # r 하위 까지 다 복사, p 권한까지 복사
  ```

- [blowfish 암호 생성 사이트](https://phpsolved.com/phpmyadmin-blowfish-secret-generator/?g=[insert_php]echo $code;[/insert_php]) 에서 키를 생성/복사한 뒤 `config.inc.php`에 추가한다.

  ```bash
  vim var/www/html/phpmyadmin/config.inc.php
  ```

  ```nginx
  $cfg['blowfish_secret'] = ''; /* YOU MUST FILL IN THIS FOR COOKIE AUTH! */
  ```

- nginx 재시작

  ```bash
  service nginx reload
  ```

##### phpmyadmin을 위한 DB테이블 생성

- db 설정을 위해 mysql을 실행시킨다.

  ```bash
  service mysql start
  ```

- phpmyadmin/sql 폴더의 `create_table.sql` 파일을 mysql로 리다이렉션 시켜준다.

  ```bash
  mysql < var/www/html/phpmyadmin/sql/create_tables.sql
  ```

##### phpmyadmin 로컬로 접속해보기

https://127.0.0.1/phpmyadmin 에 접속한 뒤 wordpress/wp-config.php 에서 설정한 ID와 PW를 입력하면 아래 사진처럼 데이터베이스를 GUI로 편리하게 관리할 수 있다.

---

파일 별 해설

default

```
server {
        listen 80;
        listen [::]:80; -> ipv6 뜻 
        
        참고 : https://serverfault.com/questions/444554/what-does-mean-as-an-ip-address-bracket-colon-colon-bracket
        
        return 301 https://$host$request_uri;
        
        301 : 리다이렉션
}

server {
        listen 443 ssl;
        listen [::]:442 ssl;

        # ssl setting
        ssl on;
        ssl_certificate /etc/ssl/certs/localhost.dev.crt; -> 인증서
        ssl_certificate_key /etc/ssl/private/localhost.dev.key ->개인키 지정
        

        # set root dir of server
        root /var/www/html;

        # autoindex
        index index.html index.htm index.php  index.nginx-debian.html;

        server_name ft_server;
        location / {
                autoindex on;
                try_files $uri $uri/ =404;
        }
        location {} : 도메인 내부의 2차 라우팅 like ~.com/[이 부분]
				try_file 옵션 : 1. 1차 라우팅 2. 2차라우팅
				
        # PHP
        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/var/run/php/php7.3-fpm.sock;
        }
        fastcgi_pass : 위치를 명시해 요청이 FastCGI서버에 전달되게 지정한다.
```

chown

`chown user:group /path/to/file_or_directory`, -R : 하위 dir까지

mysql -u: 접속할 mysql 계정명 지정을 위한 옵션

CMD 은 docker run할때

default :  nginx 설정파일

config.inc.php :  phpmyadmin 설정파일

wp-config.php : wordpress 설정파일



