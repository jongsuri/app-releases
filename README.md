# app-releases

지인 배포용 앱 업데이트 저장소. 코드는 비공개 저장소에 있고, 여기에는 배포 파일만 둡니다.

| 파일 | 쓰는 앱 | 앱이 읽는 주소 |
|---|---|---|
| `webtoon/update.json` | 웹툰뷰어 업데이트 확인 | `https://raw.githubusercontent.com/jongsuri/app-releases/main/webtoon/update.json` |
| `rtalarm/holidays.json` | RT알람 공휴일 | `https://raw.githubusercontent.com/jongsuri/app-releases/main/rtalarm/holidays.json` |

APK는 [Releases](https://github.com/jongsuri/app-releases/releases)에 태그 `webtoon-v<버전>`, `rtalarm-v<버전>`으로 올립니다.

## 새 버전 올리기 (웹툰뷰어 예)
1. 같은 서명 키로 서명한 APK를 `gh release create webtoon-v2.24 WebtoonViewer-2.24-24.apk -R jongsuri/app-releases` 로 올린다.
2. `webtoon/update.json`의 `latestVersion`, `latestBuild`, `apkUrl`, `sha256`을 고치고 `releases` 맨 앞에 변경 내역을 추가해 push.
