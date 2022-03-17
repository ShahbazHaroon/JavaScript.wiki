<strong>Object - This will copy reference/memory location</strong>
<br>
```javascript

let obj = {
name: 'testObjectName'
};

let user = obj;
user.name = 'udpatedtestObjectName';
console.log(obj);

```

<strong>Variable - This will copy actual value</strong>
<br>
```javascript

let x = 'testVariableName';
let y = x;
y = 'udpatedtestVariableName';
console.log(x);

```

<strong>Shallow Copy (Solution - 1) - This will copy actual value</strong>
<br>
```javascript

let obj = {
name: 'testObjectName'
};

let user = Object.assign({}, obj);
user.name = 'udpatedtestObjectName';
console.log("Object value is ", obj);
console.log("User value is ", user);

```

<strong>Shallow Copy (Solution - 2) - This will copy actual value - Object De-structure</strong>
<br>
```javascript

let obj = {
name: 'testObjectName'
};

let user = {...obj}
user.name = 'udpatedtestObjectName';
console.log("Object value is ", obj);
console.log("User value is ", user);

```

<strong>Shallow Copy Issue - It only works for 1st level, not work for object within object</strong>
<br>
```javascript

let obj = {
name: 'testObjectName',
address: {
	city: 'Dallas',
	state: 'Texas'
}
};

let user = {...obj}
user.address.city = 'NewYork';
console.log("Object value is ", obj);

```

<strong>Deep Copy</strong>
<br>
```javascript

let obj = {
name: 'testObjectName',
address: {
	city: 'Dallas',
	state: 'Texas'
}
};

let user = JSON.parse(JSON.stringify(obj));
user.address.city = 'NewYork';
console.log("Object value is ", obj);
console.log("User value is ", user);

```

<strong>Deep Copy - It will not work if you have function or date</strong>
<br>
```javascript

let obj = {
name: 'testObjectName',
address: {
	city: 'Dallas',
	state: 'Texas'
},
getData() {
return "sample data from getData function"
}
};

let user = JSON.parse(JSON.stringify(obj));
user.address.city = 'NewYork';
console.log("Object value is ", obj);
console.log("User value is ", user);

```

<strong>Solution - lodash CDN or npm</strong>
<br>
```javascript

let obj = {
name: 'testObjectName',
address: {
	city: 'Dallas',
	state: 'Texas'
},
getData() {
return "sample data from getData function"
}
};

let user = _.cloneDeep(obj);
user.address.city = 'NewYork';
console.log("Object value is ", obj);
console.log("User value is ", user);

```
