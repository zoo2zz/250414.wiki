#include <stdio.h>
int main()
{
	char c = 10;
	double d = 5.6;

	char* p1 = &c;
	double* p2 = &d;
}
//문제: 다음 코드의 메모리 상태를 그리세여




//#include <stdio.h>
//int main()
//{
//	char c = 10;
//	double d = 5.6;
//
//	char* p1 = &c;
//	double* p2 = &d;
//
//	printf("%d %g\n", c, d);
//	printf("%p %p\n", p1, p2);
//	printf("%d %g\n", *&c, *&d);
//}

//#include <stdio.h>
//int main()
//{
//	int n = 10;
//	int* k = &n;
//
//	n = 100;
//
//	printf("%d %d\n", n, *k);
//	printf("%p %p\n", &n, k); // 주소? 엔퍼센트 &
//}

//#include <stdio.h>
//void PrintA()
//{
//	printf("printA()\n");
//
//}
//void PrintB()
//{
//	printf("printB()\n");
//}
//void PrintC()
//{
//	printf("printC()\n");
//}
//int main()
//{
//	PrintA();
//	PrintC();
//	PrintB();
//}

//#include <stdio.h>
//int Increment(int k)
//{
//	return k + 1;
//}
//int main()
//{
//	int n = 10;
//
//	printf("data : %d\n", n);
//	n = Increment(n);//++n;
//	printf("data : %d\n", n);
//	n = Increment(n);//++n;
//	printf("data : %d\n", n);
//	n = Increment(n);//++n;
//	printf("data : %d\n", n);
//}
//#include <stdio.h>
//int Increment(int k)
//	{
//		return 11;
//	}
//int main()
//{
//	int n = 10;
//
//	printf("data : %d\n", n);
//	n = Increment(n);//++n;
//	printf("data : %d\n", n);
//}

//#include <stdio.h>
//int main()
//{
//	int n = 10;
//
//	printf("data : %d\n", n);
//	++n;
//	printf("data : %d\n", n);
//}


//#include <stdio.h>
//int main()
//{
//	int n = 10;
//
//	printf("data : %d\n", n);
//}

모든 주소 앞에는 *를 
