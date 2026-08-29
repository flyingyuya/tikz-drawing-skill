## 基本操作

### 直线、矩形（正方形）

`\draw` 是 TikZ 中最常用的命令之一，使用此命令可以绘制一条直线，例如
```latex
\draw (0,0) -- (4,0);
```

利用线段并添加更多坐标，可以绘制一个正方形，例如
```latex
\draw (0,0) -- (4,0) -- (4,4) -- (0,4) -- (0,0);
% 但更推荐这种写法，可以创建封闭的图形：
% \draw (0,0) -- (4,0) -- (4,4) -- (0,4) -- cycle;
```

但以上两种写法并不好，还可以进一步简化代码：
```latex
\draw (0,0) rectangle (4,4);
```

想要设置顶点圆角，可以使用：
```latex
\draw [rounded corners] (0,0) rectangle (4,4);
```

### 圆、椭圆、弧

利用`circle`关键字可以绘制一个圆，例如绘制一个圆心在 (1,1)，半径为 1 的圆（注意半径值必须写在小括号之间）：
```latex
\draw (1,1) circle (1);
```

给出椭圆的重心和长轴长、短轴长，即可绘制一个椭圆。同样，长轴长和短轴长需要写在小括号之间，两者用`and`隔开：
```latex
\draw (1,1) ellipse (2 and 1);
```

利用`arc`关键字并给出相应角度可以绘制圆弧和椭圆弧。同样，角度值和半径（长轴长、短轴长）需要写在小括号之间，并且两者用`:`隔开：
```latex
% 四分之三的圆弧
\draw (1,1) arc (0:270:1);
% 四分之三的椭圆弧
\draw (6,1) arc (0:270:2 and 1);
```

### 抛物线、曲线

利用`parabola`关键字可以绘制抛物线：
```latex
\draw (5,1) parabola bend (6,0) (7,2);
```

其中，`bend`用来指定顶点为 (6,0)。想要标记重要的点可以使用`\filldraw`命令：
```latex
\draw (5,1) parabola bend (6,0) (7,2);
\filldraw (5,1) circle (.1)
(6,0) circle (.1)
(7,2) circle (.1);
```

利用`controls`关键字，同时把直线的`--`换成`..` ，就得到贝塞尔曲线。它需要至少一个控制点，每个控制点之间用`and`隔开：
```latex
\draw (0,0) .. controls (0,4) and (4,0) .. (4,4);
```

### 网格

使用`grid`关键字可以绘制网格：
```latex
\draw [step=1cm,gray,very thin] (-2,-2) grid (6,6);
```

其中，`step`指定网格步长（默认缺省步长为 1cm），`gray`指定颜色，`very thin`设置线条样式。想要去掉网格周围的外框线，可以像这样稍微裁剪一下尺寸：
```latex
\draw [step=1cm,gray,very thin] (-1.9,-1.9) grid (5.9,5.9);
```

### 箭头

一些常用的箭头绘制命令如下：
```latex
\draw [->] (0,0)--(9,0);
\draw [<-] (0,1)--(9,1);
\draw [<->] (0,2)--(9,2);
\draw [>->>] (0,3)--(9,3);
\draw [|<->|] (0,4)--(9,4);
```

### 坐标轴

有了箭头再加上节点标签（node）就可以绘制坐标轴，在`\draw`语句的末尾可以使用`node`关键字添加标签，其中`anchor`指定标签位置，花括号中指定标签名称：
```latex
\draw[thick,->] (0,0) -- (4.5,0) node[anchor=north west] {x axis};
\draw[thick,->] (0,0) -- (0,4.5) node[anchor=south east] {y axis};
```

想要为坐标轴添加刻度值，可以使用`\foreach`循环命令依次沿着坐标轴添加刻度和数字：
```latex
\foreach \x in {0,1,2,3,4}
   \draw (\x cm,1pt) -- (\x cm,-1pt) node[anchor=north] {$\x$};
\foreach \y in {0,1,2,3,4}
    \draw (1pt,\y cm) -- (-1pt,\y cm) node[anchor=east] {$\y$};
```

### 线型和线宽

线条的缺省宽度是0.4pt，线型是实线。一些常用的线型和线宽：
```latex
\draw [line width = 2pt] (0,0)--(9,0); % 加粗实线
\draw [dotted] (0,1)--(9,1); % 点状虚线
\draw [densely dotted] (0,2)--(9,2); % 较密的点状虚线
\draw [loosely dotted] (0,3)--(9,3); % 较疏的点状虚线
\draw [dashed] (0,4)--(9,4); % 线状虚线
\draw [densely dashed] (0,5)--(9,5); % 较密的线状虚线
\draw [loosely dashed] (0,6)--(9,6); % 较疏的线状虚线
```

### 颜色和填充

对于直线，直接在`\draw`命令后的选项中指定颜色即可，对于封闭的图形可以使用`\filldraw`命令的参数`draw`和`fill`来分别指定边框颜色和填充颜色：
```latex
\draw[red] (0,0) --(9,0);
\draw[green] (0,1) --(9,1);
\draw[blue] (0,2) --(9,2);
\filldraw[draw=blue!80,fill=blue!20] (14 ,1) circle (1);
```

