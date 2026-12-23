# 스내처 (PS1) 한국어 패치

한국어 | [English](README.en.md)

일본판 PlayStation 『스내처』(SLPS-00154)의 한국어 팬 패치입니다.

## pepa 의 도구와 감사

이 패치는 pepa 의 Snatcher 영문 패치 저장소 [snatcher-translated](https://github.com/pepasjc/snatcher-translated) 의
도구로 만들었습니다(MIT 라이선스, [LICENSES/LICENSE-pepa-MIT.txt](LICENSES/LICENSE-pepa-MIT.txt)).
디스크를 다시 짜고, 음성에 자막을 붙이고, 게임 엔진을 고치는 그 도구가 없었다면 이 한국어 패치는 나올 수 없었습니다.
pepa 에게 깊이 감사드립니다.

## 글꼴과 음성

- 글꼴: 림굴모노12 (한글), 마루미냐 12 (영문·숫자), MGalmuri15 (붉은 경고문)
- 더빙판의 한국어 음성: 일레븐랩스(ElevenLabs) 무료 플랜으로 만든 음성

## 한국어 패치에서 달라진 점

- 한글은 전각, 영문·빈칸·기타 구두점은 반각으로 표시합니다.
- 음성 대사의 자막은 pepa 의 패치와 달리 대사창 없이 나옵니다.
- 3줄짜리 대사의 세로 위치를 조정했습니다.
- 글자를 읽기 쉽도록 테두리를 넣었습니다.
- 몇몇 화자(Speaker) 정보가 잘못된 것을 고쳤습니다.
- 원래 얼굴이 나오지 않던 몇몇 장면(다이너마이트 메탈 포함)에서 얼굴이 나옵니다.
- 엔딩 자막의 위치를 바꿨습니다.
- 일부 장면을 한국어로 더빙한 판을 고를 수 있습니다(더빙판: 프롤로그·에필로그).
- pepa 의 패치와 달리 무검열(uncensored) 판만 있습니다.
- 리사 그림은 PC엔진판 그림을 썼습니다.
- 이름과 암호를 입력하는 곳(가우디 인물 검색, 나폴레옹 암호, 병원 이름, 차트 암호)은 일본어 원판의 가나 입력처럼 한글로 입력합니다. 자판은 휴대폰의 천지인 방식입니다. 모음은 ㅣ ㆍ ㅡ 를 이어 눌러 만들고, 자음 키는 거듭 누르면 ㄱ→ㅋ→ㄲ 처럼 바뀝니다. 같은 키의 자음을 이어 칠 때는 → 를 한 번 눌러 끊습니다. 가우디에서 칠 이름은 [docs/가우디_키워드.md](docs/가우디_키워드.md) 에 있습니다.

## 화면

| 가우디 인물 검색 | 나폴레옹 암호 |
|---|---|
| ![가우디 인물 검색의 천지인 자판](docs/images/gaudi_keyboard.png) | ![나폴레옹 암호 입력](docs/images/napoleon_keyboard.png) |

<div align="center">

https://github.com/user-attachments/assets/6f0baa0c-6130-4970-848c-d23b69ba46b3

</div>

## 알려진 문제

- 이름과 암호를 입력할 때, 게임 글꼴에 없는 음절은 한 글자로 모이지 않고 자모가 따로 찍힙니다(예: "밴"을 치면 "배ㄴ"). 게임 글꼴 칸이 모자라 번역 대사와 정답에 쓰인 음절(약 1,260자)만 넣었기 때문입니다. 정답과 가우디 키워드는 모두 제대로 입력됩니다.

## 패치 방법

필요한 것: 일본판 `Snatcher (Japan).bin` (redump 판 BIN/CUE). 해시는 [docs/해시.md](docs/해시.md) 에 있습니다.

1. [Releases](../../releases) 에서 최신 `Snatcher-PS1-Korean-vXXX.zip` 을 받아 풉니다.
2. 그 폴더에 원본 `.bin` 을 넣습니다(이름은 달라도 됩니다).
3. 윈도우는 `apply.bat`, 리눅스·맥은 `sh apply.sh` 를 실행하고 자막판(1) 또는 더빙판(2)을 고릅니다.
   원본과 결과의 해시를 자동으로 확인합니다.
4. 새로 생긴 `.bin` 과 같은 이름의 `.cue` 를 에뮬레이터에서 엽니다.

Delta Patcher, MultiPatch, xdelta3 로 직접 입혀도 됩니다:

```
xdelta3 -d -B 1073741824 -s "Snatcher (Japan).bin" "Snatcher (Japan) [T-Ko v1.0].xdelta" "Snatcher (Japan) [T-Ko v1.0].bin"
```

## 패치 해지

패치는 원본 `.bin` 을 바꾸지 않고 새 `.bin` 을 따로 만듭니다.
되돌리려면 새로 만든 `.bin` 을 지우고 원본을 그대로 쓰면 됩니다.

## 이용 조건

이 패치는 무료입니다. 판매하거나 디스크 이미지와 함께 배포하지 마세요.
Snatcher 는 (c) Konami 입니다.
