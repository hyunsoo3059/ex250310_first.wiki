C 언어의 주요 문법을 간략하게 정리해 드리겠습니다. C 언어는 강력하고 효율적인 언어로, 주로 시스템 프로그래밍이나 임베디드 시스템에서 사용됩니다. 기본적인 문법을 아래에 정리했습니다.

### 1. **기본 구조**
C 프로그램은 `main` 함수에서 시작됩니다. 기본적인 C 프로그램의 구조는 다음과 같습니다.

```c
#include <stdio.h>

int main() {
    // 코드 작성
    return 0;
}
```

- `#include <stdio.h>`: 표준 입출력 라이브러리를 포함하는 전처리기 명령어
- `int main()`: 프로그램 실행의 시작점
- `return 0;`: 프로그램이 정상적으로 종료되었음을 나타냄

### 2. **주석**
- 한 줄 주석: `//` 뒤에 주석
- 여러 줄 주석: `/*`로 시작하고 `*/`로 끝남

```c
// 이것은 한 줄 주석입니다
/*
  여러 줄
  주석입니다
*/
```

### 3. **변수 선언과 자료형**
변수는 사용 전에 선언해야 하며, C 언어는 강한 타입을 갖는 언어입니다.

- 기본 자료형: `int`, `float`, `double`, `char`, `void` 등

```c
int x;           // 정수형 변수
float y;         // 실수형 변수
char z;          // 문자형 변수
double w;        // 더블 정밀도 실수형 변수
```

### 4. **입력과 출력**
- **입력**: `scanf` 함수
- **출력**: `printf` 함수

```c
#include <stdio.h>

int main() {
    int a;
    printf("정수 입력: ");
    scanf("%d", &a);  // %d는 정수형 입력을 받을 때 사용
    printf("입력한 정수는 %d입니다.\n", a);
    return 0;
}
```

### 5. **연산자**
C 언어에서 사용되는 주요 연산자는 다음과 같습니다.

- 산술 연산자: `+`, `-`, `*`, `/`, `%`
- 비교 연산자: `==`, `!=`, `<`, `>`, `<=`, `>=`
- 논리 연산자: `&&`, `||`, `!`
- 대입 연산자: `=`, `+=`, `-=`, `*=`, `/=`
- 증가/감소 연산자: `++`, `--`

### 6. **제어문**
- **조건문**: `if`, `else`, `else if`, `switch`

```c
if (x > 0) {
    printf("양수입니다.\n");
} else {
    printf("음수 또는 0입니다.\n");
}
```

- **반복문**: `for`, `while`, `do-while`

```c
for (int i = 0; i < 10; i++) {
    printf("%d\n", i);
}

int j = 0;
while (j < 10) {
    printf("%d\n", j);
    j++;
}
```

### 7. **함수**
C 언어에서 함수는 특정 작업을 수행하는 코드 블록으로, 함수를 사용하여 코드의 재사용성을 높일 수 있습니다.

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int sum = add(3, 4);
    printf("합은 %d입니다.\n", sum);
    return 0;
}
```

### 8. **배열**
배열은 동일한 데이터 타입의 변수들을 연속적으로 저장하는 자료구조입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[0]);  // 배열의 첫 번째 값 출력
```

### 9. **포인터**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int a = 10;
int *p = &a;  // a의 주소를 p에 저장
printf("%d\n", *p);  // p가 가리키는 값 출력
```

### 10. **구조체**
구조체는 여러 데이터를 하나의 단위로 묶을 수 있는 사용자 정의 자료형입니다.

```c
struct Person {
    char name[30];
    int age;
};

int main() {
    struct Person p1 = {"홍길동", 25};
    printf("이름: %s, 나이: %d\n", p1.name, p1.age);
    return 0;
}
```

### 11. **동적 메모리 할당**
동적 메모리 할당을 위해 `malloc`, `calloc`, `free` 함수를 사용합니다.

```c
int *ptr = (int*)malloc(sizeof(int) * 10);  // 10개의 정수형 배열을 동적으로 할당
if (ptr != NULL) {
    ptr[0] = 100;
    free(ptr);  // 메모리 해제
}
```

### 12. **파일 입출력**
C에서는 파일을 읽고 쓰기 위해 `fopen`, `fclose`, `fread`, `fwrite` 등을 사용합니다.

```c
#include <stdio.h>

int main() {
    FILE *file = fopen("example.txt", "w");  // 파일을 쓰기 모드로 엽니다
    if (file != NULL) {
        fprintf(file, "Hello, C!\n");
        fclose(file);  // 파일을 닫습니다
    }
    return 0;
}
```

### 13. **매크로**
C 언어에서 매크로는 `#define`을 사용하여 정의합니다.

```c
#define PI 3.14
#define SQUARE(x) ((x) * (x))

int main() {
    printf("PI의 값: %f\n", PI);
    printf("3의 제곱: %d\n", SQUARE(3));
    return 0;
}
```

### 14. **헤더 파일**
헤더 파일은 선언과 정의를 분리하여 코드를 구조화하는 데 사용됩니다. `#include` 지시어로 포함시킬 수 있습니다.

```c
#include <stdio.h>
#include "myheader.h"  // 사용자 정의 헤더 파일
```

이 외에도 C 언어는 다양한 고급 기능과 라이브러리를 제공하지만, 위의 내용이 기본적인 문법의 핵심입니다.