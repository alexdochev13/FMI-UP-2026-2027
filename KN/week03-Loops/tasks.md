# Седмица 3 - Задачи

* [Бележки по темата (theory.md)](./theory.md)

---

### Задача 1
Напишете програма, която по подадени цели числа `n` и `k`, да пресмята `n`, повдигнато на `k`-та степен.

Вход:
```
3 3
```

Изход:
```
27
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int n, k, result = 1;
    cout << "Insert n: ";
    cin >> n;
    cout << "Insert k: ";
    cin >> k;

    for (int i = 0; i < k; i++) {
        result *= n;
    }

    cout << result;
    return 0;
}
```

</details>

---

### Задача 2
Да се пресметне `n!` за дадено `n`.

Вход:
```
5
```

Изход:
```
120
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int nFact, result = 1;
    cout << "Insert a number for calculating the factorial: ";
    cin >> nFact;

    for (int i = 2; i <= nFact; i++) {
        result *= i;
    }

    cout << result;
}
```

</details>

---

### Задача 3
Напишете програма, която по подадено число да определя дали е просто и да изписва резултата на конзолата.

Вход:
```
13
```

Изход:
```
Prime
```

Вход:
```
9
```

Изход:
```
Not prime
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 0;
    bool isPrime = true;
    cout << "Insert a number: ";
    cin >> number;

    for (int i = 2; i < number; i++) {
        if (number % i == 0) {
            isPrime = false;
        }
    }

    if (isPrime) {
        cout << "Prime";
    }
    else {
        cout << "Not Prime";
    }

    return 0;
}
```

</details>

---

### Задача 4
Напишете програма, която по подадени две числа `a` и `b` да проверява дали сумата от цифрите на `a` е равна на произведението на цифрите на `b`.

Вход:
```
123 123
```

Изход:
```
true
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int sumA = 0, productB = 1, firstNumber, secondNumber;
    cout << "Insert a first number: ";
    cin >> firstNumber;
    cout << "Insert a second number: ";
    cin >> secondNumber;

    while (firstNumber > 0) {
        sumA += firstNumber % 10;
        firstNumber /= 10;
    }

    while (secondNumber > 0) {
        productB *= secondNumber % 10;
        secondNumber /= 10;
    }

    cout << boolalpha << (sumA == productB);
    return 0;
}
```

</details>

---

### Задача 5
От клавиатурата се въвеждат произволен брой числа. Намерете сбора на всички числа до въвеждането на `0`.

Вход:
```
1 2 0 4
```

Изход:
```
3
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 0, result = 0;
    cin >> number;

    while (number != 0) {
        result += number;
        cin >> number;
    }

    cout << result;
    return 0;
}
```

</details>

---

### Задача 6
Да се въведе число и да се провери дали цифрите му са в намаляващ ред.

Вход:
```
5310
```

Изход:
```
true
```

Вход:
```
5323
```

Изход:
```
false
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 0;
    bool desendingOrder = false;
    cout << "Insert a number: ";
    cin >> number;

    int lastDigit = number % 10;
    int lastDigitCopy = number % 10;
    number /= 10;

    for (int i = 0; i < number; i++) {
        lastDigit = number % 10;
        if (lastDigitCopy <= lastDigit) {
            lastDigitCopy = lastDigit;
            number /= 10;
            desendingOrder = true;
        }
        else {
            desendingOrder = false;
            cout << boolalpha << desendingOrder;
            return 0;
        }
    }

    cout << boolalpha << desendingOrder;
    return 0;
}
```

</details>

---

### Задача 7
Да се въведе число и да се намери втората най-голяма цифра в него.

Вход:
```
583854
```

Изход:
```
5
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 0;
    cout << "Insert a number: ";
    cin >> number;

    int maxDigit = -1;
    int secondMaxDigit = -1;

    while (number > 0) {
        int digit = number % 10;
        if (digit > maxDigit) {
            secondMaxDigit = maxDigit;
            maxDigit = digit;
        }
        else if (digit > secondMaxDigit && digit < maxDigit) {
            secondMaxDigit = digit;
        }
        number /= 10;
    }

    cout << secondMaxDigit;
    return 0;
}
```

</details>

---

### Задача 8
Напишете програма, която по въведено число да определя дали е палиндром.

Вход:
```
1223221
```

Изход:
```
true
```

Вход:
```
123210
```

Изход:
```
false
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int number, numberCopy, reverseNumber = 0, digit;
    cout << "Insert a number: ";
    cin >> number;
    numberCopy = number;

    while (number > 0) {
        digit = number % 10;
        reverseNumber = reverseNumber * 10 + digit;
        number /= 10;
    }

    if (numberCopy == reverseNumber) {
        cout << "Palindrome";
    }
    else {
        cout << "Not a palindrome";
    }

    return 0;
}
```

</details>

---

### Задача 9
Напишете програма, която по подадено число да го конвертира в двоична бройна система.

Вход:
```
13
```

Изход:
```
1101
```

Бонус: Напишете програма, която конвертира число от двоична в десетична бройна система.

Вход:
```
1101
```

Изход:
```
13
```

<details>
<summary>Solution</summary>

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    int number = 0;
    cout << "Insert a number: ";
    cin >> number;

    long long binaryNumberRes = 0;
    for (int i = 0; number != 0; i++) {
        int remainder = number % 2;
        binaryNumberRes += remainder * pow(10, i);
        number /= 2;
    }

    cout << binaryNumberRes;
    return 0;
}
```

</details>
