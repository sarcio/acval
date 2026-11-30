# acval

Apache Configuration Validator

Apache `httpd.conf`와 `Include`된 파일들을 읽어, 설정 지시자를 파일·섹션(Directory, VirtualHost 등) 계층별 표로 정리해 보여주는 도구입니다. 이 저장소에는 실행 파일(`acval.jar`)만 있습니다.

## 실행
Java가 필요합니다. 라이브러리가 jar에 포함되어 있어 추가 설치는 없습니다.

```
java -jar acval.jar -f /etc/httpd/conf/httpd.conf
```

`-f`를 생략하면 httpd.conf 경로를 물어봅니다.

## 옵션
| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-f`, `--filename` | 설정 파일 경로 |
| `-t`, `--type` | 제품 (`httpd`, 기본값). `tomcat`은 미구현 |
| `-s`, `--server` | 결과를 HTML로 서빙하는 서버 시작 |
| `-p`, `--port` | 서버 포트 (기본 80) |
| `-o`, `--output` | 서버 모드에서도 콘솔에 출력 |
| `-d`, `--debug` | 디버그 로그 |
| `-twk`, `--tablewidthkey` / `-twv`, `--tablewidthvalue` | 표 폭 |

## 출력
각 지시자가 어느 파일의 어느 섹션 안에 있는지 함께 표시합니다.

- 최상위: 파일 / 키 / 값
- 섹션 안: 파일 / 섹션 종류 / 섹션 이름 / 키 / 값
- 섹션 2단 중첩(예: VirtualHost 안의 Directory)까지 표시

## 주의
- 설정을 읽어서 정리해 줄 뿐, 문법 오류나 설정 값의 적절성을 **검증하지는 않습니다.**
- `Include`의 와일드카드(`*.conf`)는 지원하지 않습니다.
- 서버 모드(`-s`)는 인증 없이 모든 인터페이스에 결과를 공개하므로, 신뢰할 수 없는 네트워크에서는 사용하지 마세요.
- Tomcat, iPlanet 등 httpd 이외의 제품은 지원하지 않습니다.
