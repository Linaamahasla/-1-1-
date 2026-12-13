3 лаб
(9) #define _CRT_SECURE_NO_WARNINGS 
#include <cstdio> 
#include <clocale> 

int main()
{
    setlocale(LC_ALL, "Russian"); 

    int N; // Количество точек
    double R1, R2; // Радиусы кругов
    int k1 = 0; // Количество точек внутри обоих кругов
    int k2 = 0; // Количество точек вне обоих кругов

    printf("Введите количество точек: "); // Просим ввести количество точек
    scanf("%d", &N); // Считываем количество точек

    while (N <= 0) // Проверяем, что количество точек больше нуля
    {
        printf("Ошибка! Введите количество точек больше 0: ");
        scanf("%d", &N); // Повторный ввод количества точек
    }

    printf("Введите радиусы R1 и R2 (R1 < R2): "); // Просим ввести радиусы
    scanf("%lf %lf", &R1, &R2); // Считываем радиусы

    while (R1 <= 0 || R2 <= R1) // Проверяем правильность радиусов
    {
        printf("Ошибка! Введите положительные радиусы, где R1 < R2: ");
        scanf("%lf %lf", &R1, &R2); // Повторный ввод радиусов
    }

    for (int i = 1; i <= N; i++) // Перебираем все точки
    {
        double x, y; // Координаты точки

        printf("Введите координаты %d-й точки: ", i); // Просим ввести координаты
        scanf("%lf %lf", &x, &y); // Считываем координаты

        double d2 = x * x + y * y; // Вычисляем квадрат расстояния до центра

        if (d2 <= R1 * R1) // Проверяем, находится ли точка в маленьком круге
        {
            k1++; // Увеличиваем счётчик точек внутри обоих кругов
        }
        else if (d2 > R2 * R2) // Проверяем, находится ли точка вне большого круга
        {
            k2++; // Увеличиваем счётчик точек вне обоих кругов
        }
    }

    printf("\nПринадлежит обоим кругам: %d\n", k1); // Выводим первый результат
    printf("Вне кругов: %d\n", k2); // Выводим второй результат

    return 0; // Завершаем программу
}
(21) #include <stdio.h>
#include <locale.h>

