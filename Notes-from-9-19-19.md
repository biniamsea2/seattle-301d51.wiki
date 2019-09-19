ForEach: Loops through an array.
Map: Makes a new array.
Filter: Also makes a new array, will produce what you want.
Reduce: Can turn an array into anything. If you don't set answerSoFar to 0 then it will default to the first number.

Example for reduce:
const strings = ['abc', 'bc', 'eight', 'h', 'hello'];

let shortest = strings.reduce((answerSoFar, value)=>{
  if (value.length < answerSoFar.length){
    answerSoFar = value;
  }
  return answerSoFar;
},)
console.log(shortest)


**Refactoring **code notes:
1) create the file, put the stuff in there
2) go to you main.js file, you need to require it. So, you put "const Person = require('./person);" at the top.
3) have to make it export on the new file at the bottom "module.exports = Person;" can only do one export on each file, so if you have multiple functions you must create new files for each constructor.
4) run the file on ubuntu:  (node "name of the file") this will run what is there.

**your app.js can take multiple files.







