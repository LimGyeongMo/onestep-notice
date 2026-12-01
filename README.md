# onestep 공지 설정

Android와 iOS의 배포 버전, 업데이트 링크, 공통 점검 상태를 [notice.json](notice.json)에서 관리한다. 앱은 시작하거나 다시 활성화될 때 이 파일을 읽는다. [앱이 읽는 Raw JSON](https://raw.githubusercontent.com/LimGyeongMo/onestep-notice/main/notice.json)

개발 앱은 같은 형식의 [notice.development.json](notice.development.json)을 읽는다. 운영 공지는 `notice.json`만 수정한다. [개발 앱이 읽는 Raw JSON](https://raw.githubusercontent.com/LimGyeongMo/onestep-notice/main/notice.development.json)

## 현재 설정

```json
{
  "android": {
    "latestVersion": "0.0.1",
    "updateUrl": null
  },
  "ios": {
    "latestVersion": "0.0.1",
    "updateUrl": null
  },
  "maintenance": {
    "enabled": false,
    "message": "서비스 점검 중입니다."
  }
}
```

- **새 버전 배포** · 해당 플랫폼의 `latestVersion`을 실제 배포 버전으로 바꾸고, `updateUrl`에 배포 페이지의 HTTPS 링크를 입력한다. 앱 버전보다 배포 버전이 높고 링크가 있을 때 **더보기 → 업데이트**가 표시된다. 버전 표기는 `0.0.1`처럼 숫자 세 부분으로 구성한다.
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
