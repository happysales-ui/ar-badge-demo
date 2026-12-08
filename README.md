# 해로·토로 AR 뱃지 (75mm 명찰 AR 데모)

해로·토로 사진을 폰 카메라로 비추면, 두 친구가 초록 배경 없이 사진 위에서 춤을 춥니다.
QR코드 대신 **뱃지 앞면 그림 자체를 인식표(image target)** 로 쓰는 방식이라, 75mm 명찰 디자인을 QR로 가리지 않아도 됩니다.

- 데모 주소: https://happysales-ui.github.io/ar-badge-demo/
- 초록 제거만 미리보기: https://happysales-ui.github.io/ar-badge-demo/?preview=1

## 쓰는 법

1. 폰 브라우저(사파리/크롬)로 위 주소를 엽니다. 카메라 권한은 **허용**.
2. `카메라 켜고 시작하기` 버튼을 누릅니다.
3. 준비된 해로·토로 사진(인쇄물 또는 화면)을 카메라로 비춥니다.
4. 사진이 인식되면 두 친구가 나타나 춤을 춥니다. 오른쪽 위 `소리 켜기` 버튼으로 음악을 켤 수 있습니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | AR 페이지 (MindAR 1.2.5 + A-Frame 1.5.0) |
| `targets.mind` | 사진에서 뽑은 인식 데이터 (MindAR Image Targets Compiler로 생성) |
| `video.mp4` | 크로마키(초록 배경) 댄스 영상 6초 · 1280×720 |
| `poster.png` | 공유 미리보기 이미지 |
| `target-photo.jpg` | 비출 사진 미리보기 (시작 화면용) |
| `vendor/` | A-Frame, MindAR 라이브러리 (CDN 없이 이 저장소에서 바로 로드) |

## 초록 배경 제거 방식

`index.html` 의 `ar-chroma-video` 컴포넌트가 영상을 실시간으로 처리합니다.

- 배경의 **아주 밝은 순수 초록**(#11F022 근처)만 지우고, 해로 머리 위 **잎의 진한 초록**은 남깁니다.
  초록의 과잉도(`g - (r+b)/2`)와 밝기(`g`)를 함께 보기 때문에 잎(밝기 ≈0.66)은 지워지지 않습니다.
- 실루엣 바깥에 남는 초록 테두리는 이웃 8픽셀 검사로 함께 지우고, 반투명 가장자리의 초록 번짐은 디스필로 눌러 줍니다.
- 튜닝 값은 컴포넌트 uniform(`uEdgeMin/uEdgeMax/uBrightMin/uBrightMax`)에서 조절할 수 있습니다.

## 다른 뱃지로 바꿀 때

1. 새 사진을 [MindAR Image Targets Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile)에 올려 `targets.mind` 를 다시 받습니다.
2. 새 영상(초록 배경, 16:9 권장)을 `video.mp4` 로 올립니다.
3. 영상 비율이 16:9가 아니면 `index.html` 의 `height` 값(0.5625 = 9/16)만 바꿔 주세요.

월 이용료 없이 GitHub Pages로 계속 무료로 운영됩니다.
