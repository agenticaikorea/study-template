# 스터디 저장소를 처음 만들 때 할 일

템플릿으로 저장소를 만들고 내용을 채우는 동안만 사용하는 문서입니다. 리더가 내용을 모두 채우면 지웁니다. 그 뒤에 운영진이 할
일(3번)은 템플릿 저장소에 있는 이 문서에서 볼 수 있습니다.

## 1. 운영진: 저장소와 채널 만들기

디스코드 `#스터디-제안` 포럼에 올라온 제안을 확인한 뒤 진행합니다. 사이트의
[프로젝트 탭](https://agenticaikorea.org/projects/)에 맞는 분야가 없으면 그 분야를 먼저 추가합니다.

1. [study-template](https://github.com/agenticaikorea/study-template)에서 **Use this template** > **Create a new repository**를
   누릅니다.
2. Owner를 `agenticaikorea`로 선택하고 이름을 `study-<주제>-<지역>` 형식으로 적은 뒤 Public으로 만듭니다(예:
   `study-agent-gateway-seoul`). 지역은 `seoul`과 `busan`이고 온라인으로만 여는 스터디에는 `online`을 붙입니다. 기수는 이름에 넣지
   않습니다.
3. 저장소 설명에 주제와 기수를 적고 Topics에 `agenticaikorea-study`와 기수(예: `cohort-1`)를 넣습니다.
4. `main` 브랜치에 강제 push와 삭제를 막는 규칙을 만듭니다.
5. 처음 리더를 하는 분이면 [운영진과 리더 명단](https://github.com/agenticaikorea/community/blob/main/organizers.md)에 PR로 추가합니다.
   병합한 뒤 GitHub 조직에 초대하면서 `leads` 팀에 넣고 디스코드에서 `리더` 역할을 줍니다.
6. `leads` 팀에 이 저장소의 Write 권한을 주고 리더가 조직 초대를 수락했는지 확인합니다.
7. 저장소와 같은 이름의 디스코드 채널을 만들고 PR과 이슈 알림을 연결합니다.
   - 디스코드 채널 설정에서 웹후크를 만들고 주소를 복사합니다.
   - 저장소의 **Settings** > **Webhooks** > **Add webhook**에서 Payload URL에 그 주소를 붙여 넣고 끝에 `/github`를 적습니다.
   - Content type은 `application/json`으로 선택합니다. 이벤트는 **Let me select individual events**에서 Issues와 Pull requests만
     선택합니다.
   - 웹후크 주소를 아는 사람은 누구나 그 채널에 글을 올릴 수 있습니다. 공개된 곳에 적지 않습니다.

템플릿에서는 파일만 복사됩니다. 설명, Topics, 브랜치 규칙, 팀 권한 그리고 웹후크는 저장소마다 새로 설정해야 합니다.

## 2. 리더: 내용 채우기

파일을 복사해서 새로 만드는 방법은 [CONTRIBUTING.md](CONTRIBUTING.md)의 "주차 기록 올리기"와 같습니다. 이미 있는 파일은 열어서 연필
모양 버튼(Edit this file)으로 수정합니다. 처음 채울 때는 PR을 열지 않고 `main`에 바로 저장해도 됩니다.

1. [templates/cohort.md](templates/cohort.md)의 내용을 복사해서 `cohort-1/README.md`를 만듭니다. 기수 번호는 Agentic AI Korea 전체의
   기수입니다. 2기에 처음 여는 스터디는 `cohort-2`로 만듭니다.
2. README.md와 새로 만든 기수 문서에서 `예:`로 시작하는 내용을 모두 바꿉니다. 스터디를 제안할 때 적은 분야, 주제, 지역, 기간, 정원, 모임
   요일 그리고 결과물을 옮기면 됩니다. 대상, 교재, 진행 방식은 모집 글을 읽는 분이 참여할지 정할 때 필요하므로 모집하기 전에
   채웁니다. 정하지 않은 칸은 "8주, 시작일 미정"처럼 적습니다. 일정 표의 기록, 참여 인원, 참여자, 결과, 회고는 예시를 지우고 비워
   둡니다. README.md의 기수 표에 있는 링크 예시는 앞뒤의 백틱(`` ` ``)까지 지워야 링크로 보입니다.
3. 운영진에게 모두 채웠다고 알려 줍니다. 신청받는 방법과 마감일도 함께 알려 줍니다.
4. README.md 맨 위의 안내 문단을 지웁니다. 이 파일도 열어서 오른쪽 위 메뉴의 **Delete file**로 지웁니다. 스터디를 시작한 뒤에 할
   일은 [CONTRIBUTING.md](CONTRIBUTING.md)의 "리더가 할 일"에 있습니다.

`templates` 폴더는 지우지 않습니다. 주차 기록과 다음 기수 문서를 만들 때 계속 사용합니다. 스터디에 맞게 양식을 바꾸셔도 됩니다.

스터디를 처음 이끄는 분은 운영진이 공동 리더로 함께할 수 있습니다.

## 3. 운영진: 모집 알리기

디스코드 `#스터디-안내`와 사이트의 [스터디 탭](https://agenticaikorea.org/study/)에 모집을 알립니다. 스터디가 시작되면 스터디 탭에
저장소를 연결합니다. 모집이 되지 않아 기록 없이 끝난 스터디의 저장소와 채널은 지웁니다.
