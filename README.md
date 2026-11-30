# acval

Apache Configuration Validator (v1.1.2)

Apache `httpd.conf`와 `Include`된 파일들을 읽어, 설정 지시자를 파일, 섹션(Directory, VirtualHost 등) 계층별 표로 정리해 보여주는 도구입니다. 이 저장소에는 실행 파일(`acval.jar`)만 있습니다.

## 요구사항
- Java 5 이상 (외부 라이브러리 불필요, jar 하나로 실행)

## 실행
```
java -jar acval.jar -f /etc/httpd/conf/httpd.conf
```
`-f`를 생략하면 httpd.conf 경로를 물어봅니다. 표는 stdout, 진행 메시지, 경고, 디버그 로그는 stderr로 나가므로 결과만 파일로 저장할 수 있습니다.

```
java -jar acval.jar -f /etc/httpd/conf/httpd.conf > result.txt
```

### 웹으로 보기
```
java -jar acval.jar -f /etc/httpd/conf/httpd.conf -s -p 8080
```
브라우저에서 `http://127.0.0.1:8080/`을 열면 같은 결과를 HTML 표로 볼 수 있습니다. 기본적으로 **이 서버에서만 접속**됩니다. 다른 PC에서 봐야 하면 `-b 0.0.0.0`을 지정하세요. 인증이 없으므로 신뢰할 수 있는 네트워크에서만 사용하세요.

## 옵션
| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-v`, `--version` | 버전 출력 |
| `-f`, `--filename` | httpd.conf 경로 |
| `-t`, `--type` | 제품. `httpd`만 지원 (기본값) |
| `-s`, `--server` | 결과를 HTML로 서빙 |
| `-b`, `--bind` | 서버 바인딩 주소 (기본 `127.0.0.1`) |
| `-p`, `--port` | 서버 포트 (기본 `8080`) |
| `-o`, `--output` | 서버 모드에서도 콘솔에 출력 |
| `--include-fallback` | 상대 경로 Include를 `ServerRoot`에서 못 찾으면 httpd.conf가 있는 폴더와 그 상위 폴더 기준으로도 찾음 |
| `-d`, `--debug` | 디버그 로그 |
| `-twk`, `-twv` | v1.0.0 호환용, 무시됨 |

## 출력 예
```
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

## 종료 코드
| 코드 | 의미 |
|---|---|
| 0 | 정상 |
| 1 | 설정 파일 없음, 서버 시작 실패(포트 사용 중, 잘못된 주소 등) |
| 2 | 잘못된 옵션, 미지원 제품 |

## 다른 서버의 설정을 분석할 때
상대 경로 `Include`(예: `Include conf.d/*.conf`)는 httpd와 같게 `ServerRoot` 기준으로 찾습니다. 설정 파일을 다른 PC로 복사해 와서 분석하면 `ServerRoot`(예: `/etc/httpd`)가 그 PC에 없어 Include된 파일을 못 찾고 경고만 나올 수 있습니다. 이때 `--include-fallback`을 주면 httpd.conf가 있는 폴더와 그 상위 폴더를 기준으로도 찾습니다. `ServerRoot`가 없는 설정은 옵션 없이도 이렇게 찾습니다. 예를 들어 `Include conf.d/*.conf`라면 httpd.conf와 같은 폴더에 `conf.d/`를 두면 됩니다.
```
copy/httpd.conf
copy/conf.d/*.conf

java -jar acval.jar -f copy/httpd.conf --include-fallback
```

## 주의
- 설정을 읽어 정리해 줄 뿐, 문법 오류나 설정 값의 적절성을 **검증하지는 않습니다.**
- httpd 이외의 제품(Tomcat, iPlanet 등)은 지원하지 않습니다.

## 버전
| 버전 | 날짜 | 내용 |
|---|---|---|
| v1.1.2 | 2026-11-30 | 심볼릭 링크 순환 중복 출력, 서버 시작 실패 시 크래시, 줄 이음 표시 수정. ServerRoot 없을 때 상위 폴더 탐색, 와일드카드 숨김 파일 제외, 디버그 로그 stderr |
| v1.1.1 | 2026-11-30 | Include는 ServerRoot 기준(폴더 기준은 `--include-fallback`), 값 따옴표 원문 표시, 잘못된 와일드카드 크래시와 표시 누락 수정 |
| v1.1.0 | 2026-11-30 | Java 5 지원, Jetty 제거, HTML 이스케이프, 서버 기본 `127.0.0.1:8080`, Include 와일드카드, 크래시 수정 |
| v1.0.0 | 2016-08-04 | 최초 배포 (Java 6 이상, Jetty 내장, 서버 기본 `0.0.0.0:80`) |

변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다. 이전 버전의 jar는 [Releases](https://github.com/sarcio/acval/releases)와 버전별 태그에서 받을 수 있습니다.

### v1.0.0에서 바뀐 동작
- 서버 기본값이 `0.0.0.0:80`에서 `127.0.0.1:8080`으로 바뀌었습니다.
- 진행 메시지가 stderr로 나갑니다.
- 알 수 없는 옵션이나 `-t tomcat`은 오류로 종료합니다(v1.0.0은 무시하거나 아무 동작 없이 종료).
