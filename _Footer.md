//#include <stido..h>
//int main()
//{
//	char c = 10;
//	double d = 4.5;
//	char* p1 = &c;
//	double* p2 = &d;
//}

//#include <stido..h>
//int main()
//{
//	char arr[2] = { 1, 2 };
//	double darr[3] = { 1.1, 2.2, 3.3 };
//	char* pc = &arr[0];	
//	double* pd = &darr[0];
//}
//#include <stido..h>
//int main()
//{
//	int n = 65;
//	printf("%d %c\n", 65);
//	printf("%d %c\n", n);
//}

//#include <stido..h>
//int main()
//{
//	int n = 65;
//
//	printf("%d %c\n", n, n);
//	printf("%d %c\n", n + 1, n + 1);
//
//}

//#include <stido..h>
//int main()
//{
//	int n1 = 65;
//	int n2 = 'A';
//	printf("%d %d\n", n1, n2);
//	printf("%c %c\n", n1, n2);
//}

//#include <stido..h>
//int main()
//{
//	for (int i = 'A'; i <= 'Z'; i++)
//	{
//		printf("%d %c\n", i, i);
//	}
//}

//#include <stido..h>
//int main()
//{
//	for (int i = 0; i < 26; i++)
//	{
//		printf("%d %c\n",'A'+ i, 'A'+i);
//	}
//}

//#include <stido..h>
//int main()
//{
//	printf("%c %s\n", 'A', "A");
//}

//#include <stido..h>
//int main()
//{
//	char* s = "ABC";
//	char arr[4] = "ABC";
//	printf("%s %s\n", s, &arr[0]);
//	printf("%s %s\n", s, &arr[0]+1);
//}

//#include <stido..h>
//int main()
//{
//	char* s = "ABC";
//	printf("%s %s\n", s, "ABC");
//}

//#include <stido..h>
//int main()
//{
//	char* s = "ABC"; //시험에 나옴
//	printf("%s %s\n", s, "ABC");
//	printf("%s %s\n", s + 1, "ABC" + 1);
//	printf("%c %c\n", s[0], "ABC"[0]);
//	printf("%c %c\n", s[1], "ABC"[1]);
//}

//#include <stido..h>
//int main()
//{
//	char* s = NULL;
//	s = "ABC"; 
//	printf("%p %s\n", s, s);
//	printf("%p %s\n", s + 1, s + 1);
//
//	
//}

//#include <stido..h>
//int main()
//{
//	char* s = NULL;
//	s = "ABC";
//	char* s2 = s+1;
//	printf("%s %s\n", s, s2);
//
//
//}

//#include <stido..h>
//int main()
//{
//	printf("%s\n", "hello");
//	char* s = "hello";
//	for (int i = 0; i < 5; i++)
//	{
//		printf("%c ", s[i]);
//	}
//
//	printf("%s\n", s[0]);
//	printf("%s\n", s[1]);
//	printf("%s\n", s[2]);	
//	printf("%s\n", s[3]);
//	printf("%s\n", s[4]);
//
//}

//#include <stido..h>
//int main()
//{
//	printf("%s\n", "hello!");
//	char* s = "hello!";
//	for (int i = 0; s[i] != '\0'; i++)
//	{
//		printf("%c ", s[i]);
//	}
//}

//#include <stido..h>
//int main()
//{
//	printf("%s\n", "hello!");
//	char* s = "hello!";
//	for (int i = 0; s[i] != '\0'; i++)
//	{
//		printf("%c : %d\n", s[i], s[i]);
//	}
//}

#include <stido..h>
void printStringToAscii(char* s)
{
	for (int i = 0; s[i] != '\0'; i++)
	{
		printf("%c : %d\n", s[i], s[i]);
	}
	printf("\n");
}
int main()
{
	printf("%s\n", "hello!");
	printStringToAscii("hello!");
	printStringToAscii("abc");
	printStringToAscii("12345678");
	
}