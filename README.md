# Grafana SSRF (Improved Version)
This tool is based on @RandomRobbieBF 's original PoC

로직 개선 및 안정성을 높인 버전입니다.
이러한 시도를 함에 있어 길을 열어준 RTL(RedTeamLite)강의에 감사드립니다.
[ Choi, Groot, min님 감사합니다 RedRaccoon 만세! ]

## 수정 배경(Why this version?)
최근 Grafana(대략 7.x 후반 -> 8.x/9.x이후) 버전에서 Data Source API의 보안 및 무결성 검정이 강화됨에 따라, 구형 PoC가 작동하지 않는 문제가 발생하였습니다.
따라 아래 사항들을 수정하였습니다

    1. Optimistic Locking 대응
    - 문제: 최신 Grafana는 PUT 요청 시 반드시 현재 데이터 소스의 version값을 포함해야 하고, 버전이 맞지 않으면 409 Conflict 에러가 발생하며 업데이트가 거부됩니다
    - 해결: update_ssrf 함수 실행 전 get_version 함수를 통해 실시간으로 현재 버전을 조회하고, 이를 페이로드에 포함하여 동기화 문제를 해결하였습니다.

    2. 데이터 소스 중복 및 자동 재사용
    - 문제: 기존 코드는 데이터 소스를 항상 새로 생성한다고 가정하여, 이미 동일한 이름의 소스가 존재할 경우 에러와 함께 중단됩니다.
    - 해결: create_or_get_id 및 get_existing_id 로직을 추가해 이름 충돌(409) 발생 시 기존 데이터 소스의 ID를 자동으로 찾아내어 재사용하도록 개선했습니다.

    3. 조직(Org)컨텍스트 및 헤더 검증 강화
    - 문제: x-grafana-org-id 헤더가 일관되지 않거나 조직 설정이 맞지 않을 경우 id is invalid 에러가 발생합니다.
    - 해결: 모든 API 호출에서 일관된 ORG_ID와 헤더 정보를 유지하도록 구조화해 세션 및 조직 불일치 문제를 해결했습니다.

## Usage
```
python3 grafana-ssrf-v2.py -U admin -P admin -H http:/target-grafana:3000 -u http://169.254.169.254/latest/meta-data
```

## ⚖️ License & Credits
Original Author: @RandomRobbieBF

Special Thanks: Redraccoon[RTL]

License: 본 프로젝트는 원본과 동일한 GPL-3.0 License 하에 배포됩니다.
