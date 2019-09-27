### 1. 简介
用于显示简单样式文本

### 2. 属性
```
Text(
  "Hello world! I'm Jack. "*4, //字符串重复4次显示
  textAlign: TextAlign.left,  //文本应如何水平对齐。
  maxLines: 1, //最多显示1行
  overflow: TextOverflow.ellipsis, //超出1行在尾部显示省略号
  textScaleFactor: 1.5, //字体缩放
  textDirection: TextDirection.ltr,  //文本的方向性。
  style: TextStyle(
    color: Colors.blue, //与foreground二选其一
    foreground: Paint()..color = Colors.yellow, //与color二选其一
    fontSize: 18.0, //字体大小，模式14
    fontWeight: FontWeight.bold, //加粗
    fontStyle: FontStyle.italic, //斜体
    fontFamily: "Courier", //字体系列
    height: 1.2,  //文本的高度跨度，为字体大小的倍数。
    decoration:TextDecoration.underline, //文本装饰，eg、下划线
    decorationColor:Colors.yellow, //文本装饰颜色
    decorationStyle: TextDecorationStyle.dashed //文本装饰样式 eg、下划线为虚线
    background: new Paint()..color=Colors.yellow, //与backgroundColor二选其一
    backgroundColor: new Paint()..color= Colors.yellow, //与background二选其一
  ),
);
```