`\filldraw`只能使用纯色填充，如果想要颜色渐变，可以更改为`\shade`命令，若还想添加边框可以使用`\shadedraw`命令：
```latex
\shade [left color=blue,right color=red] (0,0) rectangle (4,4); % 左右渐变，无边框
\shade [top color=blue,bottom color=red] (0,0) rectangle (4,4); % 上下渐变，无边框
\shadedraw [inner color=blue,outer color=red, draw=black] (0,0) rectangle (4,4); % 内外渐变，黑色边框
```

### 样式定义

利用`\tikzset`命令可以自定义一些样式，这有利于保证文章的图表样式的统一性，同时也可以简化代码的复杂度。可以在导言区定义一个样式，然后在正文部分调用它：
```latex
% 自定义样式 dline
\tikzset{
dline/.style ={color = blue, line width = 2pt}
}

\begin{document}

\begin{tikzpicture}
\draw[dline] (0,0) --(9,0); % 调用自定义样式 dline
\end{tikzpicture}

\end{document}
```

除了使用`\tikzset`命令定义样式，也可以在`tikzpicture`环境头部声明样式，此时该样式只对当前环境生效：
```latex
\begin{tikzpicture}[dline /. style ={line width =2pt}]
\draw[dline] (0,0) --(9,0);
\end{tikzpicture}
```

在实际操作中，可以同时使用两种方法，这样可以充分利用这两种方法的各自优势。例如，在导言区定义一些通用的全局样式，针对每个单独的图形环境再定义只在该环境才会用到的特殊样式。

### 图形变换

可以对图形对象进行一些变换操作，比如缩放(scale)、平移(shift)、倾斜(slant) 、旋转(rotate)、定点旋转(rotate around) 等。需要注意的是，如果两种操作同时进行，则它们存在先后顺序。例如
```latex
\draw (0,0) rectangle (2,2);
\draw[shift = {(3 ,0)}] (0,0) rectangle (2,2); % 整体向右平移 3 个单位
\draw[shift = {(0 ,3)}] (0,0) rectangle (2,2); % 整体向上平移 3 个单位
\draw[shift = {(0 ,-3)}] (0,0) rectangle (2,2); % 整体向下平移 3 个单位
\draw[shift = {(-3 ,0)}] (0,0) rectangle (2,2); % 整体向左平移 3 个单位
\draw[shift = {(3 ,3)}] (0,0) rectangle (2,2); % 整体向右上平移 3^(1/2) 个单位
\draw[shift = {(-3 ,3)}] (0,0) rectangle (2,2); % 整体向左上平移 3^(1/2) 个单位
\draw[shift = {(3 ,-3)}] (0,0) rectangle (2,2); % 整体向右下平移 3^(1/2) 个单位
\draw[shift = {(-3 ,-3)}] (0,0) rectangle (2,2); % 整体向左下平移 3^(1/2) 个单位
```

此外，还可以手动指定平移方向和平移距离。使用`xshift`进行水平平移；使用`yshift`进行竖直平移。需要注意的是，使用这种方法之后就不能使用相对坐标了，只能自定义平移距离：
```latex
\draw (0,0) rectangle (2,2);
\draw[xshift=100pt] (0,0) rectangle (2,2); % 整体向右平移 100pt
\draw[xshift=-100pt] (0,0) rectangle (2,2); % 整体向左平移 100pt
\draw[yshift=100pt] (0,0) rectangle (2,2); % 整体向上平移 100pt
\draw[yshift=-100pt] (0,0) rectangle (2,2); % 整体向下平移 100pt
```

缩放分为水平缩放、垂直缩放和整体缩放：若缩放值大于 1，则为放大：缩放值小于 1，则为缩小。
```latex
\draw (0,0) rectangle (2,2);
\draw[scale=0.5] (0,0) rectangle (2,2); % 整体缩小 0.5 倍
\draw[shift={(3,0)},yscale=1.5] (0,0) rectangle (2,2); % 向右平移 3 个单位后垂直放大 1.5 倍
\draw[shift={(-2 ,0)},xscale=0.5] (0,0) rectangle (2,2); % 向左平移 2 个单位后水平缩小 0.5 个倍
```

利用`rotate`参数可以对图形进行旋转，旋转角度大于 0 表示逆时针旋转相应角度，小于 0 表示顺时针旋转相应角度。需要注意的是，如果没有指定旋转点的位置，则默认是以起点所在位置进行旋转：
```latex
\draw (0,0) rectangle (2,2);
\draw[xshift=125pt ,rotate=45] (0,0) rectangle (2,2); % 向右平移 125pt 后以 (0,0) 点旋转 45 度
```

倾斜分为水平倾斜和垂直倾斜：
```latex
\draw (0,0) rectangle (2,2);
\draw[xshift=70pt ,xslant=1] (0,0) rectangle (2,2); % 水平倾斜 45°
\draw[yshift=70pt ,yslant=1] (0,0) rectangle (2,2); % 垂直倾斜 45°
```

定点旋转只需要在`rotate aroun`后面的`{}`中写上旋转的角度和指定点的坐标即可（同样之间用冒号隔开），旋转的方向与非定点旋转时的方向规定一致。
```latex
\draw (0,0) rectangle (2,2);
\draw[xshift=125pt,rotate=45] (0,0) rectangle (2,2); % 以起点位置旋转 45°
\draw[xshift=175pt,rotate around={45:(2,2)}] (0,0) rectangle (2,2); % 以 (2,2) 点旋转 45°
```
