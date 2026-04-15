# ✅ booWho - Boolean Checker

A simple JavaScript function that checks whether a given value is a boolean primitive (`true` or `false`).

---

## 📌 Function Description

The function `booWho` takes one argument and:

- Returns `true` if the value is a boolean (`true` or `false`)
- Returns `false` for any other type

---

## 💻 Code

```javascript
function booWho(value) {
  return typeof value === "boolean";
}

console.log(booWho(true));        // true
console.log(booWho(false));       // true
console.log(booWho([1, 2, 3]));   // false
console.log(booWho([].slice));    // false
console.log(booWho({ a: 1 }));    // false
console.log(booWho(1));           // false
console.log(booWho(NaN));         // false
console.log(booWho("a"));         // false
console.log(booWho("true"));      // false
console.log(booWho("false"));     // false

🚀 How to Run
Save the file as booWho.js

Run using Node.js:
  node script.js

🎯 Purpose
Practice JavaScript functions
Understand typeof
Learn boolean type checking