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