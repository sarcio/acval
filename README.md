# acval

Apache Configuration Validator (v1.1.5)

Apache HTTP Server의 `httpd.conf`와 포함된 설정 파일을 읽어 지시자를 파일과 섹션 계층별 표로 보여주는 도구입니다.

이 저장소는 배포 파일(`acval.jar`)과 사용 문서를 제공합니다.

## 목차

- [주요 기능](#주요-기능)
- [요구사항](#요구사항)
- [사용법](#사용법)
- [실행 옵션](#실행-옵션)
- [결과](#결과)
- [제한 사항](#제한-사항)
- [변경 이력](#변경-이력)
- [관련 문서](#관련-문서)

## 주요 기능

- `httpd.conf`와 `Include`, `IncludeOptional`로 포함된 파일을 함께 읽습니다.
- `Define`과 시작 스크립트(`env.sh`, `envvars`)가 정하는 `${변수}`를 치환합니다.
- 지시자를 파일과 섹션 계층별 표로 정리합니다.
- 콘솔 출력과 내장 HTTP 서버의 HTML 출력을 지원합니다.
- 설정 파일을 복사해 분석하거나, 결과를 저장해 서버 간 설정과 변경 전후를 비교할 수 있습니다.

## 요구사항

- Java 5 이상 (외부 라이브러리 불필요, 단일 JAR로 실행)

## 사용법

```sh
java -jar acval.jar -f /etc/httpd/conf/httpd.conf

```

`-f`를 생략하면 httpd.conf 경로를 물어봅니다. 표는 stdout, 진행 메시지, 경고, 디버그 로그는 stderr로 나가므로 결과만 파일로 저장할 수 있습니다.

```sh
java -jar acval.jar -f /etc/httpd/conf/httpd.conf > result.txt

```

### 웹으로 보기

```sh
java -jar acval.jar -f /etc/httpd/conf/httpd.conf -s -p 8080

```

브라우저에서 `http://127.0.0.1:8080/`을 열면 같은 결과를 HTML 표로 볼 수 있습니다. 기본 바인딩 주소는 `127.0.0.1`입니다. 다른 PC의 접속을 허용하려면 `-b 0.0.0.0`을 지정합니다. 인증 기능이 없으므로 신뢰할 수 있는 네트워크에서 사용해야 합니다.

### 다른 서버의 설정 분석

상대 경로 `Include`(예: `Include conf.d/*.conf`)는 httpd와 같게 `ServerRoot` 기준으로 찾습니다. 설정 파일을 다른 PC로 복사해 와서 `ServerRoot`(예: `/etc/httpd`)가 그 PC에 없으면, 복사본으로 보고 httpd.conf가 있는 폴더와 그 상위 폴더를 기준으로 찾습니다. `ServerRoot`가 없는 설정도 같습니다. `Include /etc/httpd/conf.d/*.conf`처럼 원래 `ServerRoot` 아래를 가리키는 절대 경로도 그 경로에 파일이 없으면 복사본에서 찾습니다. 예를 들어 원래 서버의 `/etc/httpd/conf/httpd.conf`와 `/etc/httpd/conf.d/`를 같은 구조로 복사하면 됩니다.

분석하는 PC에도 같은 `ServerRoot` 폴더가 있으면(그 PC에 httpd가 설치된 경우) httpd와 같게 그 폴더에서만 찾습니다. 이때 복사본 폴더에서 찾으려면 `--include-fallback`을 줍니다. `ServerRoot` 밖의 절대 경로(LENA의 `/engn/servers/WEB_8080/conf/extra/*.conf`)가 그 PC에 없으면 경로 뒷부분(`extra/*.conf`)으로 복사본 폴더에서 찾습니다.

```text
copy/conf/httpd.conf
copy/conf.d/*.conf

java -jar acval.jar -f copy/conf/httpd.conf

```

### 시작 스크립트 변수

LENA처럼 `Include ${INSTALL_PATH}/conf/extra/httpd-ssl.conf`, `Listen ${SERVICE_PORT}`의 값을 시작 스크립트가 정하는 경우, httpd.conf 폴더의 상위 폴더에 있는 `env.sh`(LENA, 이어서 `bin/customenv.sh`), 같은 폴더의 `env.sh`나 `envvars`(Debian, Ubuntu), 상위 폴더의 `bin/envvars`(Apache 빌드) 중 처음 찾은 파일을 읽습니다. 다른 파일이면 `-env`로 지정합니다. `${변수}`는 파일의 `Define`, 시작 스크립트 변수, 실행한 셸의 환경 변수 순서로 찾고, 어디에도 없으면 그대로 두고 경고합니다. 시작 스크립트는 `export NAME=값`, `${X}`, `${X:-기본값}`, 따옴표, `` `expr ${A} + N` ``만 처리하고, `cd ...; pwd`, `` `hostname` `` 같은 명령이나 `if` 블록 안의 값은 실행하거나 짐작하지 않고 그대로 두며, 대입한 파일과 줄을 `value not known` 경고로 알려줍니다.

```sh
java -jar acval.jar -f /opt/lena/servers/web01/conf/httpd.conf                  # env.sh 자동
java -jar acval.jar -f httpd.conf -env env.sh                                    # 직접 지정
```

## 실행 옵션

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-v`, `--version` | 버전 출력 |
| `-f`, `--filename` | httpd.conf 경로 |
| `-t`, `--type` | 제품. `httpd`만 지원 (기본값) |
| `-s`, `--server` | 결과를 HTML로 제공 |
| `-b`, `--bind` | 서버 바인딩 주소 (기본 `127.0.0.1`) |
| `-p`, `--port` | 서버 포트 (기본 `8080`) |
| `-o`, `--output` | 서버 모드에서도 콘솔에 출력 |
| `-env`, `--envfile` | `${변수}` 값을 정하는 시작 스크립트 파일(`env.sh`, `envvars`). 없으면 httpd.conf 근처에서 자동으로 찾음 |
| `--include-fallback` | `ServerRoot` 폴더가 분석하는 PC에 있어도, 거기서 못 찾은 Include를 httpd.conf가 있는 폴더와 그 상위 폴더 기준으로도 찾음. `ServerRoot` 폴더가 없으면 옵션 없이도 이렇게 찾음 |
| `-d`, `--debug` | 디버그 로그 |
| `-twk`, `-twv` | v1.0.0 호환용, 무시됨 |

### 종료 코드

| 코드 | 의미 |
|---|---|
| 0 | 정상 |
| 1 | 설정 파일이나 `-env` 파일 없음, 서버 시작 실패(포트 사용 중, 잘못된 주소 등) |
| 2 | 잘못된 옵션, 미지원 제품 |

## 결과

```text
| httpd.conf | ServerRoot                    | /etc/httpd                              |
|            | Listen                        | 80                                      |
|            | Directory   | "/var/www/html" | Options              | Indexes FollowSymLinks |
|            | VirtualHost | *:80            | ServerName           | example.com            |
|            |             |                 | Directory  | "/var/www/example" | Require | all granted |
| 10-a.conf  | Timeout                       | 60                                      |

```

- 각 지시자가 어느 파일, 어느 섹션 안에 있는지 함께 표시합니다. 앞 줄과 같은 파일, 섹션은 비워 둡니다.
- `Include`/`IncludeOptional`된 파일(와일드카드 `conf.d/*.conf`, 디렉터리 포함)도 Include된 위치에 이어서 표시합니다. httpd와 같게 와일드카드는 `.`으로 시작하는 숨김 파일을 제외합니다.
- 섹션이 3단계 이상 중첩되면 `이름 > 이름` 경로로 표시합니다.

## 제한 사항

- 설정 문법이나 값의 적절성은 검증하지 않습니다. 문법 검사는 `apachectl configtest` 또는 `httpd -t`로 수행합니다.
- `${변수}`는 시작 스크립트의 단순한 대입만 읽고, `<IfModule>`, `<IfDefine>` 조건을 평가하지 않습니다. 실행 중인 서버의 최종 설정과 VirtualHost 매칭 결과는 각각의 서버 도구로 확인해야 합니다(`httpd -S` 등).
- 지시자가 있는 파일과 섹션은 표시하지만 줄 번호는 표시하지 않습니다.
- Apache HTTP Server만 지원합니다. Tomcat, Nginx, iPlanet은 지원하지 않습니다.
- Linux/Unix 경로를 기준으로 구현했으며 Windows에서는 검증하지 않았습니다.
- 내장 HTTP 서버에는 인증 기능이 없습니다. 외부 접속을 허용할 때는 접근을 제한해야 합니다.

## 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v1.1.5 | 2026-12-04 | 시작 스크립트가 명령(`` `hostname` ``)으로 정하는 변수를 `not defined` 대신 `value not known`과 대입한 파일, 줄로 알려줌 |
| v1.1.4 | 2026-12-03 | `Define`과 시작 스크립트(`env.sh`, `envvars`)의 `${변수}` 치환, `-env` 옵션, 복사한 설정에서 `ServerRoot` 밖 절대 경로 Include 찾기 |
| v1.1.3 | 2026-12-02 | 다른 서버에서 복사한 설정에서 `--include-fallback` 없이 상대 경로 Include를 찾고, 원래 ServerRoot 아래의 절대 경로 Include도 찾음 |
| v1.1.2 | 2026-11-30 | 심볼릭 링크 순환 중복 출력, 서버 시작 실패 시 크래시, 줄 이음 표시 수정. ServerRoot 없을 때 상위 폴더 탐색, 와일드카드 숨김 파일 제외, 디버그 로그 stderr |
| v1.1.1 | 2026-11-30 | Include는 ServerRoot 기준(폴더 기준은 `--include-fallback`), 값 따옴표 원문 표시, 잘못된 와일드카드 크래시와 표시 누락 수정 |
| v1.1.0 | 2026-11-30 | Java 5 지원, Jetty 제거, HTML 이스케이프, 서버 기본 `127.0.0.1:8080`, Include 와일드카드, 크래시 수정 |
| v1.0.0 | 2016-08-04 | 최초 배포 (Java 6 이상, Jetty 내장, 서버 기본 `0.0.0.0:80`) |

변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다. 이전 버전의 jar는 [Releases](https://github.com/sarcio/acval/releases)와 버전별 태그에서 받을 수 있습니다.

### v1.0.0에서 바뀐 동작

- 서버 기본값이 `0.0.0.0:80`에서 `127.0.0.1:8080`으로 바뀌었습니다.
- 진행 메시지가 stderr로 나갑니다.
- 알 수 없는 옵션이나 `-t tomcat`은 오류로 종료합니다(v1.0.0은 무시하거나 아무 동작 없이 종료).

## 관련 문서

- [배포 파일](https://github.com/sarcio/acval): `acval.jar`
- [소스 저장소](https://github.com/sarcio/acval-src)
- [릴리스 노트](RELEASE_NOTES.md)
