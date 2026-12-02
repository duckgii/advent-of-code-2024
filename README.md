<div align="center">

# Advent of Code 2024

**[Advent of Code 2024](https://adventofcode.com/2024) 퍼즐을 C++로 푼 기록**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Advent of Code](https://img.shields.io/badge/Advent_of_Code-2024-FFFF66?style=flat-square&logo=adventofcode&logoColor=black)

</div>

## 소개

2024년 12월에 Advent of Code 2024를 풀며 남긴 코드입니다. 입력 파일을 `ifstream`으로 읽고 `istringstream`으로 잘라 쓰는 방식은 모든 날이 같고, 날마다 필요한 탐색과 파싱을 따로 붙였습니다.

## 진행 상황

| Day | 퍼즐 | 푼 방법 |
|:--:|:--|:--|
| 1 | Historian Hysteria | 왼쪽 목록을 정렬하고, 오른쪽 목록의 등장 횟수를 배열로 세서 유사도 점수 계산 |
| 2 | Red-Nosed Reports | 각 리포트에서 수 하나씩 빼 보며 증가 또는 감소가 유지되는지 검사 |
| 3 | Mull It Over | 손상된 문자열에서 `mul(a,b)` 형식만 직접 파싱해 곱을 더함 |
| 4 | Ceres Search | 격자에서 `XMAS`를 방향별로 찾고, 2부에서는 X자 모양으로 놓인 `MAS`를 셈 |
| 5 | Print Queue | `a\|b` 순서 규칙을 인접 리스트로 저장하고 업데이트 순서 검사 |
| 6 | Guard Gallivant | 격자 테두리를 감싸고 경비의 이동 경로를 시뮬레이션 |
| 7 | Bridge Repair | 곱하기, 더하기, 이어 붙이기 세 연산을 재귀로 모두 시도 |
| 16 | Reindeer Maze | 방향과 회전 비용을 함께 들고 BFS로 최소 점수 탐색 (미완료) |

`day8` ~ `day25` 폴더(16 제외)에는 다음 날 풀이를 위한 템플릿 파일만 있습니다.

## 실행 가이드

처음 보는 분도 따라 할 수 있게 실제로 실행한 화면을 단계마다 붙였습니다. 화면은 macOS(Apple clang 21)에서 찍었고 Linux에서도 명령은 같습니다.

### 준비물

| 항목 | 설치 방법 | 확인 명령 |
|:--|:--|:--|
| C++ 컴파일러 | macOS: `xcode-select --install`<br/>Ubuntu: `sudo apt install build-essential` | `c++ --version` |
| Git | macOS는 위 명령에 포함<br/>Ubuntu: `sudo apt install git` | `git --version` |
| 퍼즐 입력 | [adventofcode.com/2024](https://adventofcode.com/2024)에 로그인한 뒤 날짜별 "get your puzzle input" 링크 | |

퍼즐 입력은 계정마다 다르고 Advent of Code는 입력을 다시 배포하지 말아 달라고 안내합니다. 그래서 아래 화면은 각 날짜 문제 설명에 나오는 공개 예시 입력으로 찍었습니다. 직접 돌릴 때는 자기 입력을 받아 넣으면 됩니다.

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/advent-of-code-2024.git
cd advent-of-code-2024 && ls
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/00-clone.png" width="720" alt="1단계: 저장소 받기">

`day1`부터 `day25`까지 폴더가 보이면 성공입니다.

### 2단계. 입력 파일 넣기

날마다 코드가 읽는 파일 이름이 다릅니다. 받은 퍼즐 입력을 해당 폴더에 아래 이름으로 저장합니다.

| Day | 입력을 읽는 곳 | 실행 명령 |
|:--:|:--|:--|
| 1 | 표준 입력 | `./day1 < input.txt` |
| 2 | `t` | `./day2` |
| 3 | `input.txt` | `./day3` |
| 4 | `input2.txt` | `./day4` |
| 5 | `input2.txt` | `./day5` |
| 6 | `input.txt` | `./day6` |
| 7 | `input.txt` | `./day7` |
| 16 | `input.txt` | `./day16` |

예를 들어 7일차라면 이렇게 합니다.

```bash
cd day7
# 브라우저에서 받은 입력을 input.txt로 저장
```

### 3단계. 컴파일하고 실행하기

```bash
c++ -o day7 day7.cpp
./day7
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day7.png" width="720" alt="3단계: 7일차 실행">

숫자 하나가 출력되면 그 값이 답입니다. 위 화면은 7일차 예시 입력으로 돌린 결과(11387)이고, 문제 설명의 2부 예시 정답과 같습니다. 지금 코드는 날마다 마지막으로 푼 부분(대부분 2부)을 계산합니다.

### 4단계. 날짜별 실행 결과

같은 방법으로 모든 날을 돌린 화면입니다.

| Day | 넣은 입력 | 출력 | 예시 정답과 비교 |
|:--:|:--|:--:|:--|
| 1 | 같은 형식의 임의 숫자 1000줄 | 19375806 | 파이썬으로 따로 계산한 값과 같음 |
| 2 | 문제 예시 | 4 | 2부 예시 정답(4)과 같음 |
| 3 | 2부 예시 | 48 | 2부 예시 정답(48)과 같음 |
| 4 | 문제 예시 | 7 | 2부 예시 정답은 9라서 다름 |
| 5 | 문제 예시 | 123 | 2부 예시 정답(123)과 같음 |
| 6 | 문제 예시 | 6 | 2부 예시 정답(6)과 같음 |
| 7 | 문제 예시 | 11387 | 2부 예시 정답(11387)과 같음 |
| 16 | 첫 번째 예시 | 10028 | 1부 예시 정답은 7036. 풀다 멈춘 날이라 맞지 않습니다 |

1일차 코드는 입력이 정확히 1000줄이라고 가정하고 1000번 읽습니다. 예시처럼 6줄만 넣으면 엉뚱한 값이 나오기 때문에, 같은 형식으로 1000줄을 만들어 넣고 결과를 파이썬 스크립트(`check.py`, 화면 확인용으로 따로 만든 파일이라 저장소에는 없습니다)로 계산한 값과 비교했습니다.

<details>
<summary>날짜별 실행 화면 펼치기 (8개)</summary>

#### Day 1
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day1.png" width="720">

#### Day 2
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day2.png" width="720">

#### Day 3
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day3.png" width="720">

#### Day 4
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day4.png" width="720">

#### Day 5
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day5.png" width="720">

#### Day 6
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day6.png" width="720">

#### Day 7
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day7.png" width="720">

#### Day 16 (미완료)
BFS로 채운 칸별 최소 점수 표를 출력한 뒤 마지막 줄에 값을 출력합니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/advent-of-code-2024/day16.png" width="720">

</details>

### 5단계. 정리하기

```bash
rm -f day*/day1 day*/day2 day*/day3 day*/day4 day*/day5 day*/day6 day*/day7 day*/day16
```

### 자주 나는 문제

| 증상 | 원인과 해결 |
|:--|:--|
| macOS에서 `xcode-select: error: No developer tools were found` | 컴파일러가 없는 상태입니다. `xcode-select --install`로 설치한 뒤 다시 시도합니다. |
| 1일차 답이 이상하게 큼 | 입력이 1000줄보다 짧으면 생깁니다. 예시 6줄을 넣었을 때 2982031이 나왔습니다. 받은 퍼즐 입력 전체를 넣었는지 확인합니다. |

## 폴더 구조

```
.
├── day1/day1.cpp
├── ...
├── day7/day7.cpp, input.txt
├── day16/day16.cpp, input.txt
└── day8 ~ day25/        템플릿 파일
```
