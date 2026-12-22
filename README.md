# onestep 공지 설정

Android와 iOS의 배포 버전, 업데이트 링크, 공통 점검 상태를 [notice.json](notice.json)에서 관리한다. 앱은 시작하거나 다시 활성화될 때 이 파일을 읽는다. [앱이 읽는 Raw JSON](https://raw.githubusercontent.com/LimGyeongMo/onestep-notice/main/notice.json)

개발 앱은 같은 형식의 [notice.development.json](notice.development.json)을 읽는다. 운영 공지는 `notice.json`만 수정한다. [개발 앱이 읽는 Raw JSON](https://raw.githubusercontent.com/LimGyeongMo/onestep-notice/main/notice.development.json)

## 개발 공지 예시

```json
{
  "android": {
    "latestVersion": "0.0.1",
    "minimumVersion": "0.0.1",
    "recommendedVersion": "0.0.1",
    "updateUrl": null
  },
  "ios": {
    "latestVersion": "0.0.1",
    "minimumVersion": "0.0.1",
    "recommendedVersion": "0.0.1",
    "updateUrl": null
  },
  "maintenance": {
    "enabled": false,
    "message": "서비스 점검 중입니다."
  }
}
```

## 업데이트 기준

| 플랫폼별 필드 | 의미 |
| --- | --- |
| `minimumVersion` | 설치 버전이 이 값보다 낮으면 시작 화면에서 업데이트가 필요하다. 생략하거나 형식이 잘못되면 강제 안내가 없다. |
| `recommendedVersion` | 설치 버전이 최소 버전 이상이고 이 값보다 낮으면 시작 화면과 더보기에 업데이트를 안내한다. 생략하거나 형식이 잘못되면 `latestVersion`을 사용한다. |
| `latestVersion` | 1.0.3 이하 앱에서 설치 버전보다 높으면 시작 화면을 막는 필드다. 운영할 때 `minimumVersion`과 같은 값으로 유지한다. |
| `updateUrl` | 해당 플랫폼의 스토어 페이지 HTTPS 주소다. 링크가 없으면 새 앱의 업데이트 안내를 건너뛴다. |

설치 버전이 권장 버전 이상이면 안내하지 않는다. 권장 안내에서 **나중에**를 선택하면 같은 기기에서 3일간 시작 안내를 숨긴다. 권장 버전이 올라가면 3일 안에도 새 안내가 표시된다. 점검 안내가 켜져 있으면 업데이트 안내보다 먼저 표시한다.

1. 해당 플랫폼 스토어에서 대상 버전을 실제로 설치할 수 있고 HTTPS 링크가 올바른 페이지로 열리는지 확인한다.
2. 해당 플랫폼의 `updateUrl`과 `recommendedVersion`을 설정한다. 버전은 `1.0.4`처럼 숫자 세 부분으로 적는다.
3. 이전 버전을 더 이상 지원하지 않기로 했을 때 `minimumVersion`과 `latestVersion`을 함께 올린다. 스토어에 실제로 올라간 버전까지만 설정한다.
4. Raw JSON을 확인하고 앱을 다시 실행해 설치 버전에 맞는 안내가 표시되는지 확인한다.

## 점검

- **점검 시작** · `maintenance.enabled`를 `true`로 바꾸고 사용자에게 보여줄 문구를 `message`에 입력한다. 점검 중 앱에서 **다시 확인**할 수 있다.
- **점검 종료** · `maintenance.enabled`를 `false`로 되돌린다. 앱이 최신 JSON을 읽으면 점검 안내가 닫힌다.

## 반영 방법

GitHub에서 [notice.json](https://github.com/LimGyeongMo/onestep-notice/blob/main/notice.json)을 수정하고 `main`에 커밋하거나, 로컬에서 아래 명령으로 푸시한다.

```powershell
git add notice.json
git commit -m "chore: update onestep notice"
git push origin main
```

푸시한 뒤 Raw JSON을 열어 값이 바뀌었는지 확인하고, 앱을 다시 열거나 점검 화면의 **다시 확인**을 누른다. GitHub Raw를 직접 읽으므로 별도의 Pages 배포나 Actions 설정은 필요 없다. [Raw JSON 확인](https://raw.githubusercontent.com/LimGyeongMo/onestep-notice/main/notice.json)

이 저장소의 내용은 공개된다. 공지에 표시할 버전, 링크, 점검 문구만 저장한다.
