<strong>How to log your msg in the console</strong>
```javascript

console.log("Hello World!");
console.log(`${varName} ${varName} - ${varName}`);

```

<strong>Strings</strong>
<br>
```javascript

const firstName = '';
const lastName = '';
const fullName = firstName + " " + lastName;
console.log();

```

<strong>Numbers</strong>
<br>
```javascript

let number1 = 25;
let number2 = 50;
console.log();

```

<strong>Boolean</strong>
<br>
```javascript

const isMarried = false;
const isActive = true;
const hasApartment = true;

```

<strong>Undefined</strong>
<br>
```javascript

const birthday;

```

<strong>Null</strong>
<br>
```javascript

const phone = null;

```

<strong>Functions</strong>
<br>
```javascript

// Function declaration
function printHelloWorld() {
console.log("Hello World");
}
// Function execution
printHelloWorld();

// Parametarized Function
function printHelloWorld(message) {
console.log(message);
}
// Function execution
printHelloWorld("Hello World");

// Parametarized Function - for loop
function printHelloWorld(message, repeat) {
for(var i = 0; i < repeat; i++) {
console.log(message);
}
}
// Function execution
printHelloWorld("Hello World 5 times", 5);
printHelloWorld("Hello World 10 times", 10);

// Parametarized Function - for loop with default repeat value
function printHelloWorld(message, repeat = 10) {
for(var i = 0; i < repeat; i++) {
console.log(message);
}
}
// Function execution
printHelloWorld("Hello World 5 times");
printHelloWorld("Hello World 10 times", 10);

// Assign function return value to variable
// Function declaration
function sum(number1, number2) {
const total = number1 + number2;
return total;
}
// Function execution
const total = sum(10, 20);
console.log(total);

// Function declaration
function substract(number1, number2) {
const total = number1 - number2;
return total;
}
// Function execution
console.log(substract(50, 20));

```

<strong>Arithmetic Operations</strong>
<br>
```javascript

const a = 20;
const b = 10;

// Addition
const sum = a + b;
console.log("SUM : ", sum);

// Subtraction
const substract = a - b;
console.log("Subtract : ", substract);

// Multiplification
const multiply = a * b;
console.log("Multiply : ", multiply);

// Devision
const divide = a / b;
console.log("Divide : ", devide);

// Modulus (Remainder)
const modulo = a % b;
console.log("Modulo : ", modulo);

// Exponentiation
// 20 * 10 (20 multiplies 10 times)
const exponentiation = a ** b;
//const exponentiation = Math.pow(a,b);
console.log("Exponentiation : ", exponentiation);

// After increment
const incrementAfter = a++;
console.log("IncrementAfter : ", incrementAfter);

// After decrement
const decrementAfter = a--;
console.log("DecrementAfter : ", decrementAfter);

// Before increment
const incrementBefore = ++a;
console.log("IncrementBefore : ", incrementBefore);

// Before decrement
const decrementBefore = --a;
console.log("DecrementBefore : ", decrementBefore);

```

<strong>Variables</strong>
<br>
```javascript

var - old syntax to define variables
Scope: function only
undefined - if variable is accessed before declaration 
console.log(name);
var name = 'TestName';

let - { }
scope: block only
ReferenceError - if variable is accessed before declaration
console.log(name);
let name = 'TestName';

const - once the value is assigned, it can't be re-asssign
scope: block only
ReferenceError - if variable is accessed before declaration
console.log(name);
const name = 'TestName';

```

<strong>Object</strong>
<br>
```javascript

const car = {
	brand: 'Honda',
	model: 'city',
	year: 2002,
	displayInfo: function() {
	console.log(`${this.brand} ${this.model} - ${this.year}`);
	}
}
// function execution
car.displayInfo();
car['displayInfo']();

// getting object value
car['brand'];

```

<strong>Class</strong>
<br>
```javascript

class Car {
brand = '';
model = '';
year = null;

// constructor
constructor(brand, model, year) {
this.brand = brand;
this.model = model;
this.year = year;
}

displayInfo() {
console.log(`${this.brand} ${this.model} - ${this.year}`);
}
}
// Create Car class instance
const car = new Car();
// setting up properties - not recommended
car.brand = 'Honda';
car.model = 'city';
car.year = 2002;

//OR
car.['brand'] = 'Honda';
car.['model'] = 'city';
car.['year'] = 2002;

// setting up properties in such manner, we need to have constructor define in our class
const car = new Car('Honda', 'city', 2002);
const car2 = new Car('Toyota', 'corolla', 2012);

```

<strong>Comparison operator</strong>
<br>
```javascript

// == : equal to
// === : equal to (strict)
// != : equal to
// !== : equal to (strict)
// > : greater than
// < : less than
// >= : greater than or equal to
// <= : less than or equal to
//test
8 == 8 : true
8 == 9 : false
8 <= 9 : true
9 != 8 : true
9 != 9 : false

// strict
8 == "8" : true
8 === "8" : false

```

<strong>If Else</strong>
<br>
```javascript

if (0 > 10) {
console.log('Zero is greater than Ten')
} else if (11 > 10) {
console.log('Eleven is greater than Ten')
} else {
console.log('This is else block')
}

```

<strong>Arrays</strong>
<br>
```javascript

const carBrands = ['Honda', 'Toyota'];
console.log(carBrands);
// length
console.log(carBrands.length);
// index
console.log(carBrands.[0]);
console.log(carBrands.[1]);
// Add
carBrands.push('Kia');
carBrands.push('Suzuki');
// remove (fromIndex, toIndex)
carBrands.splice(2, 1);

```

<strong>Iteration</strong>
<br>
```javascript

// for loop
for (let i = 0; i < 10; i++) {
console.log(i);
}
// while loop
let i = 0;
while (i < 10) {
console.log(i);
i++;
}
// for each loop
cars.forEach(function(car) {
car.displayInfo();
})

```
