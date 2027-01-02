# Седмица 2 - Задачи

* [Бележки по темата (theory.md)](./theory.md)

---

### Задача 1
Напишете програма, която по подадено число извежда на конзолата следните резултати:
* Ако числото се дели на 3 -> извеждаме `"Fizz"`
* Ако числото се дели на 5 -> извеждаме `"Buzz"`
* Ако числото се дели и на 3, и на 5 -> извеждаме `"FizzBuzz"`
* Ако не се дели нито на 3, нито на 5 -> извеждаме числото

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 0;
    cout << "Insert the number: ";
    cin >> number;

    if (number % 3 == 0 && number % 5 == 0) {
        cout << "FuzzBuzz";
    }
    else if (number % 3 == 0) {
        cout << "Fizz";
    }
    else if (number % 5 == 0) {
        cout << "Buzz";
    }
    else {
        cout << number;
    }
    return 0;
}
```

</details>

---

### Задача 2
На входа се подават 3 дробни числа — страни на триъгълник. Проверете дали това са страни на валиден триъгълник.

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    double sideA, sideB, sideC;
    cout << "Insert the side A: ";
    cin >> sideA;
    cout << "Insert the side B: ";
    cin >> sideB;
    cout << "Insert the side C: ";
    cin >> sideC;

    if (sideA < sideB + sideC && sideB < sideA + sideC && sideC < sideA + sideB) {
        cout << "The triangle exist: ";
    }
    else {
        cout << "The triangle doesnt exist: ";
    }
}
```

</details>

---

### Задача 3
На входа се подават две цели числа, представляващи координати на точка в декартова координатна система. Проверете в кой квадрант се намира точката.

*Бонус:* точката може да лежи на някоя от координатните оси.

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int coordX, coordY;
    cout << "Insert the number for coordinate X: ";
    cin >> coordX;
    cout << "Insert the number for coordinate Y: ";
    cin >> coordY;

    if (coordX == 0 && coordY == 0) {
        cout << "The point is the center";
    }
    else if (coordX == 0) {
        cout << "The point is on abscissa";
    }
    else if (coordY == 0) {
        cout << "The point is on ordinate";
    }
    else if (coordX > 0 && coordY > 0) {
        cout << "The point is in first quadrant";
    }
    else if (coordX < 0 && coordY > 0) {
        cout << "The point is in second quadrant";
    }
    else if (coordX < 0 && coordY < 0) {
        cout << "The point is in third quadrant";
    }
    else {
        cout << "The point is in fourth quadrant";
    }
}
```

</details>

---

### Задача 4
По подадени реални коефициенти на квадратно уравнение $ax^2 + bx + c = 0$ проверете дали то отговаря на следните условия и изведете подходящо съобщение:
* има реални корени
* дали има двоен корен
* дали има поне един цял корен
* дали сборът на корените е различен от произведението им

*Насока:* Вижте в решението как се проверява дали 2 реални числа са равни.  
Направете валидация на коефициентите на вход. Ако `a == 0`, да се изведе подходящо съобщение и програмата да приключи веднага.

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    double coeffA = 0;
    cout << "Insert coefficient for A: ";
    cin >> coeffA;
    if (coeffA == 0) {
        cout << "The equation is no longer quadratic.";
        return 0;
    }

    double coeffB = 0;
    cout << "Insert coefficient for B: ";
    cin >> coeffB;
    double coeffC = 0;
    cout << "Insert coefficient for C: ";
    cin >> coeffC;

    double discriminant = coeffB * coeffB - 4 * coeffA * coeffC;
    if (discriminant < 0) {
        cout << "There is no real X. ";
    }
    else if (discriminant == 0) {
        double x1 = ((-coeffB) - sqrt(discriminant)) / (2 * coeffA);
        double x2 = x1;
        cout << "There is double root and X1 = X2 = " << x2;
    }
    else if (discriminant > 0) {
        double x1 = ((-coeffB) - sqrt(discriminant)) / (2 * coeffA);
        double x2 = ((-coeffB) + sqrt(discriminant)) / (2 * coeffA);
        if (x1 == (int)x1 || x2 == (int)x2) {
            cout << "There is at least one integer root.";
        }
        if (x1 + x2 != x1 * x2) {
            cout << "The sum is not equal to the multiplication";
        }
    }
}
```

</details>

---

### Задача 5
Подава се на вход цяло число `grade` — оценка в шестобална система. Да се изведе „слаб, среден, добър, много добър, отличен“ на базата на оценката. Ако оценката е невалидна, да се изведе съобщение. Да се направи по два начина: с `if` и с `switch`.

<details>
<summary>Solution</summary>

