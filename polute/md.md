### Prototype Pollution
1. Opening
- Nhiều lỗ hổng bảo mật liên quan tới Javascript
- Gây lỗi hệ thống, ảnh hưởng tới rất nhiều thư viện npm
- Gây mất an toàn thông tin người dùng
- Một vài lỗi js: XSS dom-based, JS injection, ...

2. Prototype

DEF:

Prototype Pollution là một loại lỗ hổng bảo mật phổ biến trong JavaScript (đặc biệt trong Node.js và các ứng dụng web dùng thư viện JS), xảy ra khi kẻ tấn công có thể thay đổi Object.prototype hoặc prototype của các đối tượng khác thông qua dữ liệu đầu vào không được kiểm soát.

Prototye chain:

Tất cả object trong javascript đều có một liên kết gọi tới prototype.

bắt đầu chain:

Khi truy cập thuộc tính của một object, javascript sẽ tìm thuộc tính của object đó,
Nếu object đó chưa có thuộc tính, js sẽ tìm sang prototype của object, nếu prototype vẫn không tồn tại thì js sẽ tìm prototype trong prototype của object cho tới khi gặp null.

```js
const animal = {
  eats: true
};

const dog = Object.create(animal);
dog.barks = true;

console.log(dog.barks); // true (tìm thấy trực tiếp trong dog)
console.log(dog.eats);  // true (tìm qua prototype: animal)
console.log(dog.toString); // tìm thấy trong Object.prototype

```

Prototype chain create func:

```js
function Person(name) { // khởi tạo constructor func
  this.name = name;
}

Person.prototype.sayHi = function () {
  console.log("Hi, I'm " + this.name);
};

const bob = new Person("Bob"); // tạo ra object rỗng liên gán property của Person
bob.sayHi(); // hoạt động vì sayHi nằm trong prototype của Person
```
example:
```img
 bob
  ├── name: "Bob"
  └── __proto__ → Person.prototype
                      ├── sayHi()
                      └── __proto__ → Object.prototype
                                              └── __proto__ → null
```
DIFF: 

Prototype và __proto__

Prototype : 
-   chỉ có func (contructor, class)
-   
__proto__ :
-   Khởi tạo cùng object
-   Nó trỏ đến prototype mà object sẽ dùng để kế thừa

```js
const animal = { eats: true };
const dog = Object.create(animal); // object.create liên kết object dog (vừa khởi tạo) tới lớp cha animal
```
```js
dog.__proto__.__proto__ === Object.prototype // true

```
nếu khởi tạo `const dog = {}` thì lúc này, dog có __proto__ những không trỏ tới animal mà trỏ tới Object.prototype. 

Khai báo:

{}(object literal) trỏ tới Object.prototype
new Object() trỏ tới Object.prototype
Object.create(animal) trỏ tới animal.prototype


Object.prototype:

- Cuối cùng trong chain vì Object.prototype == null
- Khi JS không tìm được method trong Object.prototype trả về Type Err

### Polute

- Theo tính chất, JS dựa trên prototype-inheritance.
- Ảnh hưởng tới nhiều thư viện npm = > supplies chain attack = > ảnh hưởng tới rất nhiều dự án

Polute xảy ra khi nào? Khi attack ghi đè thuộc tính vào prototype

Xảy ra khi merge object từ user input vào object cấu hình bằng các hàm Object.asign, __.merge, $extend

cho phép người dùng gửi dữ liệu json với các key nhạy cảm như: __proto__, prototype, constructor

Không lọc các key cho phép inheritance chain của js

### Result
- Logic Bypass
- DoS
- supplies chain

### lab

