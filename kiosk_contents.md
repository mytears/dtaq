# 키오스크 JSON 백엔드 연동 안내

키오스크는 화면을 열 때 `data/kiosk_contents.json`을 읽습니다. 백엔드에서 이 경로로 UTF-8 JSON 객체를 내려주면 됩니다. 대기 시간 키는 `idelTime`이고, 무기 목록은 최상위 `weapons_list` 배열입니다.

| 키 | 형태 | 어디에 쓰나요? |
| --- | --- | --- |
| `welcome` | 객체 | 방문객 환영 화면 예약 목록(`welcome_list`) |
| `standby` | 객체 | 대기 화면의 배경과 문구, 대기 시간 |
| `dept` | 배열 | 조직도, 부서 선택 목록, 상위 부서 검색 |
| `employees_list` | 배열 | 직원 검색과 상세 화면 |
| `weapons_list` | 배열 | 무기체계 검색과 상세 화면 |

## 파일 경로

대기 화면, 환영 화면, 직원 사진, 무기체계 사진은 JSON에 지정된 경로로 불러옵니다. 키오스크 `index.html` 기준 상대 경로(`uploads/대기 화면.png`), 사이트 루트 기준 경로(`/media/k9.png`), 전체 URL을 사용할 수 있습니다. 파일 주소는 키오스크 브라우저에서 접근 가능해야 합니다.

## `welcome` · 방문객 환영 화면

예약 한 건을 `welcome.welcome_list` 배열에 객체 하나로 넣습니다. 키오스크는 현지 날짜와 시각을 1초마다 확인해 대기 화면에 환영 화면을 자동으로 표시합니다. 날짜는 `sday`와 `eday`를 모두 포함하며, 해당 기간에는 매일 같은 시간대가 적용됩니다.

시간은 `HHMM` 문자열로 입력합니다. `stime`이 `"0900"`이고 `etime`이 `"1010"`이면 09:00:00부터 10:10:59까지 표시합니다. 기존 `HHMMSS` 값은 앞 네 자리만 사용합니다.

앞 예약의 `etime`과 다음 예약의 `stime`이 모두 `"1010"`이면 앞 예약을 10:10:59까지 표시하고, 다음 예약이 유효하면 10:11:00부터 표시합니다. 그 밖의 중복 예약은 배열에서 먼저 나오는 항목을 표시합니다. 해당하는 예약이 없으면 일반 시작 버튼을 표시합니다.

| 키 | 형태 | 의미 |
| --- | --- | --- |
| `type` | 문자열 | 전경 미디어 종류. `IMG`는 이미지, `MOV`는 동영상 |
| `file_path` | 문자열 | 배경 위에 표시할 미디어 경로. 예시 `uploads/welcome.mp4`. 빈 문자열이면 배경만 표시합니다. |
| `bg_type` | 문자열 | 배경 미디어 종류. `IMG`는 이미지, `MOV`는 동영상 |
| `bg_path` | 문자열 | 화면을 채울 배경 경로. 예시 `images/portrait/welcome-1.webp`, `uploads/welcome-bg.mp4`. 기존 예약의 `background`도 사용할 수 있습니다. |
| `visitor` | 문자열 | 전경 미디어가 없을 때 웰컴 화면에 표시할 방문단 이름 |
| `schedule` | 문자열 | 방문단 이름과 함께 오른쪽 아래에 표시할 일정 문구 |
| `sday` | 문자열 | 시작 날짜(`YYYYMMDD`) |
| `eday` | 문자열 | 종료 날짜(`YYYYMMDD`) |
| `stime` | 문자열 | 시작 시각(`HHMM`, 24시간제) |
| `etime` | 문자열 | 종료 시각(`HHMM`, 24시간제). 해당 분의 59초까지 포함합니다. |

전경은 원본 비율을 유지하며 화면 안에 맞춥니다. 전경과 배경이 모두 `MOV`이면 두 동영상을 동시에 재생합니다.
XD 세로형 웰컴 배경은 `images/portrait/welcome-1.webp`와 `images/portrait/welcome-2.webp`를 사용할 수 있습니다.

