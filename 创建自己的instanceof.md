* ### Object.getPrototypeOf(object):方法返回指定对象的原型
* ### prototype:函数特有的属性
* ### __proto__是每个对象都有的属性，可称为构造器的原型，函数也是一个对象
* ### __proto__（隐式原型）与prototype（显式原型）
* ### 隐式原型指向创建这个对象的函数(constructor)的prototype
* ### 显式原型的作用：用来实现基于原型的继承与属性的共享。
* ### 隐式原型的作用：构成原型链，同样用于实现基于原型的继承。举个例子，当我们访问obj这个对象中的x属性时，如果在obj中找不到，那么就会沿着__proto__依次查找。
* ### 参考 [prototype和__proto__](https://www.zhihu.com/question/34183746)
```Javascript
function myinstanceof (target, origin) {
  if (typeof target !== 'object' || target === null) {
    return;
  }
  let proto = Object.getPrototypeOf(target)
  while (proto) {
    if (proto === origin.prototype) {
      return true;
    }
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}
```