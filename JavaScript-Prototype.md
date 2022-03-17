<strong>Issue of duplicate functions & duplicate line of code</strong>
<br>
```javascript

let employee = {
firstName: 'EmployeeFN',
lastName: 'EmployeeLN',
dob: 1990,
getFullName: function() {
return this.firstName + " " + this.lastName;
},
getAge: function() {
let age = new Date().getFullYear()-this.dob;
return age;
}
}

let manager = {
firstName: 'ManagerFN',
lastName: 'ManagerLN',
dob: 1950,
getFullName: function() {
return this.firstName + " " + this.lastName;
},
getAge: function() {
let age = new Date().getFullYear()-this.dob;
return age;
}
}
console.log(employee);
console.log(employee.getFullName());
console.log(employee.getAge());
console.log(manager);
console.log(manager.getFullName());
console.log(manager.getAge());

```

<strong>Solution:1 (in this solution properties not loaded when object loads) RECOMMENDED</strong>
<br>
```javascript

let commonFunction = {
getFullName: function() {
return this.firstName + " " + this.lastName;
},
getAge: function() {
let age = new Date().getFullYear()-this.dob;
return age;
}
}

let employee = {
firstName: 'EmployeeFN',
lastName: 'EmployeeLN',
dob: 1990,
}

let manager = {
firstName: 'ManagerFN',
lastName: 'ManagerLN',
dob: 1950,
}

employee.__proto__= commonFunction;
manager.__proto__= commonFunction;

console.log(employee);
console.log(employee.getFullName());
console.log(employee.getAge());
console.log(manager);
console.log(manager.getFullName());
console.log(manager.getAge());

```

<strong>Solution:2 (in this solution properties loads when object loads) NOT RECOMMENDED</strong>
<br>
```javascript

let commonFunction = {
getFullName: function() {
return this.firstName + " " + this.lastName;
},
getAge: function() {
let age = new Date().getFullYear()-this.dob;
return age;
}
}

let employee = {
firstName: 'EmployeeFN',
lastName: 'EmployeeLN',
dob: 1990,
getAge: commonFunction.getAge
}

let manager = {
firstName: 'ManagerFN',
lastName: 'ManagerLN',
dob: 1950,
getAge: commonFunction.getAge
}

console.log(employee);
console.log(employee.getFullName());
console.log(employee.getAge());
console.log(manager);
console.log(manager.getFullName());
console.log(manager.getAge());

```

<strong>How to create your own prototype</strong>
<br>
<strong>Add Prperty</strong>
```javascript

Object.prototype.sampleAppDataProperty = "This is sample App Data Property"
let x = {}
x.sampleAppDataProperty

```

<strong>Add Fucntion</strong>
```javascript

Object.prototype.sampleAppDataFunction = function() { return "This is sample App Data Function" }
let x = {}
x.sampleAppDataFunction()

```

<strong>Add String</strong>
```javascript

String.prototype.sampleAppDataString = "This is sample App Data String"
"Hello".sampleAppDataString

```

<strong>Create Custom String Function</strong>
```javascript

String.prototype.customeLength = function() { return this.length+2 }
let employee = {
firstName: 'EmployeeFN'
}
employee.firstName.length()
employee.firstName.customeLength()

```

<strong>Change by-defualt Property - NOT RECOMMENDED</strong>
```javascript

String.prototype.bold = function() { return "Bold has been changed" }
employee.firstName.bold()


```