## `standby` · 대기 화면

| 키 | 형태 | 의미 |
| --- | --- | --- |
| `type` | 문자열 | `IMG`는 이미지, `MOV`는 동영상 |
| `file_path` | 문자열 | 배경 미디어 경로. 예시 `images/portrait/standby.webp`, `uploads/standby.mp4`. 기존 `background`도 사용할 수 있습니다. |
| `title` | 문자열 | 시작 버튼의 큰 문구 |
| `subtitle` | 문자열 | 시작 버튼의 작은 문구 |
| `idelTime` | 양수 | 마지막 조작 후 대기 화면으로 돌아갈 때까지의 시간(초). 기본값은 `180`입니다. |

`type`이나 `bg_type`을 생략하면 해당 미디어를 이미지로 표시합니다. `MOV`는 해당 화면이 보이는 동안 음소거 상태로 자동 재생되고 무한 반복됩니다. 대기 화면의 시작 버튼은 2초 주기로 깜빡입니다.

## `dept` · 조직도와 부서 선택

부서마다 `name`(화면에 표시할 부서명)과 `deptCode`(고유한 부서 코드 문자열)를 넣습니다. 하위 부서가 있으면 `children` 배열 안에 같은 형식으로 넣습니다. 배열에 적은 순서대로 조직도와 드롭다운에 표시되며, 상위 부서를 선택하면 그 아래 모든 단계의 부서가 검색 범위에 들어갑니다.

직원의 `employees_list[].deptCode`는 조직도의 소속 부서 코드와 같아야 합니다. 부서 이름이 바뀌면 조직도의 `name`만 바꾸고 코드는 유지해 주세요. 예를 들어 `고정익팀`의 이름을 바꿔도 코드가 `QLT_AIR_FW`면 해당 직원이 새 부서명으로 표시되고 검색됩니다. 코드로 찾을 수 없는 기존 직원 데이터는 `dept`의 이름으로 연결합니다.

직원 데이터에서 확인할 수 없었던 `감사`와 상위 부서 15곳에는 현재 파일에서 사용할 코드를 지정했습니다. 백엔드에 공식 코드가 있으면 조직도와 해당 직원의 코드를 함께 맞춰 주세요. `ALL`은 화면의 전체부서 선택에 사용합니다.

## `employees_list` · 직원 목록

직원 한 명을 객체 하나로 넣습니다.

| 키 | 형태 | 의미 |
| --- | --- | --- |
| `id` | 문자열 | 직원마다 고유한 사번. 앞자리 `0`이 있을 수 있으므로 문자열로 전달합니다. |
| `name` | 문자열 | 직원 이름 |
| `dept` | 문자열 | 직원 데이터의 현재 근무 부서명. 조직도에서 이름을 찾을 수 없을 때 표시합니다. |
| `deptCode` | 문자열 | 현재 근무 부서의 코드. 조직도에 있는 같은 코드의 부서와 연결됩니다. |
| `pos` | 문자열 | 현재 직책 또는 직급 |
| `email` | 문자열 | 업무 이메일 |
| `phone` | 문자열 | 업무 전화번호 |
| `photo` | 문자열 | 프로필 사진 경로. 예시 `uploads/staff/employee.png` |
| `duties` | 문자열 배열 | 담당 업무 목록. 첫 항목을 직원 상세 화면과 LED 화면에 표시합니다. |
| `history` | 객체 배열 | 상세 화면에 입력 순서대로 표시할 근무이력 |

`history` 항목에는 `date`(근무 기간 문구), `dept`(당시 부서), `pos`(당시 직책)를 문자열로 넣습니다. `history`가 비어 있으면 근무이력 영역은 공백으로 표시합니다.

직원 검색어는 이름, 사번, 현재 부서명, 현재 직책, 이메일, 담당 업무를 대상으로 합니다. 초성만 입력하면 직원 이름에서 검색합니다. 예를 들어 `ㄱㅈㅎ`으로 김진호를 찾을 수 있습니다. 부서 필터에는 현재 부서 코드를 사용합니다.

## `weapons_list` · 무기체계 목록

