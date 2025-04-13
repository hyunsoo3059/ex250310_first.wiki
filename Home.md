Welcome to the ex250310_first wiki!

[네이버~](https://www.naver.com)
* [[C언어 주요 문법 정리]]

***

## 1. 연습 제목 1
- 메롱1
- 메롱2

## 2. 연습제목 2
- 태그1
- 태그2

```c
#include <stdio.h>
int main()
{
  return 0;
}
```




#include <stdio.h>

// 환전 함수: 달러를 받아 원화로 환산
int convertToKRW(int dollar) {
    int exchangeRate = 1426; // 1달러 = 1426원
    return dollar * exchangeRate;
}

int main() {
    int dollar;

    printf("달러 금액을 입력하세요: ");
    scanf("%d", &dollar);

    int won = convertToKRW(dollar);

    printf("%d 달러는 %d 원입니다.\n", dollar, won);

    return 0;
}
