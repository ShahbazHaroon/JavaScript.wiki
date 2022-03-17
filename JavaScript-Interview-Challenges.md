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