키오스크는 `weapons_list` 배열에서 무기체계 목록을 읽고 `name`으로 검색합니다. 무기체계명의 초성도 검색할 수 있습니다. 예를 들어 `ㅈㅈㅍ`으로 K9A1 자주포를 찾을 수 있습니다.

| 키 | 형태 | 의미 |
| --- | --- | --- |
| `id` | 문자열 | 무기체계마다 고유한 ID |
| `name` | 문자열 | 무기체계 이름 |
| `branch` | 문자열 | 장비 상세 화면에 그대로 표시할 군 구분 문자열입니다. |
| `image` | 문자열 | 무기 사진 경로. 예시 `uploads/weapons/k9.png`. 사진이 없으면 빈 문자열을 사용합니다. |
| `development` | 문자열 | 개발형태 |
| `manufacturer` | 문자열 | 제조업체 |
| `period` | 문자열 | 사업기간 또는 양산 시기 |
| `performance` | 문자열 배열 | 주요 성능. 성능 정보가 없으면 `[]`를 전달합니다. |
| `description` | 문자열 | 기타 설명 |

각 무기 항목에는 문자열 `id`, 문자열 `name`, 배열 `performance`가 필요합니다.

## 전체 JSON 예시

```json
{
  "welcome": {
    "welcome_list": [
      {
        "type": "IMG",
        "file_path": "",
        "bg_type": "IMG",
        "bg_path": "images/portrait/welcome-1.webp",
        "sday": "20261110",
        "eday": "20261110",
        "stime": "0900",
        "etime": "0959"
      }
    ]
  },
  "standby": {
    "type": "IMG",
    "file_path": "images/portrait/standby.webp",
    "title": "화면을 터치해주세요",
    "subtitle": "TOUCH TO START",
    "idelTime": 180
  },
  "dept": [
    {
      "name": "품질연구본부",
      "deptCode": "QLT",
      "children": [
        {
          "name": "항공센터",
          "deptCode": "QLT_AIR",
          "children": [{ "name": "고정익팀", "deptCode": "QLT_AIR_FW" }]
        }
      ]
    }
  ],
  "employees_list": [
    {
      "id": "000001",
      "name": "홍길동",
      "dept": "고정익팀",
      "deptCode": "QLT_AIR_FW",
      "pos": "연구원",
      "email": "employee@example.com",
      "phone": "000-0000-0000",
      "photo": "uploads/staff/employee.png",
      "duties": ["항공기 품질 점검"],
      "history": [
        { "date": "2023.01 ~ 2024.12", "dept": "품질기획실", "pos": "연구원" }
      ]
    }
  ],
  "weapons_list": [
    {
      "id": "weapon-01",
      "name": "예시 무기체계",
      "branch": "army",
      "image": "",
      "development": "국내 개발",
      "manufacturer": "예시 제조사",
      "period": "2024~2026",
      "performance": ["성능 항목 1", "성능 항목 2"],
      "description": "기타 설명"
    }
  ]
}
```

## AI 검색 UDP 설정

AI 검색 버튼은 `dtaq_player.exe` 옆 `config.ini`의 `[PLAYER]` 섹션에 있는 `targetUrl`을 사용해 `MSG|AI|웹주소`를 UDP로 전송합니다. 설정을 변경한 뒤에는 플레이어를 다시 실행하세요. `htdocs/config.ini`는 이 설정에 사용하지 않습니다.

```ini
[PLAYER]
targetUrl=https://dtaq.re.kr/ko/index.jsp
```

플레이어는 `window.DTAQ_PLAYER_SETTINGS.targetUrl`로 주소를 전달합니다. 웹 화면은 `SetUDPMsg('SEND|MSG|AI|' + targetUrl)`을 호출하며, 실제 UDP 데이터에서는 `SEND|`가 제거됩니다. AI 검색 화면에서 뒤로가기 버튼을 누르면 `SetUDPMsg('SEND|MSG|AI|BACK')`을 호출해 `MSG|AI|BACK`을 UDP로 전송하며, 처음으로 버튼을 누르면 첫 화면으로 이동합니다.