int main()
{
    setlocale(LC_ALL, "Russian");
    int N, K = 0;
    double x1, y1, x2, y2;

    printf("Введите количество отрезков: ");
    scanf_s("%d", &N);

    // Проверка количества отрезков
    while (N <= 0)
    {
        printf("Количество должно быть больше 0. Повторите ввод: ");
        scanf_s("%d", &N);
    }

    // Цикл для ввода координат N отрезков
    for (int i = 1; i <= N; i++)
    {
        printf("Введите координаты концов %d-го отрезка: ", i);
        scanf_s("%lf %lf %lf %lf", &x1, &y1, &x2, &y2);

        // Проверяем, что все координаты больше нуля
        if (x1 > 0 && y1 > 0 && x2 > 0 && y2 > 0)
        {
            K++;
        }
    }

    // Вывод количества отрезков первой четверти
    printf("%d отрезков полностью принадлежат первой четверти\n", K);

    return 0;
    4 лаб (9) #include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <locale.h>

int main() {
    setlocale(LC_ALL, "Russian"); // Подключаем русский язык
    srand(time(0)); // Настраиваем генератор случайных чисел

    const int MAX = 1000; // Максимальный размер массива
    int a[MAX]; // Создаём массив
    int N, sum, n, i; // Объявляем переменные

    // Вводим количество элементов массива
    printf("Введите количество элементов массива (от 1 до 1000): ");
    scanf("%d", &N);

    // Проверяем правильность введённого количества
    while (N < 1 || N > MAX) {
        printf("Ошибка! Введите число от 1 до 1000: ");
        scanf("%d", &N);
    }

    // Заполняем массив случайными числами от 0 до 50
    for (i = 0; i < N; i++) {
        a[i] = rand() % 51;
    }

    // Выводим массив на экран
    printf("Массив: ");
    for (i = 0; i < N; i++) {
        printf("%d ", a[i]);
    }
    printf("\n");

    // 1. Находим сумму с помощью цикла for
    sum = 0;
    n = 0;
    for (i = 0; i < N && a[i] != 0; i++) {
        sum += a[i]; // Добавляем элемент к сумме
        n++; // Считаем количество элементов
    }
    printf("Цикл for: сумма = %d, количество = %d\n", sum, n);

    // 2. Находим сумму с помощью цикла do while
    sum = 0;
    n = 0;
    i = 0;
    if (a[0] != 0) { // Проверяем первый элемент
        do {
            sum += a[i]; // Добавляем элемент к сумме
            n++; // Считаем количество элементов
            i++; // Переходим к следующему элементу
        } while (i < N && a[i] != 0); // Проверяем условие
    }
    printf("Цикл do while: сумма = %d, количество = %d\n", sum, n);

    // 3. Находим сумму с помощью цикла while
    sum = 0;
    n = 0;
    i = 0;
    while (i < N && a[i] != 0) {
        sum += a[i]; // Добавляем элемент к сумме
        n++; // Считаем количество элементов
        i++; // Переходим к следующему элементу
    }
    printf("Цикл while: сумма = %d, количество = %d\n", sum, n);

    return 0; // Завершаем программу
}
(21)#define _CRT_SECURE_NO_WARNINGS
#include <cstdio>
#include <clocale>

int main()
{
    setlocale(LC_ALL, "Russian");

    int K;
    int temp;
    int delitel;

    // Вводим положительное число
    printf("Введите целое положительное число K: ");
    scanf_s("%d", &K);

    while (K <= 100 || K > 1000000)
    {
        printf("Ошибка! Введите число от 100- до 1000000: ");
        scanf_s("%d", &K);
    }

    // Цикл for
    temp = K;
    delitel = 1;

    // Находим разряд первой цифры
    for (; temp >= 10; temp /= 10)
    {
        delitel *= 10;
    }

    // Выводим число без первой и последней цифр
    if (K < 100)
    {
        printf("Результат for: 0\n");
    }
    else
    {
        printf("Результат for: %d\n", (K % delitel) / 10);
    }

    // Цикл while
    temp = K;
    delitel = 1;

    // Находим разряд первой цифры
    while (temp >= 10)
    {
        delitel *= 10;
        temp /= 10;
    }

    // Выводим результат
    if (K < 100)
    {
        printf("Результат while: 0\n");
    }
    else
    {
        printf("Результат while: %d\n", (K % delitel) / 10);
    }

    // Цикл do while
    temp = K;
    delitel = 1;

    // Находим разряд первой цифры
    do
    {
        if (temp >= 10)
        {
            delitel *= 10;
            temp /= 10;
        }
    } while (temp >= 10);

    // Выводим результат
    if (K < 100)
    {
        printf("Результат do while: 0\n");
    }
    else
    {
        printf("Результат do while: %d\n", (K % delitel) / 10);
    }

    return 0;
}
5 лаб (9) #include <stdio.h>
#include <locale.h>

int main()
{
    setlocale(LC_ALL, "Russian");

    int N, i, j, k = 0;
    float a[20], b[20], X, temp;

    // Вводим размер массива
    printf("Введите размер массива от 1 до 20: ");
    scanf_s("%d", &N);

    // Проверяем размер массива
    while (N < 1 || N > 20)
    {
        printf("Ошибка! Введите размер от 1 до 20: ");
        scanf_s("%d", &N);
    }

    // Вводим элементы массива вручную
    printf("Введите %d элементов массива:\n", N);

    for (i = 0; i < N; i++)
    {
        scanf_s("%f", &a[i]);
    }

    // Выводим исходный массив
    printf("Исходный массив:\n");

    for (i = 0; i < N; i++)
    {
        printf("%.2f ", a[i]);
    }

    // Вводим число X
    printf("\n\nВведите X (0 < X < 50): ");
    scanf_s("%f", &X);

    // Проверяем значение X
    while (X <= 0 || X >= 50)
    {
        printf("Ошибка! Введите X от 0 до 50: ");
        scanf_s("%f", &X);
    }

    // Отбираем положительные числа, меньшие X
    for (i = 0; i < N; i++)
    {
        if (a[i] > 0 && a[i] < X)
        {
            b[k] = a[i];
            k++;
        }
    }

    // Сортируем найденные числа по возрастанию
    for (i = 0; i < k - 1; i++)
    {
        for (j = 0; j < k - 1 - i; j++)
        {
            if (b[j] > b[j + 1])
            {
                temp = b[j];
                b[j] = b[j + 1];
                b[j + 1] = temp;
            }
        }
    }

    // Выводим результат
    printf("\n\nПоложительные элементы меньше X по возрастанию:\n");

    if (k == 0)
    {
        printf("Таких элементов нет.");
    }

    for (i = 0; i < k; i++)
    {
        printf("%.2f ", b[i]);
    }

    printf("\n");

    return 0;
}
(21)#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <locale.h>

int main()
{
    setlocale(LC_ALL, "Russian");
    srand(time(NULL)); // Чтобы случайные числа менялись при каждом запуске

    int N, A, B, C, D;
    int K = 0; // Количество элементов в третьем массиве

    const int MAX = 100; // нельзя изм во время прог
        double X[MAX], Y[MAX], Z[2 * MAX];
    // Вводим размер массивов и проверяем его
    do 
    {
        printf("Введите размер массива N: ");
        scanf_s("%d", &N);

        if (N < 1 || N > 100)
            printf("Ошибка! Введите число от 1 до 100.\n");

    } while (N < 1 || N > 100);

    // Вводим индексы и проверяем их
    do
    {
        printf("Введите A, B, C, D: ");
        scanf_s("%d%d%d%d", &A, &B, &C, &D);

        if (A < 0 || A > B || B >= N ||
            C < 0 || C > D || D >= N)
            printf("Ошибка! Повторите ввод индексов.\n");

    } while (A < 0 || A > B || B >= N ||
        C < 0 || C > D || D >= N);

    // Заполняем первый массив случайными числами
    printf("\nПервый массив:\n");

    for (int i = 0; i < N; i++)
    {
        X[i] = (double)(rand() % 100) / 10;
        printf("%.1f ", X[i]);
    }

    // Заполняем второй массив случайными числами
    printf("\n\nВторой массив:\n");

    for (int i = 0; i < N; i++)
    {
        Y[i] = (double)(rand() % 100) / 10;
        printf("%.1f ", Y[i]);
    }

    // Копируем элементы первого массива от A до B
    for (int i = A; i <= B; i++)
    {
        Z[K] = X[i]; // Записываем элемент в третий массив
        K++;         // Переходим к следующей позиции
    }

    // Добавляем элементы второго массива от C до D
    for (int i = C; i <= D; i++)
    {
        Z[K] = Y[i]; // Записываем элемент в конец третьего массива
        K++;         // Увеличиваем количество элементов
    }

    // Выводим полученный третий массив
    printf("\n\nТретий массив:\n");

    for (int i = 0; i < K; i++)
    {
        printf("%.1f ", Z[i]);
    }

    printf("\n");

    return 0;
}
6 лаба (9)include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <locale.h>

int main()
{
    setlocale(LC_ALL, "Russian");
    srand((unsigned)time(NULL));

    // Константы размера массива
    const int MAX_N = 100;
    const int MAX_M = 100;

    int A[MAX_N][MAX_M];
    int N, M;
    int i, j;
    int max;
    int P = 1;

    // Ввод количества строк
    printf("Введите количество строк N: ");
    scanf_s("%d", &N);

    while (N < 1 || N > MAX_N)
    {
        printf("Ошибка! N должно быть от 1 до %d.\n", MAX_N);
        printf("Введите N от 1 до %d: ", MAX_N);
        scanf_s("%d", &N);
    }

    // Ввод количества столбцов
    printf("Введите количество столбцов M: ");
    scanf_s("%d", &M);

    while (M < 2 || M > MAX_M)
    {
        printf("Ошибка! M должно быть от 2 до %d.\n", MAX_M);
        printf("Введите M от 2 до %d: ", MAX_M);
        scanf_s("%d", &M);
    }

    // Заполнение массива случайными числами
    printf("\nИсходный массив:\n");

    for (i = 0; i < N; i++)
    {
        for (j = 0; j < M; j++)
        {
            A[i][j] = rand() % 51;
            printf("%4d", A[i][j]);
        }
        printf("\n");
    }

    // Поиск максимумов в четных столбцах
    for (j = 1; j < M; j += 2)
    {
        max = A[0][j];

        for (i = 1; i < N; i++)
        {
            if (A[i][j] > max)
            {
                max = A[i][j];
            }
        }

        printf("\nМаксимум столбца %d = %d", j + 1, max);

        P = P * max;
    }

    // Вывод произведения
    printf("\n\nПроизведение максимумов = %d\n", P);

    return 0;
}
(21) include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <locale.h>

int main()
{
    setlocale(LC_ALL, "Russian");
    srand((unsigned)time(NULL));

    // Константы размера массива
    const int MAX_N = 100;
    const int MAX_M = 100;

    int A[MAX_N][MAX_M];
    int N, M;
    int i, j;
    int max;
    int P = 1;

    // Ввод количества строк
    printf("Введите количество строк N: ");
    scanf_s("%d", &N);

    while (N < 1 || N > MAX_N)
    {
        printf("Ошибка! N должно быть от 1 до %d.\n", MAX_N);
        printf("Введите N от 1 до %d: ", MAX_N);
        scanf_s("%d", &N);
    }

    // Ввод количества столбцов
    printf("Введите количество столбцов M: ");
    scanf_s("%d", &M);

    while (M < 2 || M > MAX_M)
    {
        printf("Ошибка! M должно быть от 2 до %d.\n", MAX_M);
        printf("Введите M от 2 до %d: ", MAX_M);
        scanf_s("%d", &M);
    }

    // Заполнение массива случайными числами
    printf("\nИсходный массив:\n");

    for (i = 0; i < N; i++)
    {
        for (j = 0; j < M; j++)
        {
            A[i][j] = rand() % 51;
            printf("%4d", A[i][j]);
        }
        printf("\n");
    }

    // Поиск максимумов в четных столбцах
    for (j = 1; j < M; j += 2)
    {
        max = A[0][j];

        for (i = 1; i < N; i++)
        {
            if (A[i][j] > max)
            {
                max = A[i][j];
            }
        }

        printf("\nМаксимум столбца %d = %d", j + 1, max);

        P = P * max;
    }

    // Вывод произведения
    printf("\n\nПроизведение максимумов = %d\n", P);

    return 0;
}
7 лаба (9,21)#include <stdio.h>
#include <windows.h>
#include <locale.h>
#include <string.h>

const int MAX_STUDENTS = 100;
const int SUBJECT_COUNT = 5;
const int MIN_YEAR = 1970;
const int MAX_YEAR = 2010;
const int MIN_MARK = 2;
const int MAX_MARK = 5;

const char subjects[5][50] = {
    "Физика",
    "Химия",
    "Математика",
    "Информатика",
    "История"
};

struct Date
{
    unsigned char day;
    unsigned char month;
    int year;
};

struct Student
{
    char surname[50];
    char name[50];
    char patronymic[50]; // отчества
    Date birth; //1 б 1 б 4 б
    int count; // кол предметов 4 б
    int data[5][2]; // код пред и оценка
};

// Ввод целого числа с проверкой
int readInt(int min, int max)
{
    int value;
    int result;
    int ch;

    while (1) // повт проверку
    {
        result = scanf_s("%d", &value);

        while ((ch = getchar()) != '\n' && ch != EOF) // Очищаем остаток ввода до конца строки или конца потока
        {
        }

        if (result == 1 && value >= min && value <= max)
            return value;

        printf("Ошибка! Повторите ввод: ");
    }
}

// Проверка високосного года
int isLeap(int year)
{
    return (year % 4 == 0 && year % 100 != 0) ||
        (year % 400 == 0);
}
// Проверка високосного года: год делится на 4,
// но не делится на 100, либо делится на 400
// Количество дней в месяце
int daysInMonth(int month, int year)
{
    if (month == 2)
    {
        if (isLeap(year))
            return 29;

        return 28;
    }

    if (month == 4 || month == 6 || 
        month == 9 || month == 11)
        return 30;

    return 31;
}

// Ввод информации о студентах
int inputStudents(Student st[], int n)
{
    int i, k, j, code;
    int maxDay;
    int used;

    for (i = 0; i < n; i++)
    {
        printf("\nСТУДЕНТ №%d\n", i + 1);

        printf("Фамилия: ");
        if (scanf_s("%49s", st[i].surname,
            (unsigned)sizeof(st[i].surname)) != 1)
            return 0;

        printf("Имя: ");
        if (scanf_s("%49s", st[i].name,
            (unsigned)sizeof(st[i].name)) != 1)
            return 0;

        printf("Отчество: ");
        if (scanf_s("%49s", st[i].patronymic,
            (unsigned)sizeof(st[i].patronymic)) != 1)
            return 0;

        printf("Год рождения (%d-%d): ", MIN_YEAR, MAX_YEAR);
        st[i].birth.year = readInt(MIN_YEAR, MAX_YEAR);

        printf("Месяц рождения (1-12): ");
        st[i].birth.month = (unsigned char)readInt(1, 12);

        maxDay = daysInMonth(
            st[i].birth.month,
            st[i].birth.year);

        printf("День рождения (1-%d): ", maxDay);
        st[i].birth.day = (unsigned char)readInt(1, maxDay);

        printf("Количество предметов (3-5): ");
        st[i].count = readInt(3, SUBJECT_COUNT);

        for (k = 0; k < st[i].count; k++)
        {
            printf("\nВыберите предмет:\n");

            for (j = 0; j < SUBJECT_COUNT; j++)
            {
                printf("%d - %s\n", j + 1, subjects[j]);
            }

            printf("Введите код предмета: ");
            code = readInt(1, SUBJECT_COUNT);

            used = 0;

            for (j = 0; j < k; j++)
            {
                if (st[i].data[j][0] == code)
                    used = 1;
            }

            while (used == 1)
            {
                printf("Предмет уже выбран. Повторите ввод: ");
                code = readInt(1, SUBJECT_COUNT);

                used = 0;

                for (j = 0; j < k; j++)
                {
                    if (st[i].data[j][0] == code)
                        used = 1;
                }
            }

            st[i].data[k][0] = code;

            printf("Оценка по предмету %s (2-5): ",
                subjects[code - 1]);

            st[i].data[k][1] = readInt(MIN_MARK, MAX_MARK);
        }
    }

    return 1;
}
// Вывод информации обо всех студентах в виде таблицы
void printTable(Student st[], int n)
{
    int i, k;

    printf("\n");
    printf("========================================================================\n");
    printf("%-15s %-15s %-15s %s\n","Surname", "Name", "Birthday", "Ball(fis,chem,math,inf,hist)");
    printf("========================================================================\n");

    for (i = 0; i < n; i++)
    {
        printf("%-15s %-15s %02d/%02d/%-9d",
            st[i].surname,
            st[i].name,
            st[i].birth.day,
            st[i].birth.month,
            st[i].birth.year);

        for (k = 0; k < st[i].count; k++)
        {
            printf("%d ", st[i].data[k][1]);
        }

        printf("\n");
    }

    printf("========================================================================\n");
}
// Задание 9
void task9(Student st[], int n)
{
    int i, k;
    int found = 0;

    printf("\nЗАДАНИЕ 9\n");
    printf("Оценки студентов с фамилиями на В и D:\n");

    for (i = 0; i < n; i++)
    {
        if (strncmp(st[i].surname, "В", 2) == 0 ||
            st[i].surname[0] == 'D' ||
            st[i].surname[0] == 'd')
        {
            found = 1;

            printf("\nФамилия: %s\n", st[i].surname);

            for (k = 0; k < st[i].count; k++)
            {
                int code = st[i].data[k][0];

                printf("%s: %d\n",
                    subjects[code - 1],
                    st[i].data[k][1]);
            }
        }
    }

    if (found == 0)
        printf("Подходящих студентов нет.\n");
}

// Задание 21
void task21(Student st[], int n)
{
    int i, k;
    bool found = false;
    int printed;

    printf("\nЗАДАНИЕ 21\n");
    printf("Студенты с оценкой 5 по информатике:\n");

    for (i = 0; i < n; i++)
    {
        printed = 0;

        for (k = 0; k < st[i].count; k++)
        {
            if (st[i].data[k][0] == 4 &&
                st[i].data[k][1] == 5 &&
                printed == 0)
            {
                found = true;
                printed = 1;

                printf("\nФамилия: %s\n", st[i].surname);
                printf("Имя: %s\n", st[i].name);
                printf("Отчество: %s\n", st[i].patronymic);

                printf("Дата рождения: %02d.%02d.%d\n",
                    st[i].birth.day,
                    st[i].birth.month,
                    st[i].birth.year);
            }
        }
    }

    if (found == false)
        printf("Таких студентов нет.\n");
}
// Главная функция
int main()
{
    SetConsoleCP(1251); //уст кодировку ввода
    SetConsoleOutputCP(1251); // устн кодировку вывода
    setlocale(LC_ALL, "Russian");

    Student st[MAX_STUDENTS];
    int n;

    printf("Введите количество студентов (1-100): ");
    n = readInt(3, 3);

    if (inputStudents(st, n) == 0)
        return 1;

    // Вывод всей группы в виде таблицы
    printTable(st, n);

    // Выполнение заданий
    task9(st, n);
    task21(st, n);

    return 0;
}
8 лаб (9)#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>
#include <locale.h>
#include <time.h>

const int N = 150;
const int MIN_VALUE = 14;
const int MAX_VALUE = 37;

// Подсчет количества повторений числа в массиве
int countNumber(int *a, int n, int number)
{
    int count = 0;

    for (int i = 0; i < n; i++)
    {
        if (a[i] == number)
        {
            count++;
        }
    }

    return count;
}

int main()
{
    setlocale(LC_ALL, "Russian");
    srand((unsigned int)time(NULL));

    int a[N];

    // Заполнение массива случайными числами
    printf("Исходный массив:\n");

    for (int i = 0; i < N; i++)
    {
        a[i] = MIN_VALUE + rand() % (MAX_VALUE - MIN_VALUE + 1);
        printf("%3d ", a[i]);

        if ((i + 1) % 10 == 0)
        {
            printf("\n");
        }
    }

    // Поиск минимального количества повторений
    int minRepeat = N;

    for (int value = MIN_VALUE; value <= MAX_VALUE; value++)
    {
        int repeats = countNumber(a, N, value);

        if (repeats > 0 && repeats < minRepeat)
        {
            minRepeat = repeats;
        }
    }

    // Вывод результатов
    printf("\nМинимальное количество повторений: %d\n", minRepeat);
    printf("Числа, встречающиеся наиболее редко:\n");

    for (int value = MIN_VALUE; value <= MAX_VALUE; value++)
    {
        int repeats = countNumber(a, N, value);

        if (repeats == minRepeat)
        {
            printf("Число %2d | повторений: %d\n", value, repeats);
        }
    }

    return 0;
}
