<strong>#1: Print numbers from 1 to 10</strong>
<br>
```javascript

for(var i = 1; i <= 10; i++) {
    console.log(i);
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