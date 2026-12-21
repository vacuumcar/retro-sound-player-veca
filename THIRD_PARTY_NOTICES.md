# THIRD_PARTY_NOTICES — 사용한 오픈소스 부품 고지

Retro Sound Player VECA는 아래 오픈소스 부품을 사용합니다.
각 부품의 저작권은 각 제작자에게 있으며, 라이선스 전문은
각 프로젝트 저장소와 배포 패키지에 포함된 라이선스 파일이
기준입니다. 이 문서는 어떤 부품이 어떤 라이선스로 들어
있는지 알리는 고지입니다.

## 프로그램에 포함되는 부품

| 부품 | 용도 | 라이선스 |
|---|---|---|
| Python | 실행 환경 | PSF License |
| Tcl/Tk (tkinter) | 창 화면 | Tcl/Tk License (BSD 계열) |
| NumPy | 오디오 배열 처리 | BSD 3-Clause |
| Numba | OPL 엔진 렌더링 가속 | BSD 2-Clause |
| llvmlite | Numba의 LLVM 바인딩 | BSD 2-Clause (LLVM 부분은 Apache-2.0 with LLVM exception) |
| sounddevice | 실시간 재생 | MIT |
| PortAudio | sounddevice의 오디오 입출력 | MIT 계열 (PortAudio License) |
| Pillow | 배경 사진 표시 | HPND (MIT-CMU) |
| miniaudio (Python) | MP3 디코딩 | MIT |
| miniaudio (C 라이브러리), dr_libs, stb_vorbis | MP3 등 디코딩 코어 | Public Domain 또는 MIT-0 (선택 가능) |

## 빌드에 사용하는 도구

| 도구 | 용도 | 라이선스 |
|---|---|---|
| PyInstaller | 스탠드얼론 exe 제작 | GPL-2.0-or-later + 배포 예외 조항 (만들어진 프로그램의 배포를 허용) |
| Inno Setup | 설치 파일 제작 | Inno Setup License (만들어진 설치 파일의 배포 허용) |

## 포팅·참조한 프로젝트

자세한 출처와 라이선스 전문은 함께 배포되는 `NOTICE.md`를
보세요.

- IyagiMusic.js — OPL2/OPL3 에뮬레이터와 AdLib 드라이버를
  포팅했습니다. MIT License, Copyright (c) curioustorvald.
  https://github.com/curioustorvald/IyagiMusic.js
- JMPlayer 포맷 분석 기록 — GYB(가요방) 형식 구조와 내장
  악기 표를 근거로 구현했습니다. 문서 CC BY 4.0,
  JJOME (jihodaya). https://github.com/jihodaya/jmplayer

## 그 밖의 안내

- 곡 파일은 포함되어 있지 않습니다. 재생하는 곡 파일의
  저작권은 각 권리자에게 있습니다.
- 기본 악기 뱅크(standard.bnk)와 배경 그림은 프로그램과
  함께 배포됩니다.
