# 산업기사 낱말퍼즐 – 휴대폰 앱

위험물·가스·산업안전·에너지관리·대기환경·공조냉동 산업기사 필기 용어를 십자 낱말퍼즐로 공부하는 앱입니다.
같은 화면(`www/index.html`)을 두 가지 방법으로 휴대폰에 설치할 수 있습니다.

| 방법 | 대상 | 장점 | 광고 |
|---|---|---|---|
| ① 웹 앱(홈 화면에 추가) | 안드로이드·아이폰 모두 | 가장 쉽고, 스토어 심사 없음, 수정하면 바로 반영 | 예시 광고 화면 |
| ② 안드로이드 앱(APK) | 안드로이드 | 진짜 앱 아이콘·실행 화면, Play 스토어 출시 가능 | AdMob 보상형 광고(현재 테스트 광고) |

---

## 준비: GitHub에 올리기

1. GitHub에서 새 저장소(Repository)를 만듭니다. 예: `crossword-app`
2. 이 폴더 전체(`node_modules` 제외)를 저장소에 올립니다.
3. 저장소 **Settings → Pages → Build and deployment → Source** 를 **GitHub Actions** 로 바꿉니다.
4. 저장소에 올리거나 **Actions → 앱 빌드 → Run workflow** 를 누르면 자동으로 ①과 ②가 모두 만들어집니다.

## ① 웹 앱으로 설치 (가장 쉬움)

빌드가 끝나면 Actions 결과 화면에 웹 주소(`https://아이디.github.io/저장소이름/`)가 나옵니다.

- **안드로이드(크롬)**: 주소를 열고 메뉴(⋮) → **홈 화면에 추가** 또는 **앱 설치**
- **아이폰(사파리)**: 주소를 열고 공유 버튼 → **홈 화면에 추가**

홈 화면 아이콘으로 열면 주소창 없이 앱처럼 실행되고, 한 번 연 뒤에는 인터넷이 없어도 열립니다.
풀던 퍼즐과 최고 기록은 휴대폰에 저장됩니다.

## ② 안드로이드 APK 설치

1. **Actions → 앱 빌드** 에서 가장 최근 실행을 누릅니다.
2. 아래 **Artifacts** 의 `산업기사-낱말퍼즐-apk` 를 내려받아 압축을 풉니다.
3. `app-debug.apk` 를 휴대폰으로 옮겨 실행합니다. (처음이면 "출처를 알 수 없는 앱 설치"를 허용해야 합니다.)

> 이 APK는 **테스트용(디버그) 빌드**입니다. 친구에게 나눠 주거나 직접 쓰는 데는 문제없지만,
> Play 스토어에 올리려면 서명된 릴리스 빌드(AAB)가 필요합니다. 아래 "Play 스토어 출시"를 참고하세요.

### 내 컴퓨터에서 직접 빌드하기 (선택)

Android Studio와 Node.js 22를 설치한 뒤:

```
npm install
npm run sync
npm run open      # Android Studio가 열리면 ▶ 실행
```

## 광고 설정 (AdMob)

지금은 구글이 제공하는 **테스트 광고**가 나옵니다. 수익을 내려면:

1. [AdMob](https://admob.google.com) 에서 앱을 등록하고 **앱 ID** 와 **보상형 광고 단위 ID** 를 받습니다.
2. `android/app/src/main/AndroidManifest.xml` 의 `ca-app-pub-3940256099942544~3347511713` 을 내 **앱 ID** 로 바꿉니다.
3. `www/index.html` 맨 아래의 `rewardId` 를 내 **광고 단위 ID** 로, `testing: true` 를 `false` 로 바꿉니다.
4. 개발 중에는 반드시 테스트 광고로 확인하세요. 자기 광고를 직접 누르면 AdMob 계정이 정지될 수 있습니다.

광고를 끝까지 보면 힌트 1회가 충전되고, 중간에 닫거나 광고를 못 불러오면(인터넷 끊김 등) 충전되지 않거나 예시 광고 화면으로 대체됩니다.

## Play 스토어 출시

1. `capacitor.config.json` 의 `appId`(현재 `com.study.industrialcrossword`)를 내 것으로 바꿉니다. **출시 후에는 바꿀 수 없습니다.**
   바꾼 뒤 `android` 폴더를 지우고 `npx cap add android` 를 다시 실행해야 합니다. (아이콘·AdMob ID 설정도 다시 해야 합니다.)
2. Android Studio에서 **Build → Generate Signed App Bundle** 로 서명된 AAB를 만듭니다. 서명 키(.jks)는 잃어버리면 앱을 업데이트할 수 없으니 안전하게 보관하세요.
3. [Google Play Console](https://play.google.com/console) 에 개발자 등록(1회 등록비) 후 AAB를 올립니다.
   광고가 있는 앱은 스토어 등록정보에서 "광고 포함"을 표시하고, 개인정보처리방침 주소가 필요합니다.

## 아이폰 앱(App Store)

아이폰 앱으로 만들려면 Mac과 Xcode, Apple 개발자 계정(유료)이 필요합니다.
Mac에서 `npm install @capacitor/ios@8.6.2` → `npx cap add ios` → `npx cap open ios` 순서로 진행합니다.
그 전까지는 ① 웹 앱 방식으로 아이폰에서도 앱처럼 쓸 수 있습니다.

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `www/index.html` | 앱 화면 전체 (문제 데이터 포함) |
| `www/manifest.webmanifest`, `www/sw.js`, `www/icons/` | 웹 앱 설치·오프라인 실행용 파일 |
| `android/` | 안드로이드 프로젝트 (Capacitor) |
| `capacitor.config.json` | 앱 이름·패키지 ID 설정 |
| `.github/workflows/build.yml` | GitHub에서 APK와 웹 앱을 자동으로 만드는 설정 |

## 문제 수정

문제와 해설은 `www/index.html` 안의 각 종목 데이터에 `정답|분류|문제|해설|다른 정답` 형식으로 한 줄씩 들어 있습니다.
분류는 `m`, `f`, `l` 세 가지이며, 수정한 뒤 GitHub에 올리면 웹 앱은 자동으로 바뀌고 APK는 새로 만들어집니다.
법령 수치는 개정될 수 있으니 시험 전 최신 교재로 확인하세요.
