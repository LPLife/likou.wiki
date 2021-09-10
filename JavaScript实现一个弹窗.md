- 绝对定位
- getElementsByClassName：通过类名获取元素的节点，返回的是一个集合
- 当点击内部元素的时候，防止冒泡到父元素，触发关闭弹窗
- 阻止冒泡
  - 各大浏览器下：event.stopProPagation 阻止冒泡
  - ie浏览器： window.event.cancelBubble
- 阻止默认行为： 
  - 各大浏览器下：event.preventDefault
  - ie浏览器： window.event.returnValue = false;

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<style>
  * {
    margin: 0;
    padding: 0;
  }

  .content {
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    background: #ffffff;
    padding: 10px;
    border-radius: 9px;
    min-width: 120px;
    min-height: 100px;
  }

  .mark {
    position: fixed;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    opacity: .5;
    background: #000;
    z-index: 999;
    transition: all 0.3s;
    display: none;
  }

  button {
    width: 100px;
    height: 50px;
    margin: 40px auto 0;
    border: none;
    border-radius: 10px;
    color: #fff;
    background-color: #1e80ff;
    border-radius: 3px;
    display: block;
  }

  .close {
    position: absolute;
    right: 5px;
    top: -5px;
    font-size: 24px;
    color: #333;
  }

  .detail {
    text-align: center;
  }
</style>
<script>
  function openOrCloseDialog() {
    let obj = document.getElementsByClassName('mark')[0];
    let str = obj.style.display === 'block' ? 'none' : 'block';
    obj.style.display = str;
  }
  function stopBubble() {
    window.event ? window.event.cancelBubble = true : e.stopPropagation();
  }
</script>

<body>
  <div class="mark" onclick="openOrCloseDialog()">
    <div class="content" onclick="stopBubble()">
      <div class="close" onclick="openOrCloseDialog()">x</div>
      <div class="detail">
        <h3>title</h3>
        <p>hello</p>
      </div>
    </div>
  </div>
  <button onclick="openOrCloseDialog()">open Dialog</button>
</body>


</html>
```