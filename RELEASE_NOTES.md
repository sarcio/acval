# 릴리스 노트

각 버전의 실행 파일은 같은 이름의 태그와 [Releases](https://github.com/sarcio/acval/releases)에 있습니다. 버전 번호는 버그 수정이면 끝자리, 기능이나 동작이 바뀌면 가운데 자리를 올립니다.

## v1.1.5 (2026-12-04)

LENA `env.sh`처럼 시작 스크립트가 명령으로 값을 정하는 변수를 "not defined"로 잘못 알려주던 문제를 고쳤습니다.

### Fixed
- `export INST_NAME=${LENA_NAME}_`hostname``처럼 명령으로 값을 정하는 변수를 `not defined`로 표시하고 `-env FILE`을 안내하던 문제. 이제 `value not known: ${INST_NAME} (set by a command or another unknown value in env.sh:24, left as written)`처럼 대입한 파일과 줄을 알려줍니다. 명령은 실행하지 않습니다(다른 서버에서 복사한 설정이면 분석하는 PC의 값이 들어가기 때문입니다). 어디에도 대입이 없는 변수만 `not defined`로 알려줍니다.

### Tested
- `tests/run-tests.sh` 통과(LENA 형식 샘플에 `INST_NAME=${SERVER_ID}_`hostname``과 rotatelogs 파이프 `ErrorLog` 추가, `-env` 파일의 명령 대입 검증 추가)
- 바꾼 샘플이 Ubuntu 24.04 apache2와 mod_jk의 `apache2 -t`를 `env.sh`를 읽은 뒤 통과하는 것을 확인
- 실제 Java 5(`tests/java5/verify.sh`) 통과

## v1.1.4 (2026-12-03)

LENA처럼 시작 스크립트(`env.sh`)가 정하는 `${INSTALL_PATH}` 같은 변수를 쓰는 설정에서 Include를 찾지 못하던 문제를 고쳤습니다.

### Added
- `Define NAME 값`과 `${NAME}` 치환. `Undefine`도 처리합니다.
- 시작 스크립트 변수: httpd.conf 근처의 `env.sh`(LENA, 이어서 `bin/customenv.sh`), `envvars`(Debian, Ubuntu), `bin/envvars`(Apache 빌드)를 자동으로 읽어 `${변수}`를 치환합니다. `${변수}`는 `Define`, 시작 스크립트, 실행한 셸의 환경 변수 순서로 찾습니다.
- `-env`, `--envfile` 옵션: 시작 스크립트 변수 파일을 직접 지정합니다.
- 끝까지 값을 찾지 못한 `${변수}`를 한 줄 경고로 알려줍니다.

### Changed
- 다른 서버에서 복사한 설정에서 `ServerRoot` 밖의 절대 경로(LENA의 `${INSTALL_PATH}/conf/extra/*.conf`, `ServerRoot`는 엔진 폴더)가 이 PC에 없으면 경로 뒷부분(`extra/*.conf`)으로 복사본 폴더에서 찾습니다. 이전에는 경고하고 건너뛰었습니다.

### Tested
- `tests/run-tests.sh` 통과(LENA 형식 샘플, `Define`, `-env`, 정의되지 않은 변수 검증 10건 추가)
- LENA 형식 샘플(`tests/data-lena`)은 Ubuntu 24.04 apache2와 mod_jk에서 `. env.sh` 뒤 `apache2 -t`로 확인
- 실제 Java 5(`tests/java5/verify.sh`) 통과

## v1.1.3 (2026-12-02)

다른 서버에서 복사해 온 설정을 분석할 때 Include된 파일을 찾지 못하던 문제를 고쳤습니다.

### Fixed
- `ServerRoot`(예: `/etc/httpd`)가 분석하는 PC에 없으면 상대 경로 `Include`를 찾지 못하던 문제. `IncludeOptional conf.d/*.conf`는 경고도 없이 통째로 빠졌습니다. 이제 복사본으로 보고 `--include-fallback` 없이도 httpd.conf 폴더와 그 상위 폴더에서 찾습니다.
- `Include /etc/httpd/conf.d/*.conf`처럼 원래 `ServerRoot` 아래를 가리키는 절대 경로를 복사본에서 찾지 못하던 문제. 그 경로에 파일이 없으면 `ServerRoot` 부분을 복사본 폴더로 바꿔 찾습니다(`--include-fallback`을 줘도 같습니다).
- `ServerRoot` 폴더가 분석하는 PC에 있으면 이전과 같이 그 폴더에서만 찾고, `--include-fallback`을 주면 복사본 폴더에서도 찾습니다. `ServerRoot` 밖의 절대 경로는 이전과 같이 경고합니다.

### Tested
- `tests/run-tests.sh` 통과(복사한 설정의 상대 경로, 절대 경로 Include 검증 3건 추가. 새 검증 중 2건은 v1.1.2에서 실패)
- 실제 Java 5(`tests/java5/verify.sh`) 통과
- RHEL 계열(`conf.modules.d`, `conf.d`)과 Debian 계열(`mods-enabled`, `sites-enabled`, `conf-enabled`) 구조를 복사한 샘플로 확인

## v1.1.2 (2026-11-30)

안정성과 Apache 호환성 수정.

### Changed
- `ServerRoot`가 없으면 상대 경로 `Include`를 httpd.conf 폴더에서 찾고, 없으면 그 상위 폴더에서도 찾습니다(`/etc/httpd/conf/httpd.conf` + `conf.d/` 배치 대응). `--include-fallback`도 같습니다.
- 와일드카드(`*`, `?`, `[...]`)가 `.`으로 시작하는 숨김 파일과 매칭되지 않습니다(Apache와 동일). `.*.conf`처럼 `.`으로 시작하는 패턴은 매칭됩니다.
- `-d` 디버그 로그와 서버 시작 메시지를 stderr로 출력합니다.

### Fixed
- 디렉터리 Include 안의 심볼릭 링크 순환으로 같은 파일이 수십 번 출력되던 문제 (경고 후 건너뜀)
- 포트 사용 중, 권한 없음, 잘못된 `-b` 주소에서 스택 트레이스로 죽던 문제 (메시지 출력 후 종료 코드 1)
- 줄 이음(`\`) 앞부분이 비어 있으면 지시자 이름이 공란으로 표시되던 문제

## v1.1.1 (2026-11-30)

Include 해석과 표시 정확도 개선. `Include` 탐색 경로와 값 표시 형식이 일부 달라집니다.

### Changed
- 상대 경로 `Include`는 `ServerRoot`가 명시되면 그 아래에서만 찾습니다(Apache와 동일). 이전의 설정 파일 폴더 대체 탐색은 `--include-fallback`으로 켭니다.
- 지시자 값은 따옴표를 포함한 원문 그대로 표시합니다.

### Fixed
- `LogFormat` 등 값 안의 `\"`가 사라지던 문제
- 부모 섹션이 바뀌어도 동일한 자식 섹션 열이 공란으로 표시되던 문제, 파일명 비교를 전체 경로 기준으로 변경
- `IncludeOptional .../[]` 같은 잘못된 와일드카드로 프로그램이 종료되던 문제 (경고 후 해당 Include만 건너뜀)

## v1.1.0 (2026-11-30)

Java 5 대응, 보안과 안정성 문제 수정을 위한 재작성. 기존과 동작이 달라지는 부분이 있습니다.

### Changed
- 서버 기본 바인딩: `0.0.0.0:80`에서 `127.0.0.1:8080`으로 (`-b`로 바인딩 주소 지정 가능)
- 진행 메시지와 경고를 stderr로 출력 (표는 stdout)
- `-t tomcat` 등 미지원 제품은 오류 종료(코드 2)
- 알 수 없는 옵션은 오류 종료(코드 2)
- Include된 파일 내용이 Include 위치(부모 섹션 아래)에 표시됨

### Added
- Java 5 실행 지원 (외부 의존성 없음)
- `-v/--version`, `-b/--bind` 옵션
- `Include`/`IncludeOptional`의 와일드카드와 디렉터리 지원, 순환 Include 차단
- 4단계 이상 중첩 출력

### Fixed
- HTML 출력 XSS (이스케이프, CSP 헤더)
- 없는 파일, 옵션 값 누락, 잘못된 포트에서의 크래시
- 줄 이음(`\`) 처리, 공백 없는 태그 이름이 잘리던 문제, 태그 대소문자

### Removed
- Jetty 8, servlet-api 의존성 (Java 6 이상 필요)
- 미사용 코드 (legacy 출력, tomcat 로더 등)
- `-twk`/`-twv`는 받기만 하고 무시 (폭 자동 계산)

## v1.0.0 (2016-08-04)

- 최초 배포본 (`acval.jar`). 소스는 디컴파일로 생성 (태그 `v1.0.0`).
- Java 6 이상, Jetty 8 내장.