**1-ви начин (с `if`):**
```cpp
#include <iostream>
using namespace std;

int main() {
    int grade = 0;
    cout << "Insert grade: ";
    cin >> grade;
    if (grade < 2 || grade > 6) {
        cout << "This number is not part of the six-point grading system. ";
    }
    if (grade == 2) {
        cout << "Bad";
    }
    else if (grade == 3) {
        cout << "Average";
    }
    else if (grade == 4) {
        cout << "Good";
    }
    else if (grade == 5) {
        cout << "Very good";
    }
    else if (grade == 6) {
        cout << "Excellent";
    }
}
```

**2-ри начин (със `switch`):**
```cpp
#include <iostream>
using namespace std;

int main() {
    int grade = 0;
    cout << "Insert a number for grade: ";
    cin >> grade;
    switch (grade) {
    case 2: cout << "Bad";
        break;
    case 3: cout << "Average";
        break;
    case 4: cout << "Good";
        break;
    case 5: cout << "Very good";
        break;
    case 6: cout << "Excellent";
        break;
    default: cout << "This number is not part of the six - point grading system.";
        break;
    }
    return 0;
}
```

</details>

---

### Задача 6
Да се напише програма, която по въведено число от 1 до 12, задаващо месец, извежда в кой сезон на годината е този месец. *(Сборник от задачи по програмиране на C++ Първа част, УП)*

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int numberForMonth = 0;
    cout << "Inser a number for month: ";
    cin >> numberForMonth;
    switch (numberForMonth) {
    case 12:
    case 1:
    case 2: cout << "Winter";
        break;
    case 3:
    case 4:
    case 5: cout << "Spring";
        break;
    case 6:
    case 7:
    case 8: cout << "Summer";
        break;
    case 9:
    case 10:
    case 11: cout << "Autumn";
        break;
    default: cout << "Error: Wrong input ";
    }
}
```

</details>

---

### Задача 7: Умен съветник за облекло
**Условие:** Напишете програма, която дава съвети какво да облечете, базирано на три фактора:
* Температура в градуси (цяло число).
* Дали вали дъжд (`true` или `false`).
* Дали духа силен вятър (`true` или `false`).

**Правила:**
* При температура под 0°C -> задължително дебело яке и шапка. Ако вали -> добавете и чадър.
* Между 0°C и 15°C -> леко яке. Ако духа вятър -> добавете ветроустойчиво горнище.
* Над 15°C -> тениска. Ако вали -> чадър.

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int temperature;
    char isRaining, isBlowingWind;
    cout << "Insert a number for the temperature: ";
    cin >> temperature;
    cout << "Is it raining outside? (y or n) ";
    cin >> isRaining;
    if (isRaining == 'y') {
        isRaining = true;
    }
    else if (isRaining == 'n') {
        isRaining = false;
    }
    else {
        cout << "Invalid ";
        return 0;
    }
    cout << "Is it blowing wind outside? (y or n) ";
    cin >> isBlowingWind;
    if (isBlowingWind == 'y') {
        isBlowingWind = true;
    }
    else if (isBlowingWind == 'n') {
        isBlowingWind = false;
    }
    else {
        cout << "Invalid ";
        return 0;
    }
    if (temperature < 0) {
        cout << "You must wear thick jacket and hat ";
        if (isRaining == true) {
            cout << " and add an umbrella";
        }
    }
    else if (temperature >= 0 && temperature <= 15) {
        cout << "You should wear a lightweight jacket ";
        if (isBlowingWind == false) {
            cout << "and add wind-resistant top";
        }
    }
    else {
        cout << "You should wear a t-shirt ";
        if (isRaining == true) {
            cout << " and add an umbrella";
        }
    }
}
```

</details>

---

### Задача 8
Да се напише програма, която по въведени 3 положителни числа, съответстващи на ден, месец, година, проверява дали датата е валидна. Годината е в диапазон `[1000, 2100]`. *(Сборник от задачи по програмиране на C++ Първа част, УП)*

