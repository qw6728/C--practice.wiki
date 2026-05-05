# C# - 배열(Array)

1. 배열을 초기화 하는 첫 번째 방법 (정적 배열 초기화)
int[] array1 = new int[3];
array1[0] = 10;
array1[1] = 20;
array1[2] = 30;

2. 배열을 초기화 하는 두 번째 방법 (동적 배열 초기화)
int[] array2 = new int[] { 1, 2, 3 };

-> for를 이용해 더 쉽게 출력 가능
for (int i = 0; i < 3; i++)
    Console.Write(array2[i]);

3. 배열을 초기화 하는 세 번째 방법 (간단한 배열 초기화)
int[] array3 = { 4, 5, 6 };

foreach (int i in array3)
    Console.WriteLine(i);

// Length 프로퍼티를 사용해 배열에 저장된 값의 수 출력 (array 안의 배열 개수를 모를 때)
Console.WriteLine(array.Length);
