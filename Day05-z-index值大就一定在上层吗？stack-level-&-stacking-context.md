# z-index值大就一定在上层吗？



**demo1：no stacking context**

![](https://scarsu.oss-cn-shanghai.aliyuncs.com/picgo20200930182446.png)     

`demo1中，float盒子的z-index是99，远比inline-block盒子的-99大，但是仍然显示在下层。`

------

**demo2：stacking context**

![](https://scarsu.oss-cn-shanghai.aliyuncs.com/picgo20200930182500.png)     

`demo2，因为两个盒子都有了opacity属性，形成了堆叠上下文 ，因此属于level7,会比较z-index值。`



## stack level & z-index & stacking context

[W3C文档](https://www.w3.org/TR/CSS2/visuren.html#propdef-z-index)

在CSS 2.1中，每个box都有一个三维位置。
除了它们的水平和垂直位置之外，盒子还有“z-axis - z轴”方向的维度。
z轴位置决定了box在垂直方向的顺序。

- stacking context：层叠上下文
- stack level：层叠顺序



**对于一个定位的box, 'z-index' 属性声明了:**
box在当前stacking context中的stack level
box是否建立了一个stacking context.



`demo1中，float盒子的z-index是99，远比inline-block盒子的-99大，但是仍然显示在下层。`



**根据W3C的文档，真正决定z轴顺序的是stack level，共有以下几层：**

1. 形成堆叠上下文环境的元素的背景与边框
2. 拥有负 z-index 的子堆叠上下文元素 （负的越高越堆叠层级越低）
3. 正常流式布局，非 inline-block，无 position 定位（static除外）的子元素
4. 无 position 定位（static除外）的 float 浮动元素
5. 正常流式布局， inline-block元素，无 position 定位（static除外）的子元素（包括 display:table 和 display:inline ）
6. 拥有 z-index:0 的子堆叠上下文元素
7. 拥有正 z-index: 的子堆叠上下文元素（正的越低越堆叠层级越低）

level层级越大，显示在越上层。

`上述demo1，属于level4和5比较，因此float盒子不论z-index多大，始终都在下层`

`上述demo2，因为两个盒子都有了opacity属性，形成了堆叠上下文 ，因此属于level7,会比较z-index值。`



**如何形成堆叠上下文：**

- 根元素 (HTML),
- z-index 值不为 "auto"的 绝对/相对定位，
- 一个 z-index 值不为 "auto"的 flex 项目 (flex item)，即：父元素 display: flex|inline-flex，
- opacity 属性值小于 1 的元素（参考 the specification for opacity），
- transform 属性值不为 "none"的元素，
- mix-blend-mode 属性值不为 "normal"的元素，
- filter值不为“none”的元素，
- perspective值不为“none”的元素，
- isolation 属性被设置为 "isolate"的元素，
- position: fixed
- 在 will-change 中指定了任意 CSS 属性，即便你没有直接指定这些属性的值
- -webkit-overflow-scrolling 属性被设置 "touch"的元素