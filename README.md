# Togl — 스트레스 없는 macOS 한영전환

캡스락 키로 한영전환하고, 지금 입력 언어를 화면에 보여 주는 macOS 메뉴바 앱입니다. 원격 접속(Parsec, RustDesk 등)에서도 마우스와 단축키로 전환할 수 있습니다. 무료입니다.

소개 페이지: https://42solutions-kr.github.io/togl/

## 내려받기

**[Togl.dmg 내려받기 (최신 판)](https://github.com/42solutions-kr/togl/releases/latest/download/Togl.dmg)** · [모든 판 보기](https://github.com/42solutions-kr/togl/releases)

## 설치

1. 내려받은 `Togl.dmg`를 엽니다.
2. `Togl`을 응용 프로그램(Applications) 폴더로 옮깁니다.
3. 응용 프로그램 폴더에서 Togl을 실행합니다. 메뉴바에 Togl 아이콘이 생기면 준비가 끝난 것입니다.
4. 처음 실행할 때 캡스락을 한/영 전환 전용키로 쓸지, 로그인할 때 자동으로 열지 한 번씩 묻습니다. 나중에 메뉴에서 언제든 바꿀 수 있습니다.

## 요구 사항

- macOS 26 이상에서 확인했습니다. 더 낮은 판에서도 설치는 되지만 확인하지 못했습니다.
- 시스템 권한을 요구하지 않습니다. 캡스락이 켜진 상태에서 전환하면 macOS가 「입력 모니터링」을 물을 수 있는데, 허용하지 않아도 전환은 그대로 됩니다.

## 서명과 공증

Developer ID로 서명했고, 앱과 DMG 모두 Apple 공증을 받아 티켓을 붙였습니다. 받은 파일은 이렇게 확인할 수 있습니다.

```
spctl -a -t open --context context:primary-signature -vv Togl.dmg   # accepted · source=Notarized Developer ID
```

## 업데이트

메뉴의 「업데이트 확인…」을 누를 때만 새 판이 있는지 확인합니다. 기기 정보는 보내지 않습니다.

## 문의·제보

이 저장소의 [Issues](https://github.com/42solutions-kr/togl/issues)에 남겨 주십시오.

이 저장소에는 소개 페이지와 배포 파일만 있습니다. 앱 소스는 공개하지 않습니다.
