# Retro Sound Player - VECA

DOS 시절 옥소리 / 하늘소 IMPLAY, OCPLAY, 가요방으로 듣던
레트로 음악 파일과 노래방 가사를 현대 PC에서 다시 재생하는
플레이어입니다.

Program By Vacuumcar & Muse

![VECA 메인 화면](docs/screenshot-main.png)

![노래방 악보 화면](docs/screenshot-sheet.png)

## 재생할 수 있는 파일

| 형식 | 설명 |
|---|---|
| IMS + ISS | 이야기 IMS 음악 + 노래방 싱크 가사 |
| OKM | 옥소리 노래방 파일 (내장 반주·가사) |
| GYB | 옥소리 가요방 파일 (내장 악기·가사) |
| OKP | 옥피리 2.0 악보 파일 |
| ROL | AdLib Visual Composer |
| SOP | sopepos Note (OPL3) |
| MIDI | `.mid` / `.midi` / `.kar`, BNK·SF2·SBK 뱅크 선택 가능 |
| MOD / S3M | 트래커 파일 (AdLib 악기 S3M 포함) |
| MP3 | 내장 가사(SYLT/USLT), `.lrc`, LRCLIB 싱크 가사 자동 불러오기 |

## 주요 기능

- OPL2/OPL3 칩 에뮬레이터로 원본 애드립 소리 재현 (IMPLAY 스테레오)
- 노래방 전체 화면: 사용자 사진 / 자연 배경 / 추상 배경 /
  시각화 / 악보 / 재킷 그림, 부른 글자부터 켜지는 싱크 가사,
  다음 줄 미리보기
- 멜로디 악보 표시: 조표·박자표·코드명, 방향키 ↑/↓로 악보
  트랙 변경
- Winamp풍 레이아웃, 플레이리스트, 10밴드 이퀄라이저
- 템포·조옮김, 악기 탐험(뱅크 악기 검색·시청), WAV 내보내기
- 파일명 변경·곡정보 변경 (동반 가사/뱅크 파일 함께 처리)
- 새 버전이 나오면 시작할 때 알려주는 업데이트 확인
  (하루 1회, 끌 수 있음)

## 다운로드 (Windows)

[Releases](https://github.com/vacuumcar/retro-sound-player-veca/releases)
페이지에서 받으세요. 파이썬 설치는 필요 없습니다. 기본 악기
뱅크(standard.bnk)와 노래방 배경 그림이 안에 들어 있습니다.

- **설치 파일** `RetroSoundPlayer-VECA-Setup-<버전>.exe` —
  설치와 함께 레트로 음악 파일 연결(.ims .okm .okp .rol .gyb
  .sop .mod .s3m)을 등록합니다. MIDI/MP3 연결은 설치할 때
  선택할 수 있습니다.
- **스탠드얼론** `Retro Sound Player VECA <버전>.exe` —
  설치 없이 더블클릭으로 바로 실행합니다.

> 처음 실행할 때 Windows SmartScreen 경고가 뜰 수 있습니다.
> 코드 서명이 없는 개인 제작 프로그램이라서 그렇습니다.
> "추가 정보 → 실행"을 누르면 됩니다.

## 후원

이 프로그램은 무료입니다. 마음에 드셨다면 커피 한 잔으로
응원해 주세요.

[☕ Buy Me a Coffee](https://buymeacoffee.com/vacuumcar)

## 사용 조건 (프리웨어)

- 개인·단체 모두 무료로 사용할 수 있습니다.
- 재배포는 원본 파일 그대로만 허용합니다. 수정한 버전의
  배포와 상업적 판매는 금지합니다.
- 이 프로그램은 "있는 그대로" 제공되며, 사용으로 생긴
  문제에 대해 제작자는 보증하거나 책임지지 않습니다.
- 소스 코드는 공개하지 않습니다. 사용한 오픈소스 부품의
  출처와 라이선스는 설치 폴더의 `THIRD_PARTY_NOTICES.md`와
  `NOTICE.md`를 보세요.

## 참고

- 곡 파일은 포함되어 있지 않습니다. 가지고 있는 IMS/OKM 등
  파일을 열어서 재생하세요. 재생하는 곡의 저작권은 각
  권리자에게 있습니다.
- IMS 곡과 같은 이름의 `.bnk` 뱅크가 있으면 그 뱅크를 쓰고,
  없으면 기본 standard.bnk를 씁니다.
- OPL 에뮬레이터는 IyagiMusic.js(MIT)의 코드를 포팅했습니다.
