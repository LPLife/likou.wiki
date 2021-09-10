- indexOf：返回某个指定的字符串值在字符串中首次出现的位置。
- substr：从起始索引号提取字符串中指定数目的字符。
- split：把字符串分割为字符串数组。


```JavaScript
function urlFormat(url) {
  let index = url.indexOf('?') + 1;
  let arr = url.substr(index).split('&'), arr_1 = [];
  for (let i = 0; i < arr.length; i++) {
    let [key, value] = arr[i].split('='), obj = {};
    obj[key] = value;
    arr_1.push(obj);
  }
  return arr_1;
}
```