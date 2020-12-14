# Final_Test

게임부분 프로젝트와 엔진부분 프로젝트를 나누어서 만들었습니다.
하늘에서 떨어지는 별똥별을 피하는 게임입니다. 방향키로 움직이고 좌, 우로만 이동이 가능하게 했습니다.
별똥별과 플레이어인 사람이 부딪히면 게임이 종료됩니다.

## 게임 프로젝트
![게임부분](https://user-images.githubusercontent.com/54612451/102105132-5f3d9f80-3e72-11eb-8cec-b040be2cc391.PNG)

## 엔진 프로젝트
![엔진부분](https://user-images.githubusercontent.com/54612451/102105188-72506f80-3e72-11eb-890b-5a5aee9d5409.PNG)

## BGM
```c++
#include <mmsyscom.h>
#pragma comment(lib, "winmm.lib")

PlaySound(TEXT("bgm.wav"), NULL, SND_ASYNC | SND_FILENAME | SND_LOOP);
```
그냥 플레이하자니 심심하다고 느껴져서 BGM을 추가했습니다.