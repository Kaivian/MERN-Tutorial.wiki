# 🧩 Giới thiệu về JavaScript Cơ Bản

## 1. JavaScript là gì?

**JavaScript (JS)** là ngôn ngữ lập trình được sử dụng phổ biến nhất để:
- Tạo **tương tác động** cho website.
- Xây dựng **frontend** (React, Vue, Angular) và **backend** (Node.js).
- Là ngôn ngữ **đa nền tảng** – chạy được cả trên trình duyệt và máy chủ.

⚡ **Tính chất nổi bật:**
- Ngôn ngữ **thông dịch**, **dynamically typed**.
- Hỗ trợ **lập trình hướng đối tượng**, **bất đồng bộ**, **functional programming**.
- Có **hệ sinh thái khổng lồ** (npm, frameworks, tools, libraries).

---

## 2. Biến và Hằng trong JavaScript

### Khai báo biến
Có 3 từ khóa khai báo: `var`, `let`, `const`.

| Từ khóa | Phạm vi (Scope) | Có thể gán lại | Có thể khai báo lại | Ghi chú |
|----------|-----------------|----------------|----------------------|---------|
| `var` | Function scope | ✅ | ✅ | Cũ, tránh dùng |
| `let` | Block scope | ✅ | ❌ | Dùng phổ biến |
| `const` | Block scope | ❌ | ❌ | Dùng cho hằng số |

### Ví dụ:
```js
var name = "Kaivian"; // function-scope
let age = 22;         // block-scope
const PI = 3.14159;   // constant

age = 23; // OK
// PI = 3.15; ❌ Error: Assignment to constant variable
```

---

## 3. Kiểu Dữ Liệu (Data Types)

### Hai nhóm chính:
- **Primitive types (nguyên thủy):**: `string`, `number`, `boolean`
  - 
  - 
  - `null`
  - `undefined`
  - `symbol`
  - `bigint`

- **Non-primitive (tham chiếu):**
  - `object`
  - `array`
  - `function`

### Ví dụ:
```js
let name = "Kaivian";    // string
let age = 22;            // number
let isStudent = true;    // boolean
let score = null;        // null
let city;                // undefined
let person = { name: "Kai", age: 22 }; // object
let numbers = [1, 2, 3]; // array
```

📘 **Lưu ý:**  
JS là *loosely typed* → biến có thể thay đổi kiểu tại runtime.
```js
let x = 10;  // number
x = "hello"; // giờ là string
```

---

## 4. Toán Tử trong JavaScript

### Toán tử số học
| Toán tử | Ý nghĩa | Ví dụ |
|----------|----------|--------|
| `+` | Cộng | `5 + 2 = 7` |
| `-` | Trừ | `5 - 2 = 3` |
| `*` | Nhân | `5 * 2 = 10` |
| `/` | Chia | `5 / 2 = 2.5` |
| `%` | Chia lấy dư | `5 % 2 = 1` |
| `**` | Lũy thừa | `2 ** 3 = 8` |

### Toán tử gán
`=`, `+=`, `-=`, `*=`, `/=`, `%=`
```js
let x = 5;
x += 2; // x = x + 2 → 7
```

### Toán tử so sánh
| Toán tử | Ý nghĩa | Kết quả |
|----------|----------|----------|
| `==` | So sánh bằng (ép kiểu) | `5 == "5"` → true |
| `===` | So sánh bằng (ko ép kiểu) | `5 === "5"` → false |
| `!=` | Khác (ép kiểu) |  |
| `!==` | Khác (ko ép kiểu) |  |
| `>` `<` `>=` `<=` | So sánh số |  |

### Toán tử logic
| Toán tử | Ý nghĩa | Ví dụ |
|----------|----------|--------|
| `&&` | AND | `true && false` → false |
| `||` | OR | `true || false` → true |
| `!` | NOT | `!true` → false |

### Toán tử ba ngôi (Ternary)
```js
let age = 18;
let status = age >= 18 ? "Adult" : "Minor";
console.log(status); // "Adult"
```

### Toán tử nullish coalescing (??)
```js
let name = null;
console.log(name ?? "Guest"); // "Guest"
```

---

## 5. Cấu Trúc Điều Khiển

### If...Else
```js
let score = 85;

if (score >= 90) {
  console.log("Xuất sắc");
} else if (score >= 75) {
  console.log("Khá");
} else {
  console.log("Trung bình");
}
```

### Switch...Case
```js
let day = 3;
switch (day) {
  case 1: console.log("Thứ Hai"); break;
  case 2: console.log("Thứ Ba"); break;
  case 3: console.log("Thứ Tư"); break;
  default: console.log("Không xác định");
}
```

### Vòng lặp
#### For
```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

#### While
```js
let i = 0;
while (i < 3) {
  console.log(i);
  i++;
}
```

#### For...of / For...in
```js
const arr = [10, 20, 30];
for (let num of arr) {
  console.log(num); // Duyệt giá trị
}

const obj = { a: 1, b: 2 };
for (let key in obj) {
  console.log(key, obj[key]); // Duyệt key và value
}
```

---

## 6. Hàm (Function) trong JavaScript

### Khai báo hàm
```js
function greet() {
  console.log("Hello, world!");
}
greet();
```

### Hàm có tham số và giá trị trả về
```js
function add(a, b) {
  return a + b;
}
console.log(add(3, 4)); // 7
```

### Biểu thức hàm (Function Expression)
```js
const multiply = function(a, b) {
  return a * b;
};
console.log(multiply(2, 5)); // 10
```

### Arrow Function (ES6)
```js
const subtract = (a, b) => a - b;
console.log(subtract(10, 4)); // 6
```

### Default Parameter
```js
function sayHello(name = "Guest") {
  console.log(`Hello, ${name}!`);
}
sayHello(); // Hello, Guest!
```

---

## 7. 🧠 Tổng Kết

| Chủ đề | Kiến thức chính | Ghi nhớ |
|---------|------------------|----------|
| Biến & Hằng | `let`, `const` thay cho `var` | Giới hạn phạm vi rõ ràng |
| Kiểu dữ liệu | Primitive & Object | JS động, có thể thay đổi kiểu |
| Toán tử | `===` ưu tiên hơn `==` | Tránh lỗi ép kiểu ngầm |
| Cấu trúc điều khiển | `if`, `switch`, `for`, `while` | Biết chọn đúng loại vòng lặp |
| Hàm | `function`, arrow function | Arrow function ngắn gọn hơn |

---

## 📘 Ví dụ Tổng Hợp

```js
// Tính trung bình điểm sinh viên
const calcAverage = (scores) => {
  let total = 0;
  for (let s of scores) total += s;
  return total / scores.length;
};

const students = [
  { name: "Lan", scores: [8, 9, 10] },
  { name: "Minh", scores: [6, 7, 8] },
];

for (let s of students) {
  console.log(`${s.name} có điểm TB: ${calcAverage(s.scores)}`);
}
```

**Kết quả:**
```
Lan có điểm TB: 9
Minh có điểm TB: 7
```

---

> ✨ **Tip:**  
> Khi học JavaScript, hãy luôn chạy thử code trong **Console (F12)** hoặc **Node.js REPL** để quan sát trực tiếp kết quả.  
> Trải nghiệm thực tế là cách nhanh nhất để hiểu ngôn ngữ này.
