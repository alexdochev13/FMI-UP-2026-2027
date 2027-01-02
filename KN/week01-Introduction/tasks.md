# Седмица 1 - Въведение

## Задачи

### Задача 1
Напишете програма, която чете от конзолата 2 числа - дължините на двете страни на правоъгълник. Да се изведе неговите периметър и лице в конзолата.

Вход:
```
4 3
```

Изход:
```
Perimeter: 14
Area: 12
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int height = 0;
    cout << "Insert height: ";
    cin >> height;
    int length = 0;
    cout << "Insert length: ";
    cin >> length;

    int perimeter = 2 * (height + length);
    int area = height * length;

    cout << perimeter << "\n";
    cout << area << "\n";
}
```

</details>

---

### Задача 2
Напишете програма, която разменя стойностите на две променливи, съдържащи цели числа.

```cpp
int a = 6;
int b = 12;

//your code here

std::cout << a << ' ' << b << '\n';
```

Изход:
```
12 6
```

Бонус: Опитайте се да го направите, без да използвате трета променлива.

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 5;
    int b = 12;
    int temp = 0;

    temp = a;
    a = b;
    b = temp;

    cout << a << " " << b;
}
```

</details>

---

### Задача 3
Да се въведат от конзолата коефициенти за квадратното уравнение $ax^2 + bx + c = 0$. Да се изведат корените на уравнението.

Вход:
```
1 -5 6
```

Изход:
```
x1 = 3
x2 = 2
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    int coeffA = 0;
    cout << "Insert coefficient for A: ";
    cin >> coeffA;
    int coeffB = 0;
    cout << "Insert coefficient for B: ";
    cin >> coeffB;
    int coeffC = 0;
    cout << "Insert coefficient for C: ";
    cin >> coeffC;

    int discriminant = coeffB * coeffB - 4 * coeffA * coeffC;
    if (discriminant < 0) {
        cout << "There is no real X. ";
    }

    int x1 = ((-coeffB) - sqrt(discriminant)) / (2 * coeffA);
    int x2 = ((-coeffB) + sqrt(discriminant)) / (2 * coeffA);

    cout << "x1 = " << x1 << "\n";
    cout << "x2 = " << x2 << "\n";
}
```

</details>

---

### Задача 4
Напишете програма, която прочита 3-цифрено число от конзолата и принтира сбора на 3-те цифри, от които е съставено.

Вход:
```
123
```

Изход:
```
6
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 0;
    cout << "Insert number: ";
    cin >> number;

    if (number < 100 || number > 999) {
        cout << "This is not a three-digit number. ";
    }

    int firstDigit = number % 10;
    number /= 10;
    int secondDigit = number % 10;
    number /= 10;
    int thirdDigit = number % 10;

    cout << "The sum of the digits is: " << firstDigit + secondDigit + thirdDigit;
}
```

</details>

---

### Задача 5
Да се прочете едно число с плаваща запетая X и да се изведе на екрана най-малкото положително цяло число, което е по-голямо от абсолютната стойност на X.

Вход:
```
-4.3
```

Изход:
```
5
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    float number = 0;
    cout << "Insert the number: ";
    cin >> number;

    number = ceil(number);
    cout << fabs(number) + 1;
}
```

</details>

---

### Задача 6
По дадени координати на две точки да се изведе разстоянието между тях.

Вход:
```
0 0
3 4
```

Изход:
```
5
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    int x1, x2, y1, y2;
    cout << "Insert the number for coordinate x1: ";
    cin >> x1;
    cout << "Insert the number for coordinate y1: ";
    cin >> y1;
    cout << "Insert the number for coordinate x2: ";
    cin >> x2;
    cout << "Insert the number for coordinate y2: ";
    cin >> y2;

    int destination = fabs((x2 - x1) * (x2 - x1) + (y2 - y1) * (y2 - y1));
    destination = sqrt(destination);

    cout << "The destination is: " << destination;
}
```

</details>

---

### Задача 7
Какво ще изведе следният фрагмент от програма?

```cpp
int a = 7;
int b = 2;

std::cout << a / b << std::endl;
std::cout << (double)(a / b) << '\n';
std::cout << (double)a / b << '\n';
std::cout << a / b * 1.0 << '\n';
std::cout << a / (b * 1.0) << '\n';
```

<details>
<summary>Solution</summary>

```text
3
3
3.5
3
3.5
```

</details>

---

### Задача за творческо самостоятелно мислене
Пресметнете с помощта на програма на C++ сложен математически израз за някое реално число x, за който е изпълнено:
* представлява частно на други два математически израза
* съдържа поне веднъж функциите: `sqrt()`, `fabs()`, `pow()`, `sin()`, `exp()`
* подберете такова x, че изразът да може да се сметне лесно на ръка
* резултатът от пресмятане на израза да бъде цяло число.
