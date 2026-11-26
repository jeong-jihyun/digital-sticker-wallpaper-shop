# PRJ-0001 · 디지털 스티커·배경화면 묶음 준비 도구

## 산출물
- PRJ-0001_API-설계서_v1.0.docx
- PRJ-0001_UI-설계서_v1.0.docx
- PRJ-0001_기능정의서_v1.0.docx
- PRJ-0001_디자인-시스템_v1.0.docx
- PRJ-0001_모바일-컨셉-디자인-시안.html

## HTML 실행
HTML 파일을 Chrome/Edge/Safari에서 열면 하단 탭 이동, 스티커/배경화면 파일 선택, 기본 이미지 메타정보·파일명 점검, 미리보기, 규격 입력, 상품 준비 체크를 확인할 수 있습니다.

## 기존 CLI 실행
```bash
python -m pip install -r requirements.txt
python -m sticker_shop check --stickers ./stickers --wallpapers ./wallpapers
python -m sticker_shop build --stickers ./stickers --wallpapers ./wallpapers --out ./dist --name "봄 꽃 스티커" --theme 꽃
```

## 구현 경계
현재 저장소는 Python CLI입니다. HTML은 모바일 UI 프로토타입이며 실제 이미지 변환·PDF·ZIP 생성은 실행하지 않습니다. 모바일에서 실제 빌드하려면 API 설계서에 명시한 인증된 HTTPS API 및 작업 큐를 신규 구현해야 합니다. Etsy/아이디어스 등록·가격·결제는 범위 밖입니다. 해상도와 크기 설정은 config/specs.json의 예시값입니다. Goodnotes/실제 기기 표시 및 플랫폼 심사는 별도 확인이 필요합니다.
