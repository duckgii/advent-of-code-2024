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

## 실행

입력은 각 폴더의 `input.txt`에서 읽습니다. 퍼즐 입력은 계정마다 달라서 직접 받아 넣어야 합니다.

```bash
cd day7
c++ day7.cpp -o day7
./day7
```

## 폴더 구조

```
.
├── day1/day1.cpp
├── ...
├── day7/day7.cpp, input.txt
├── day16/day16.cpp, input.txt
└── day8 ~ day25/        템플릿 파일
```