*Бонус:* Следващият ден коя дата е?

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int day, month, year;
    bool isExisting = false;
    cout << "Insert a number for a day: ";
    cin >> day;
    if (day < 1 || day > 31) {
        cout << "Invalid number for day";
        return 0;
    }
    cout << "Insert a number for a month: ";
    cin >> month;
    if (month < 1 || month > 12) {
        cout << "Invalid number for month";
        return 0;
    }
    cout << "Insert a number for year: ";
    cin >> year;
    if (year < 1000 || year > 2100) {
        cout << "Inavlid number for year";
        return 0;
    }
    if ((month == 4 || month == 6 ||
        month == 9 || month == 11) && day <= 30) {
        isExisting = true;
    }
    else if (day == 29 && month == 2)
    {
        if (year % 4 == 0 && ((year % 100 == 0) == (year % 400 == 0))) {
            isExisting = true;
        }
        else
            isExisting = false;
    }
    else if ((month == 1 || month == 3 ||
              month == 5 || month == 7 ||
              month == 8 || month == 10) && day <= 31) {
        isExisting = true;
    }
    else {
        isExisting = false;
    }
    cout << isExisting;
    return 0;
}
```

</details>

---

### Задача 9
Имаме шахматна дъска 8 на 8. Имаме само 3 фигури — цар, топ, кон. Подават се две полета на дъската. Да се определи коя фигура може да се премести от едното до другото поле с един ход. *(Сборник от задачи по програмиране на C++ Първа част, УП)*

*Указание:* Шахматната дъска се представя чрез първия квадрант на декартова координатна система. Долният ляв ъгъл е нулата — координатното начало. Поле на дъската е двойка координати.

**Тест 1**

Вход:
```
2 2 3 2
```

Изход:
```
цар
топ
```

**Тест 2**

Вход:
```
5 5 6 3
```

Изход:
```
кон
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int rookX, rookY, kingX, kingY, knightX, knightY;
    cout << "Insert a X coordinate for king: ";
    cin >> kingX;
    cout << "Insert a Y coordinate for king: ";
    cin >> kingY;
    if (kingX < 0 || kingY < 0 || kingX > 7 || kingY > 7) {
        cout << "Wrong input!";
        return 0;
    }
    cout << "Insert a X coordinate for rook: ";
    cin >> rookX;
    cout << "Insert a Y coordinate for rook: ";
    cin >> rookY;
    if (rookX < 0 || rookY < 0 || rookX > 7 || rookY > 7) {
        cout << "Wrong input!";
        return 0;
    }
    cout << "Insert a X coordinate for knight: ";
    cin >> knightX;
    cout << "Insert a Y coordinate for knight: ";
    cin >> knightY;
    if (knightX < 0 || knightY < 0 || knightX > 7 || knightY > 7) {
        cout << "Wrong input!";
        return 0;
    }
    if ((kingX == rookX && kingY == rookY) ||
        (kingX == knightX && kingY == knightY) ||
        (knightX == rookX && knightY == rookY)) {
        cout << "There is a at least two figures on same spot. ";
        return 0;
    }
    cout << "The coordinates of King are (" << kingX << "," << kingY << ")" << "\n";
    cout << "The coordinates of Rook are (" << rookX << "," << rookY << ")" << "\n";
    cout << "The coordinates of Knight are (" << knightX << "," << knightY << ")" << "\n";

    int selectedX, selectedY;
    cout << "Insert a X coordinate for selected square!";
    cin >> selectedX;
    cout << "Insert a Y coordinate for selected square!";
    cin >> selectedY;
    if (selectedX < 0 || selectedY < 0 || selectedX > 7 || selectedY > 7) {
        cout << "Wrong input!";
        return 0;
    }

    bool moved = false;

    if ((selectedX == knightX + 2 && selectedY == knightY + 1) ||
        (selectedX == knightX + 1 && selectedY == knightY + 2) ||
        (selectedX == knightX - 2 && selectedY == knightY + 1) ||
        (selectedX == knightX + 2 && selectedY == knightY - 1) ||
        (selectedX == knightX - 1 && selectedY == knightY + 2) ||
        (selectedX == knightX + 1 && selectedY == knightY - 2) ||
        (selectedX == knightX - 2 && selectedY == knightY - 1) ||
        (selectedX == knightX - 1 && selectedY == knightY - 2)) {
        cout << "Knight" << "\n";
        moved = true;
    }

    if ((selectedX == kingX + 1 && selectedY == kingY) ||
        (selectedX == kingX - 1 && selectedY == kingY) ||
        (selectedX == kingX && selectedY == kingY + 1) ||
        (selectedX == kingX && selectedY == kingY - 1) ||
        (selectedX == kingX + 1 && selectedY == kingY + 1) ||
        (selectedX == kingX + 1 && selectedY == kingY - 1) ||
        (selectedX == kingX - 1 && selectedY == kingY + 1) ||
        (selectedX == kingX - 1 && selectedY == kingY - 1)) {
        cout << "King" << "\n";
        moved = true;
    }

    if ((selectedX == rookX && selectedY != rookY) ||
        (selectedY == rookY && selectedX != rookX)) {
        cout << "Rook" << "\n";
        moved = true;
    }

    if (moved == false) {
        cout << "Nothing";
    }
}
```

</details>
