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

int main() {
    double length, width;
    std::cin >> length >> width;

    double perimeter = 2 * (length + width);
    double area = length * width;

    std::cout << "Perimeter: " << perimeter << '\n';
    std::cout << "Area: " << area << '\n';

    return 0;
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

**С трета променлива:**
```cpp
#include <iostream>

int main() {
    int a = 6;
    int b = 12;

    int temp = a;
    a = b;
    b = temp;

    std::cout << a << ' ' << b << '\n';

    return 0;
}
```

**Бонус (без трета променлива):**
```cpp
#include <iostream>

int main() {
    int a = 6;
    int b = 12;

    a = a + b;
    b = a - b;
    a = a - b;

    std::cout << a << ' ' << b << '\n';

    return 0;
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

int main() {
    double a, b, c;
    std::cin >> a >> b >> c;

    double d = b * b - 4 * a * c;

    double x1 = (-b + std::sqrt(d)) / (2 * a);
    double x2 = (-b - std::sqrt(d)) / (2 * a);

    std::cout << "x1 = " << x1 << '\n';
    std::cout << "x2 = " << x2 << '\n';

    return 0;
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

int main() {
    int number;
    std::cin >> number;

    int lastDigit = number % 10;
    number /= 10;

    int secondDigit = number % 10;
    number /= 10;

    int firstDigit = number % 10;

    int digitSum = firstDigit + secondDigit + lastDigit;
    std::cout << digitSum << '\n';

    return 0;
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

int main() {
    double x;
    std::cin >> x;

    double absX = std::fabs(x);
    int result = std::floor(absX) + 1;

    std::cout << result << '\n';

    return 0;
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

int main() {
    double x1, y1, x2, y2;
    std::cin >> x1 >> y1 >> x2 >> y2;

    double distance = std::sqrt(
        std::pow(x2 - x1, 2) +
        std::pow(y2 - y1, 2)
    );

    std::cout << distance << '\n';

    return 0;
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
