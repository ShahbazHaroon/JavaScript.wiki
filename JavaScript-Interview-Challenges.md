<strong>Error for let age, because it is calling before initializing, also if we change it to var, we will get undefined</strong>
<br>
```javascript

function sayHi() {
console.log(name);
console.log(age);
var name = 'Lydia';
let age = 21;
}
sayHi();

```
<strong>3 prints three times</strong>
<br>
```javascript

for (var i = 0; i < 3; i++) {
setTimeout(()=>console.log(i),1);
}

```

<strong>Answer is 30 and 200</strong>
<br>
```javascript

let temp = {
a:10,
b:20,
sum() {
return this.a + this.b;
},
multi() {
return this.a * this.b;
},
};
console.log(temp.sum())
console.log(temp.multi())

```

<strong>Answer is 1 and false</strong>
<br>
```javascript

console.log(+true);
console.log(!'abc');

```

<strong>All are valid</strong>
<br>
```javascript

const bird = {
size:'small',
};

const mouse = {
name: 'Mickey',
small: true,
};

```

<strong>Hello will print since it is updated</strong>
<br>
```javascript

let c = { greeting: 'Hey!'};
let d;
d = c;
c.greeting = 'Hello';
console.log(d.greeting);

```

<strong>true and false will print</strong>
<br>
```javascript

let a = 3;
let b = new Number(3);
console.log(a == b);
console.log(a === b);

```

<strong>An empty array will print { ... }</strong>
<br>
```javascript

let greeting;
greetign = {};
console.log(greetign);

```

<strong>12 will print</strong>
<br>
```javascript

function sum(a, b) {
return a + b;
}
sum(10, '2');

```

<strong>object will print with small o</strong>
<br>
```javascript

console.log(typeof [])

```

<strong>0 zero will print</strong>
<br>
```javascript

let x = 0;
console.log(x++);

```

<strong>105 will print in jsfiddle AND in Chrome error (Uncaught EvalError: Refused to evaluate a string as JavaScript because 'unsafe-eval' is not an allowed)</strong>
<br>
```javascript

console.log(eval('10*10+5'));

```

<strong>Check yourself</strong>
<br>
```javascript

<div onclick="console.log('div')">
<p onclick="console.log('p')">
Click here!
</p>
</div>

```

<strong>10 will print</strong>
<br>
```javascript

var num = 8;
var num = 10;
console.log(num);

```

<strong>{ a: "two" } will print</strong>
<br>
```javascript

const obj = {
a: 'one',
a: 'two'
};
console.log(obj);

```

<strong>1 2 4 will print</strong>
<br>
```javascript

for (let i = 1; i < 5; i++) {
if (i === 3) continue;
console.log(i);
}

```

<strong>0 zero will print</strong>
<br>
```javascript

(() => 0)();

```

<strong>string will print</strong>
<br>
```javascript

console.log(typeof typeof 1);

```

<strong>false will print</strong>
<br>
```javascript

console.log(true === 1);

```

<strong>["L", "y", "d", "i", "a"] will print</strong>
<br>
```javascript

let x = [...'Lydia'];
console.log(x);

```

<strong>"75" will print</strong>
<br>
```javascript

console.log(3+4+'5');

```

<strong>{ a: "three", b: "two" }</strong>
<br>
```javascript

cosnt obj = {
a: 'one',
b: 'two',
a: 'three'
};
console.log(obj);

```

<strong>"object" will print</strong>
<br>
```javascript

function getAge(...args) {
console.log(typeof args);
}
getAge(21);

```

<strong>'Hello Peter' will print</strong>
<br>
```javascript

let data = "Hello Peter, How are you";
data = data.substring(0,11)
console.log(data);

```

<strong>Print in Tabular format</strong>
<br>
```javascript

let data = {
name: 'Anil',
age: 25,
city: 'Noida'
}
console.table(data);

```
