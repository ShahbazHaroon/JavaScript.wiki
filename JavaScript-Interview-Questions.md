<strong>#1: Print numbers from 1 to 10</strong>
<br>
```javascript

for(var i = 1; i <= 10; i++) {
    console.log(i);
}

```

<strong>#2: Print the odd numbers less than 100</strong>
<br>
```javascript

for(var i = 1; i <= 100; i += 2) {
    console.log(i);
}

```

<strong>#3: Print the multiplication table with 7</strong>
<br>
```javascript

for(var i = 1; i <= 10; i++) {
    var row = "7 * " + i + " = " + 7 * i;
    console.log(row);
}

```

<strong>#4: Print all the multiplication tables with numbers from 1 to 10</strong>
<br>
```javascript

for(var i = 1; i <= 10; i++) {
    printMultiplicationTable(i);
    console.log("");
}
function printMultiplicationTable(n) {
    for(var i = 1; i <= 10; i++) {
        var row = n + " * " + i + " = " + n * i;
        console.log(row);
    }
}

```

<strong>#5: Calculate the sum of numbers from 1 to 10</strong>
<br>
```javascript

var sum = 0;
for(var i = 1; i <= 10; i++) {
    sum += i;
}
console.log(sum);

```

<strong>#6: Calculate 10!</strong>
<br>
```javascript

var prod = 1;
for(var i = 1; i <= 10; i++) {
    prod *= i;
}
console.log(prod)

```

<strong>#7: Calculate the sum of odd numbers greater than 10 and less than 30</strong>
<br>
```javascript

var sum = 0;
for(var i = 11; i <= 30; i += 2) {
    sum += i;
}
console.log(sum);

```

<strong>#8: Create a function that will convert from Celsius to Fahrenheit</strong>
<br>
```javascript

function celsiusToFahrenheit(n) {
    return n * 1.8 + 32;
}
var r = celsiusToFahrenheit(20);
console.log(r);

```

<strong>#9: Create a function that will convert from Fahrenheit to Celsius</strong>
<br>
```javascript

function fahrenheitToCelsius(n) {
    return (n - 32) / 1.8;
}
var r = fahrenheitToCelsius(68);
console.log(r);

```

<strong>#10: Calculate the sum of numbers in an array of numbers</strong>
<br>
```javascript

function sumArray(ar) {
    var sum = 0;
    for(var i = 0; i < ar.length; i++) {
        sum += ar[i];
    }
    return sum;
}
var ar = [2, 3, -1, 5, 7, 9, 10, 15, 95];
var sum = sumArray(ar);
console.log(sum);

```

<strong>#11: Calculate the average of the numbers in an array of numbers</strong>
<br>
```javascript

function averageArray(ar) {
    var n = ar.length;
    var sum = 0;
    for(var i = 0; i < n; i++) {
        sum += ar[i];
    }
    return sum / n;
}
var ar = [1, 3, 9, 15, 90];
var avg = averageArray(ar);
console.log("Average: ", avg);

```

<strong>#12: Create a function that receives an array of numbers and returns an array containing only the positive numbers</strong>
<br>
<strong>Solution 1:</strong>
<br>
```javascript

function getPositives(ar) {
    var ar2 = [];
    for(var i = 0; i < ar.length; i++) {
        var el = ar[i];
        if (el >= 0) {
            ar2.push(el);
        }
    }
    return ar2;
}
var ar = [-5, 10, -3, 12, -9, 5, 90, 0, 1];
var ar2 = getPositives(ar);
console.log(ar2);

```

<strong>Solution 2:</strong>
<br>
```javascript

function getPositives(ar) {
    var ar2 = [];
    for(var el of ar) {
        if (el >= 0) {
            ar2.push(el);
        }
    }
    return ar2;
}
var ar = [-5, 10, -3, 12, -9, 5, 90, 0, 1];
var ar2 = getPositives(ar);
console.log(ar2);

```

<strong>Solution 3:</strong>
<br>
```javascript

function getPositives(ar) {
    return ar.filter(el => el >= 0);
}
var ar = [-5, 10, -3, 12, -9, 5, 90, 0, 1];
var ar2 = getPositives(ar);
console.log(ar2);

```


<strong>#13: Find the maximum number in an array of numbers</strong>
<br>
```javascript

function findMax(ar) {
    var max = ar[0];
    for(var i = 0; i < ar.length; i++) {
        if (ar[i] > max) {
            max = ar[i];
        }
    }
    return max;
}
var ar = [-5, 10, -3, 12, -9, 5, 90, 0, 1];
var max = findMax(ar);
console.log("Max: ", max);

```

<strong>#14: Print the first 10 Fibonacci numbers without recursion</strong>
<br>
```javascript

var f0 = 0;
console.log(f0);

var f1 = 1;
console.log(f1);

for(var i = 2; i < 10; i++) {
    var fi = f1 + f0;
    console.log(fi);

    f0 = f1;
    f1 = fi;
}

```

<strong>#15: Create a function that will find the nth Fibonacci number using recursion</strong>
<br>
```javascript

function findFibonacci(n) {
    if (n == 0)
        return 0;

    if (n == 1)
        return 1;

    return findFibonacci(n - 1) + findFibonacci(n - 2);
}

var n = findFibonacci(10);
console.log(n);

```

<strong>#16: Create a function that will return a Boolean specifying if a number is prime</strong>
<br>
```javascript

function isPrime(n) {
    if (n < 2)
        return false;

    if (n == 2)
        return true;

    var maxDiv = Math.sqrt(n);

    for(var i = 2; i <= maxDiv; i++) {
        if (n % i == 0) {
            return false;
        }
    }
    return true;
}

console.log(2, " is prime? ", isPrime(2));
console.log(3, " is prime? ", isPrime(3));
console.log(4, " is prime? ", isPrime(4));
console.log(5, " is prime? ", isPrime(5));
console.log(9, " is prime? ", isPrime(9));

```

<strong>#17: Calculate the sum of digits of a positive integer number</strong>
<br>
```javascript

function sumDigits(n) {
    var s = n.toString();
    var sum = 0;

    for(var char of s) {
        var digit = parseInt(char);
        sum += digit;
    }
    return sum;
}
var sum = sumDigits(1235231);
console.log("Sum: ", sum);

```