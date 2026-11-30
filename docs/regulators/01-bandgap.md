# 第1章 带隙基准原理

本章对应视频：[集成稳压电路（二）：带隙电压基准](https://www.bilibili.com/video/BV19F4m1c72Y)

三端稳压器和TL431的输出电压都要跟一个内部的参考电压比较，参考电压随温度漂移多少，输出电压就跟着漂移多少。
这个参考电压由带隙基准（bandgap reference，也称能隙基准）产生，后面几章分析的几颗芯片都是如此。
本章先讲带隙基准的原理和定量计算，再看Widlar和Brokaw两种经典电路，最后谈一阶补偿剩下的弯曲。
后面各章分析具体芯片时，都会回到本章的公式。

## 1.1 基本思路

三极管的发射结是一个PN结，给它一个恒定的电流，它的正向压降 $V_\mathrm{BE}$ 随温度升高而下降，每升高1 °C大约下降2 mV。
这个负温度系数相当稳定，线性也好，好到可以拿PN结当温度计用。
要得到一个不随温度变化的电压，最直接的想法是再找一个温度系数为+2 mV/°C的电压，与 $V_\mathrm{BE}$ 相加，两者的温漂就抵消了。

[图1-1](#fig-gray-meyer)是Gray等人的模拟集成电路教材里的示意图[^gray]。
正温度系数的电压来自热电压 $V_\mathrm{T}=kT/q$，它与绝对温度成正比，温度系数约为+0.085 mV/°C。
这比 $V_\mathrm{BE}$ 的 $-2$ mV/°C小得多，所以要先乘以一个倍数 $M$ 再与 $V_\mathrm{BE}$ 相加：

<span id="eq-concept"></span>
$$
V_\mathrm{OUT} = V_\mathrm{BE(on)} + M V_\mathrm{T}, \qquad M \approx \frac{2\ \mathrm{mV/°C}}{0.085\ \mathrm{mV/°C}} \approx 23.5
\tag{1-1}
$$

<figure id="fig-gray-meyer" markdown="1">
![图1-1](img/ch1/gray-meyer-fig4-44.png){: style="width: 832px"}
<figcaption markdown="1">图1-1　带隙基准的思路：$V_\mathrm{BE}$ 与 $M$ 倍的 $V_\mathrm{T}$ 相加（Gray、Hurst、Lewis、Meyer《Analysis and Design of Analog Integrated Circuits》第316页Figure 4.44）</figcaption>
</figure>

按 $k/q$ 的精确值算，这个倍数是23.2（第1.2节），它在后面还会出现：$10\ln 10\approx 23.03$。
带隙基准电路里常能看到两个10倍的关系，原因就在这里，第1.2节有具体的计算。

!!! aside ""
    这个倍数各书记法不一，有的写 $M$，有的写 $N$，一般不写 $K$，因为 $k$ 已经是玻尔兹曼常数了。
    本文把乘在 $V_\mathrm{T}$ 上的总倍数记作 $M$，把电路里由电阻比带来的放大倍数记作 $N$，两者的关系到第1.3节再谈。

[图1-2](#fig-camenzind)换了一个角度画同一件事，出自555定时器的设计者Hans Camenzind的《Designing Analog Chips》[^camenzind]。
红线是 $V_\mathrm{BE}$，随温度下降；绿线是 $n$ 倍的 $\Delta V_\mathrm{BE}$，随温度上升；两者相加得到黑线，约1.2 V，是一条水平线。
把红线向左延长到绝对零度，它与纵轴交在1.2 V附近，这正是黑线的高度。
换句话说，补偿好的带隙基准输出的就是 $V_\mathrm{BE}$ 外推到0 K的值，也就是硅的带隙电压，“带隙基准”由此得名。
$n$ 取大了，黑线向右上倾斜，温度系数为正；取小了则为负。

<figure id="fig-camenzind" markdown="1">
![图1-2](img/ch1/camenzind-fig7-2.png){: style="width: 471px"}
<figcaption markdown="1">图1-2　带隙基准的原理：$V_\mathrm{BE}$ 加上 $n\Delta V_\mathrm{BE}$（Camenzind《Designing Analog Chips》Fig. 7-2）</figcaption>
</figure>

那么随温度上升的电压从哪里来？
芯片上现成的只有三极管，三极管提供的 $V_\mathrm{BE}$ 都是负温度系数。
诀窍在于，$V_\mathrm{BE}$ 随温度下降的斜率与电流有关：让两个三极管通过不同的电流，它们的 $V_\mathrm{BE}$ 之差 $\Delta V_\mathrm{BE}$ 就随温度升高而增大。
于是带隙基准分三步：用两个 $V_\mathrm{BE}$ 相减得到 $\Delta V_\mathrm{BE}$，把它放大 $N$ 倍，再与另一个 $V_\mathrm{BE}$ 相加。
负温度系数和正温度系数都取自同一种器件，这是带隙基准巧妙的地方。

## 1.2 定量计算

### 热电压

热电压的定义是

<span id="eq-vt"></span>
$$
V_\mathrm{T} = \frac{kT}{q}
\tag{1-2}
$$

其中 $T$ 是热力学温度，$k=1.380\,649\times10^{-23}$ J/K是玻尔兹曼常数，$q=1.602\,176\,634\times10^{-19}$ C是元电荷。
2019年国际单位制修订以后，这两个常数都是定义出来的精确值。
0 °C是273.15 K，27 °C时 $V_\mathrm{T}\approx 25.86$ mV。

!!! aside ""
    本文的“室温”取27 °C而不是25 °C，因为SPICE默认的标称温度（TNOM）是27 °C，即300.15 K。
    仿真里的器件参数都是在这个温度下给出的，手算也用这个温度，两边才好对照。
    25 °C时 $V_\mathrm{T}\approx 25.69$ mV，差别不大。

$V_\mathrm{T}$ 与 $T$ 成正比，是一条过原点的直线，斜率为

<span id="eq-dvt"></span>
$$
\frac{\mathrm{d}V_\mathrm{T}}{\mathrm{d}T} = \frac{k}{q} \approx 86.2\ \mathrm{μV/K}
\tag{1-3}
$$

温度变化100 °C，$V_\mathrm{T}$ 只变8.62 mV。
PN结约 $-2$ mV/°C的温度系数是它的 $2/0.0862\approx 23.2$ 倍，与第1.1节的估算一致，而 $10\ln 10\approx 23.03$，两者相差不到1%。

### $V_\mathrm{BE}$ 与电流

按照Ebers-Moll模型，三极管正向工作时

<span id="eq-vbe"></span>
$$
I_\mathrm{E} = I_\mathrm{S}\left(e^{V_\mathrm{BE}/V_\mathrm{T}} - 1\right) \approx I_\mathrm{S}\, e^{V_\mathrm{BE}/V_\mathrm{T}},
\qquad
V_\mathrm{BE} = V_\mathrm{T} \ln\frac{I_\mathrm{E}}{I_\mathrm{S}}
\tag{1-4}
$$

$I_\mathrm{S}$ 是反向饱和电流，数值很小，常用fA作单位（1 fA = $10^{-15}$ A，是pA的千分之一）。
下表是按[式(1-4)](#eq-vbe)算出的27 °C时的 $V_\mathrm{BE}$：

| $I_\mathrm{E}$ | $I_\mathrm{S}$ = 10 fA | 1 fA | 0.1 fA |
|---|---|---|---|
| 0.1 mA | 596 mV | 655 mV | 715 mV |
| 1 mA | 655 mV | 715 mV | 774 mV |
| 10 mA | 715 mV | 774 mV | 834 mV |

$V_\mathrm{BE}$ 只取决于 $I_\mathrm{E}/I_\mathrm{S}$ 这个比值，所以这张表是对称的：0.1 mA、1 fA与1 mA、10 fA都是655 mV，其余同理。
$I_\mathrm{E}$ 每增大10倍，$V_\mathrm{BE}$ 增加 $V_\mathrm{T}\ln 10\approx 59.6$ mV，这符合直觉。
反过来，$I_\mathrm{S}$ 每增大10倍，$V_\mathrm{BE}$ 就减小约60 mV，这一点注意的人不多。
用分立三极管时这没什么用，因为我们只能调 $I_\mathrm{E}$，调不了 $I_\mathrm{S}$。
集成电路就不一样了：$I_\mathrm{S}$ 与发射结的面积成正比，设计者把某个三极管的面积做成别人的10倍，就相当于把它的 $I_\mathrm{S}$ 乘以10。

公式与SPICE仿真对得上。
把NPN管的 $I_\mathrm{S}$ 设为1 fA，基极与集电极短接当二极管用，通入1 mA电流，仿真得到714.4 mV，按[式(1-4)](#eq-vbe)算得714.7 mV。[^is-default]
差的0.3 mV来自基极电流：SPICE模型里 $I_\mathrm{S}$ 决定的是集电极电流，默认 $\beta=100$，1 mA里只有100/101 mA流过集电极，$V_\mathrm{BE}$ 因此低 $V_\mathrm{T}\ln(101/100)\approx 0.26$ mV。
[式(1-4)](#eq-vbe)里的 $I_\mathrm{E}$ 严格说应当是 $I_\mathrm{C}$，本文多数时候忽略基极电流，不区分两者。

### $\Delta V_\mathrm{BE}$ 与面积

两个三极管分别通以电流 $I_1$、$I_2$，它们的 $V_\mathrm{BE}$ 之差为

<span id="eq-dvbe"></span>
$$
\Delta V_\mathrm{BE}
= V_\mathrm{T} \ln\frac{I_1}{I_\mathrm{S1}} - V_\mathrm{T} \ln\frac{I_2}{I_\mathrm{S2}}
= V_\mathrm{T} \ln\frac{I_1}{I_2} \qquad (I_\mathrm{S1} = I_\mathrm{S2})
\tag{1-5}
$$

两管的电流之比固定时，$\Delta V_\mathrm{BE}$ 与 $V_\mathrm{T}$ 成正比，也就与绝对温度成正比，所以这种电压叫PTAT（proportional to absolute temperature）电压。
电流比为10时，27 °C下 $\Delta V_\mathrm{BE}=V_\mathrm{T}\ln 10\approx 59.6$ mV，温度系数为 $(k/q)\ln 10\approx 0.198$ mV/°C。
这离2 mV/°C还差10倍，所以要把 $\Delta V_\mathrm{BE}$ 再放大10倍左右，合起来正是 $10\ln 10\approx 23$。

如果两管的面积不同，$I_\mathrm{S1}\ne I_\mathrm{S2}$，[式(1-5)](#eq-dvbe)要写成电流密度 $J=I/A$ 之比：

<span id="eq-dvbe-area"></span>
$$
\Delta V_\mathrm{BE} = V_\mathrm{T} \ln\frac{J_1}{J_2} = V_\mathrm{T} \ln\frac{I_1 A_2}{I_2 A_1}
\tag{1-6}
$$

[图1-3](#fig-ptat)是产生PTAT电压的两种接法：左边两管面积相同，靠电流比；右边可以电流相同，靠面积比，也可以两者并用。
集成电路里设定电流比要靠电阻比或电流镜，面积比则是在版图上画出来的，不需要额外的电流。
后面要分析的芯片里，TL431的两个三极管面积之比是1:3（[第5章](05-tl431.md)），LM2940也是1:3（[第2章](02-ua78l05.md)）。

<figure id="fig-ptat" markdown="1">
![图1-3](img/ch1/ptat.svg){: style="width: 479px"}
<figcaption markdown="1">图1-3　产生PTAT电压的两种接法：(a) 面积相同、电流不同；(b) 电流和面积都可以不同</figcaption>
</figure>

### PN结的温度系数

$V_\mathrm{BE}$ 随温度变化的精确表达式由Widlar在1967年发表[^widlar67]，其主要部分是

<span id="eq-tempco"></span>
$$
\frac{\mathrm{d}V_\mathrm{BE}}{\mathrm{d}T} \approx \frac{V_\mathrm{BE} - V_\mathrm{G0}}{T}
\tag{1-7}
$$

$V_\mathrm{G0}$ 是硅的带隙电压外推到绝对零度的值，约为1.205 V，比[式(1-7)](#eq-tempco)多出来的高次项留到第1.5节再谈。
$V_\mathrm{BE}$ 只有零点几伏，分子是负的，所以温度系数为负。
例如27 °C（300 K）时 $V_\mathrm{BE}=0.65$ V，温度系数约为 $(0.65-1.205)/300\approx -1.85$ mV/°C。
[式(1-7)](#eq-tempco)还说明，$V_\mathrm{BE}$ 越大，温度系数的绝对值越小，曲线越平；电流越大，$V_\mathrm{BE}$ 越大，所以电流越大越平。

[图1-4](#fig-pn-temp)是SPICE仿真的结果：同一个二极管（$I_\mathrm{S}$ = 10 fA）分别通以0.1 mA、1 mA、10 mA，温度从0 °C扫到100 °C。
27 °C时三者的压降分别是595.6 mV、655.1 mV、714.7 mV，温度系数分别是 $-1.99$ mV/°C、$-1.79$ mV/°C、$-1.59$ mV/°C，电流每大10倍，温度系数小0.2 mV/°C。
把三条直线向左延长到绝对零度，它们交于一点，1.193 V。
带隙基准要找的就是这个点：用 $\Delta V_\mathrm{BE}$ 把斜率补平以后，剩下的就是交点的高度。

<figure id="fig-pn-temp" markdown="1">
![图1-4](img/ch1/pn-temp.svg){: style="width: 922px"}
<figcaption markdown="1">图1-4　不同电流下PN结压降随温度的变化，虚线外推到0 K（SPICE仿真，$I_\mathrm{S}$ = 10 fA）</figcaption>
</figure>

交点不是1.205 V，原因有两个。
一是[式(1-7)](#eq-tempco)是近似：电流恒定时，切线外推的交点比 $V_\mathrm{G0}$ 高 $nV_\mathrm{T}$，$n$ 是与工艺有关的常数，第1.5节再谈。
二是SPICE模型里与 $V_\mathrm{G0}$ 对应的参数是禁带宽度EG，默认值是1.11 eV，比1.205 V小近0.1 V；与 $n$ 对应的是温度指数XTI，默认值是3。
按模型公式，直线外推的交点大约是 $1.11+3V_\mathrm{T}\approx 1.188$ V，再加上一点弯曲的影响，就是1.193 V。
1.205 V是教科书上的值，它也不是一个物理常数。
硅的带隙电压随温度的变化并不是直线，外推到0 K的值取决于在哪个温度作切线：Tsividis算出在0 °C作切线是1.2013 V，1.205 V大概是从高温段外推的[^tsividis]。
实际三极管的基区重掺杂，有效的带隙还会窄一些，SPICE模型里的EG、XTI一般是按实测的 $V_\mathrm{BE}$ 随温度的变化拟合出来的。
对本文的分析来说，二者的差别无关紧要，重要的是不同电流的直线交于同一点。

### 电流密度

除了调电流，还可以调面积。
电流大则温度系数小，但电流大意味着耗电多；电流相同时，改变面积也能得到不同的 $V_\mathrm{BE}$ 和温度系数。
仿真三个基极与集电极短接的NPN管（$I_\mathrm{S}$ = 10 fA），都通以1 mA，面积分别为0.1、1、10：

| 面积 $A$ | 电流密度 | 27 °C时的 $V_\mathrm{BE}$ | 温度系数 |
|---|---|---|---|
| 0.1 | 10 mA/单位面积 | 714.4 mV | $-1.59$ mV/°C |
| 1 | 1 mA/单位面积 | 654.9 mV | $-1.79$ mV/°C |
| 10 | 0.1 mA/单位面积 | 595.3 mV | $-1.99$ mV/°C |

与[图1-4](#fig-pn-temp)的三个电流对照，面积0.1、1 mA的管子与面积1、10 mA的管子几乎一模一样，面积10、1 mA的与面积1、0.1 mA的也一样。
决定 $V_\mathrm{BE}$ 和它的温度系数的是电流密度 $J=I/A$：电流越大，或者面积越小，电流密度就越大，$V_\mathrm{BE}$ 越大，温度系数越小。
所以芯片设计者在不方便改电流的时候，可以改面积，让 $V_\mathrm{BE}$ 的温度系数与 $\Delta V_\mathrm{BE}$ 的正温度系数配合起来。

## 1.3 Widlar带隙基准

第1.2节的结论是：$\Delta V_\mathrm{BE}$ 有正温度系数，但还要放大10倍左右。
放大一个电压，最简单的办法是让它的电流流过一个大电阻。
Widlar在1965年发表的微电流源[^widlar65]正好提供了这样一个电流，四年后他把它发展成了带隙基准。

### 微电流源

[图1-5](#fig-widlar-source)(a)是Widlar微电流源，它比普通的镜像电流源只多一个发射极电阻 $R_\mathrm{E}$。
$Q_1$ 和 $Q_2$ 的基极接在一起，两管 $V_\mathrm{BE}$ 之差全部落在 $R_\mathrm{E}$ 上：

<span id="eq-widlar-source"></span>
$$
I_2 R_\mathrm{E} = \Delta V_\mathrm{BE} = V_\mathrm{T}\ln\frac{I_1}{I_2}
\tag{1-8}
$$

$I_2$ 同时出现在等号两边，还在对数里，这是个超越方程，没有解析解，不过数值上很好解。
用它做电流源时，我们关心的是 $I_2$；做带隙基准时，我们关心的是 $R_\mathrm{E}$ 上的电压 $\Delta V_\mathrm{BE}$。

<figure id="fig-widlar-source" markdown="1">
![图1-5](img/ch1/widlar-source.svg){: style="width: 547px"}
<figcaption markdown="1">图1-5　(a) Widlar微电流源；(b) 加上集电极电阻 $R_\mathrm{C}$，把 $\Delta V_\mathrm{BE}$ 放大 $R_\mathrm{C}/R_\mathrm{E}$ 倍</figcaption>
</figure>

按图中的阻值，电源取5 V，$Q_2$ 的集电极接1 V，仿真得 $I_1$ = 420.1 μA，$I_2$ = 53.0 μA，电流比7.92。
$R_\mathrm{E}$ 上的电压是53.54 mV，按[式(1-8)](#eq-widlar-source)算 $V_\mathrm{T}\ln 7.92$ 也是53.54 mV。
它在0~100 °C内的温度系数是0.123 mV/°C，离2 mV/°C还差得远。

### 放大 $\Delta V_\mathrm{BE}$

在 $Q_2$ 的集电极串一个电阻 $R_\mathrm{C}$，见[图1-5](#fig-widlar-source)(b)。
忽略基极电流，$Q_2$ 的集电极电流等于发射极电流，于是 $R_\mathrm{C}$ 上的电压是 $R_\mathrm{E}$ 上的 $R_\mathrm{C}/R_\mathrm{E}$ 倍：

<span id="eq-vrc"></span>
$$
V_{R_\mathrm{C}} = \frac{R_\mathrm{C}}{R_\mathrm{E}}\,\Delta V_\mathrm{BE}
\tag{1-9}
$$

这就是共射放大电路，只不过这里是定量地用，放大倍数由电阻比决定。
图中有两个10倍的关系。
电源取1.5 V时，$R_1$ 上约0.73 V，$R_\mathrm{E}$ 上约63 mV，两个电阻又相等，所以两管电流大致是10:1，$\Delta V_\mathrm{BE}\approx V_\mathrm{T}\ln 10$；
$R_\mathrm{C}$ 与 $R_\mathrm{E}$ 是10:1，把 $\Delta V_\mathrm{BE}$ 再放大10倍。
注意 $R_\mathrm{C}$ 并不影响两管的电流，只要 $Q_2$ 不饱和，$I_2$ 只由 $R_\mathrm{E}$ 决定。
合起来，$R_\mathrm{C}$ 上的电压约为 $10\ln 10\,V_\mathrm{T}\approx 23V_\mathrm{T}$，温度系数约为 $10\ln 10\cdot k/q\approx 1.98$ mV/°C，正好与PN结相抵。
用第1.1节的记号，放大倍数 $N=R_\mathrm{C}/R_\mathrm{E}=10$，乘在 $V_\mathrm{T}$ 上的总倍数 $M=N\ln(I_1/I_2)\approx 10\ln 10\approx 23$。

仿真（电源1.5 V）得 $I_1$ = 726.2 μA，$I_2$ = 62.7 μA，电流比是11.58而不是10，$\Delta V_\mathrm{BE}$ = 63.35 mV，$R_\mathrm{C}$ 上的电压是627.2 mV。
它的温度系数是1.816 mV/°C，比按电流比11.58算出的 $10\ln 11.58\cdot k/q\approx 2.11$ mV/°C小。
原因是电流比本身也随温度变化：0 °C时是11.94，100 °C时降到10.87。
$I_2=\Delta V_\mathrm{BE}/R_\mathrm{E}$ 与绝对温度成正比，涨得快；$I_1=(V_\mathrm{CC}-V_\mathrm{BE1})/R_1$ 只随 $V_\mathrm{BE1}$ 的下降涨一点，涨得慢。
电流比变小，$\Delta V_\mathrm{BE}$ 的增长就打了折扣。

两管电流相差10倍有点浪费，总电流789 μA，九成多花在 $Q_1$ 上。
第1.2节说过，面积比和电流比的作用相同。
把 $Q_2$ 的面积做成3倍，$R_1$ 改为3 kΩ，电流比只需4左右：仿真得 $I_1$ = 250.7 μA，$I_2$ = 63.4 μA，$\Delta V_\mathrm{BE}$ = 63.99 mV，与原来几乎一样，温度系数1.846 mV/°C，总电流却降到314 μA，只有原来的四成。
后面分析的TL431就是靠面积比来产生 $\Delta V_\mathrm{BE}$ 的（[第5章](05-tl431.md)）。

### Widlar带隙基准

在[图1-5](#fig-widlar-source)(b)的基础上再加一个三极管 $Q_3$，用它的 $V_\mathrm{BE}$ 把 $Q_2$ 的集电极电压固定下来，就得到了[图1-6](#fig-widlar-bandgap)的带隙基准。
这正是Widlar在National的应用笔记AN-42里的Figure 1[^an42]，阻值也照抄：$R_1=R_\mathrm{E}=600$ Ω，$R_\mathrm{C}=6$ kΩ。
电路由电流源 $I_0$ 供电，输出电压 $V_\mathrm{REF}$ 就是 $I_0$ 两端的电压。

<figure id="fig-widlar-bandgap" markdown="1">
![图1-6](img/ch1/widlar-bandgap.svg){: style="width: 370px"}
<figcaption markdown="1">图1-6　Widlar带隙基准，阻值取自AN-42的Figure 1，$R_\mathrm{C}$、$R_\mathrm{E}$ 在原图中是 $R_2$、$R_3$</figcaption>
</figure>

忽略基极电流，按图中的节点b、c、e可以列出：

<span id="eq-widlar-system"></span>
$$
\begin{aligned}
I_1 + I_2 + I_3 &= I_0 \\
V_\mathrm{REF} - V_\mathrm{b} &= I_1 R_1 \\
V_\mathrm{REF} - V_\mathrm{c} &= I_2 R_\mathrm{C} \\
V_\mathrm{e} &= I_2 R_\mathrm{E} \\
I_1 = I_\mathrm{S}\, e^{V_\mathrm{b}/V_\mathrm{T}}, \quad
I_2 = I_\mathrm{S}\, &e^{(V_\mathrm{b} - V_\mathrm{e})/V_\mathrm{T}}, \quad
I_3 = I_\mathrm{S}\, e^{V_\mathrm{c}/V_\mathrm{T}}
\end{aligned}
\tag{1-10}
$$

其中 $V_\mathrm{c}$ 就是 $V_\mathrm{BE3}$，$V_\mathrm{e}$ 就是 $\Delta V_\mathrm{BE}$。
由第三、四两式消去 $I_2$，得到

<span id="eq-widlar-vref"></span>
$$
V_\mathrm{REF} = V_\mathrm{BE3} + \frac{R_\mathrm{C}}{R_\mathrm{E}}\,\Delta V_\mathrm{BE}
\tag{1-11}
$$

$V_\mathrm{BE3}$ 是负温度系数，$\Delta V_\mathrm{BE}$ 是正温度系数，调电阻比（也可以调三个管子的面积）就能让两者抵消。
这个电路里，$Q_2$ 的集电极被 $Q_3$ 固定在 $V_\mathrm{BE3}$，与 $Q_1$ 的 $V_\mathrm{BE1}$ 相差不多，$R_1$ 和 $R_\mathrm{C}$ 两端的电压也就差不多相等，两管的电流比由 $R_\mathrm{C}/R_1$ 决定。
AN-42的阻值600 Ω和6 kΩ正好是1:10。

$I_0$ = 1.5 mA时，仿真得 $V_\mathrm{REF}$ = 1364.2 mV，其中 $V_\mathrm{BE3}$ = 751.4 mV，$\Delta V_\mathrm{BE}$ = 59.39 mV。
$Q_1$、$Q_2$ 的集电极电流分别是973.7 μA和98.0 μA，$V_\mathrm{T}\ln(973.7/98.0)$ 也是59.39 mV。
按[式(1-11)](#eq-widlar-vref)算，$751.4+10\times 59.39=1345.3$ mV，比仿真低19 mV。
差在 $Q_3$ 的基极电流上：它也从 $R_\mathrm{C}$ 流过，$R_\mathrm{C}$ 上的电流是102.14 μA而不是98.0 μA，$751.4+6\times 102.14=1364.2$ mV，这就对上了。

### 偏置电流的选择

$I_0$ 同时决定了参考电压和温度系数。
$I_0$ 越大，各管电流越大，$V_\mathrm{BE3}$ 跟着变大；$Q_1$ 分到的电流增加得多，电流比变大，$\Delta V_\mathrm{BE}$ 也变大。
[图1-7](#fig-widlar-vref-i0)是27 °C时 $V_\mathrm{REF}$ 随 $I_0$ 的变化：$I_0$ 从0.5 mA增加到2 mA，$V_\mathrm{REF}$ 从1.007 V升到1.422 V。

<figure id="fig-widlar-vref-i0" markdown="1">
![图1-7](img/ch1/widlar-vref-i0.svg){: style="width: 922px"}
<figcaption markdown="1">图1-7　Widlar带隙基准的输出电压随偏置电流 $I_0$ 的变化，27 °C（SPICE仿真）</figcaption>
</figure>

温度系数也随 $I_0$ 变化。
$I_0$ 小时 $\Delta V_\mathrm{BE}$ 不够大，补偿不足，温度系数为负：1.2 mA时，0 °C到100 °C输出下降41.7 mV。
$I_0$ 大时补偿过头，温度系数为正：2.0 mA时上升13.1 mV。
以0.02 mA的步长扫描，$I_0$ = 1.64 mA时最平，0~100 °C内输出只变化3.89 mV，最高点在53 °C附近，此时27 °C的输出是1.382 V。
[图1-8](#fig-widlar-vref-temp)画的是几个电流下输出相对于27 °C的变化。

<figure id="fig-widlar-vref-temp" markdown="1">
![图1-8](img/ch1/widlar-vref-temp.svg){: style="width: 922px"}
<figcaption markdown="1">图1-8　不同偏置电流下 $V_\mathrm{REF}$ 随温度的变化，纵轴是相对于27 °C的变化量，粗线是 $I_0$ = 1.64 mA（SPICE仿真）</figcaption>
</figure>

即使在1.64 mA，曲线也不是水平线，而是一条开口向下的抛物线。
$\Delta V_\mathrm{BE}$ 是直线，只能抵消 $V_\mathrm{BE}$ 随温度变化的一次项，剩下的弯曲来自[式(1-7)](#eq-tempco)略去的高次项，第1.5节再讨论。
只调 $I_0$ 这一个参数，这个电路在0~100 °C内做不到比3.9 mV更好。

还要注意，温度系数最好的时候，输出电压是1.382 V，不是一个整数。
要温度系数好，就不能同时要求参考电压是个好看的数，除非再调别的参数。

## 1.4 Brokaw带隙基准

1974年，Analog Devices的Paul Brokaw发表了另一种带隙基准[^brokaw74]，后来用得很广。
他在论文里先指出了Widlar那种电路的两个问题。
一是输出端的 $Q_3$ 要流过一个随温度变化的大电流，输出电压不方便做得比带隙电压高，要更高的电压只能把几个这样的电路串起来。
二是基极电流流过电阻会引入误差，而且这个误差随工艺和温度变化，$Q_2$ 的电流比 $Q_1$ 小得越多，问题越严重。
第1.3节手算比仿真低的那19 mV，就是第二个问题。

### 电流相等，面积不等

[图1-9](#fig-brokaw)是Brokaw论文里的基本电路。
$Q_1$ 和 $Q_2$ 的集电极各接一个相同的电阻 $R$，运放比较两个集电极的电压，输出去驱动两管共同的基极。
$Q_2$ 的发射极面积是 $Q_1$ 的8倍。
基极电压低时，$R_2$ 上的压降小，面积大的 $Q_2$ 分得的电流多；基极电压高时，$R_2$ 限制了 $Q_2$ 的电流，$Q_1$ 的电流反而多。
运放把基极电压推到两者之间，使两管集电极电流相等，这时两管的电流密度之比正好是面积比8:1。

<figure id="fig-brokaw" markdown="1">
![图1-9](img/ch1/brokaw.svg){: style="width: 480px"}
<figcaption markdown="1">图1-9　Brokaw带隙基准：运放使两管集电极电流相等，$Q_2$ 的面积是 $Q_1$ 的8倍（Brokaw 1974年论文Fig. 2）</figcaption>
</figure>

两管 $V_\mathrm{BE}$ 之差 $V_\mathrm{T}\ln 8$ 落在 $R_2$ 上，$R_1$ 流过两管电流之和，是 $R_2$ 的两倍，所以

<span id="eq-brokaw"></span>
$$
V_\mathrm{OUT} = V_\mathrm{BE1} + 2\frac{R_1}{R_2}\Delta V_\mathrm{BE} = V_\mathrm{BE1} + 2\frac{R_1}{R_2}V_\mathrm{T}\ln 8
\tag{1-12}
$$

与[式(1-11)](#eq-widlar-vref)比较，两者形式相同，都是一个 $V_\mathrm{BE}$ 加上放大了的 $\Delta V_\mathrm{BE}$。
不同的是，这里的 $\Delta V_\mathrm{BE}$ 靠面积比产生，两管电流相等；放大倍数由 $R_1/R_2$ 决定，与集电极电阻 $R$ 无关。

仿真时用一个增益为 $10^5$ 的理想运放，$R$ = 10 kΩ，$R_2$ = 538 Ω，使每管电流约为100 μA。
$R_1$ = 3 kΩ时，两管集电极电流都是98.98 μA，$R_2$ 上的电压是53.78 mV，与 $V_\mathrm{T}\ln 8$ 相同；$R_1$ 上的电压是599.8 mV，正好是 $2\times 3000/538\times 53.78$ mV，加上 $V_\mathrm{BE1}$ = 714.4 mV，输出1314.2 mV。
这时补偿过头，0 °C到100 °C输出上升49.6 mV。
把 $R_1$ 从1.6 kΩ扫到2.6 kΩ，温度系数由负变正，$R_1$ = 2.26 kΩ时最平，0~100 °C内输出只变化0.83 mV，27 °C时的输出是1.166 V。

这比第1.3节Widlar电路的3.89 mV平得多，输出也更接近1.2 V。
两个电路的条件不完全相同，这里的运放是理想的，不能简单地说哪个好。
不过有一个差别是实质性的：Brokaw电路里两管的电流都等于 $\Delta V_\mathrm{BE}/R_2$，与绝对温度成正比，而这样的电流会让 $V_\mathrm{BE}$ 的弯曲变小。
按理论，温度系数为零的输出约为 $1.11+2V_\mathrm{T0}$，其中1.11 V是SPICE模型的EG，$V_\mathrm{T0}$ 取抛物线顶点温度下的热电压，算得1.167 V，与仿真的1.166 V很接近，第1.5节再解释。

### 带隙基准“反着用”

Brokaw电路的运放输出不一定直接接到基极。
在运放输出和基极之间接一个分压器，运放仍然会把两管电流调到相等，基极电压不变，输出电压却按分压比放大了。
这正是论文里的Fig. 3，输出可以高于带隙电压，也不用把几个基准串起来。

这样一来，电路里并没有一个“先产生1.2 V，再拿输出去跟它比较”的节点。
$Q_1$、$Q_2$ 既是带隙基准，又是误差放大器的输入级，整个环路的作用是让输出稳定在使两管电流相等的那个电压上。
Ken Shirriff分析7805的芯片时，把这种用法叫做带隙基准“backwards”[^shirriff]，我译作“反着用”。

[图1-10](#fig-lt1083)是低压差稳压器LT1083的内部电路[^lt1083]，红框里就是Brokaw型的带隙基准：上面一个镜像电流源让两管电流相等，下面左边的三极管画了两个发射极，表示面积大。
右边一大块在我看来都属于运放，它调整输出，使 $V_\mathrm{OUT}$ 与 $V_\mathrm{ADJ}$ 之差等于参考电压。
AMS1117的框图与LT1083一模一样[^ams1117]，LM317的带隙基准也是Brokaw型的[^lm317]。
[第3章](03-ua7805.md)的μA7805虽然用的是Widlar型的带隙基准，也是这样反着用的。

<figure id="fig-lt1083" markdown="1">
![图1-10](img/ch1/lt1083.png){: style="width: 1050px"}
<figcaption markdown="1">图1-10　LT1083的内部电路，红框是带隙基准，为笔者所加（Linear Technology LT1083/LT1084/LT1085手册Block Diagram）</figcaption>
</figure>

## 1.5 一阶补偿之后

第1.3节和第1.4节调到最平的时候，输出也不是一条水平线，而是一条开口向下的抛物线。
本节先说这条抛物线从哪里来，再看精密基准怎样把它也补偿掉。
本节的推导比较繁琐，跳过它不影响阅读后面各章，只要记住上面这个结论就行。

### 抛物线从哪里来

AN-42里给出了 $V_\mathrm{BE}$ 随温度变化的完整表达式[^an42]：

<span id="eq-vbe-exact"></span>
$$
V_\mathrm{BE} = V_\mathrm{G0}\left(1-\frac{T}{T_0}\right) + V_\mathrm{BE0}\frac{T}{T_0}
+ n\frac{kT}{q}\ln\frac{T_0}{T} + \frac{kT}{q}\ln\frac{I_\mathrm{C}}{I_\mathrm{C0}}
\tag{1-13}
$$

其中 $V_\mathrm{BE0}$ 是温度 $T_0$、电流 $I_\mathrm{C0}$ 时的 $V_\mathrm{BE}$，$n$ 是与三极管工艺有关的常数，Widlar给的值是双扩散NPN管约为1.5。
前两项是一条直线，在 $T=0$ 时等于 $V_\mathrm{G0}$，在 $T=T_0$ 时等于 $V_\mathrm{BE0}$，这就是第1.2节[图1-4](#fig-pn-temp)里外推到0 K交于一点的那些直线。
[式(1-7)](#eq-tempco)只保留了这两项。

后两项是弯曲的来源。
如果集电极电流按 $T^\alpha$ 变化，即 $I_\mathrm{C}/I_\mathrm{C0}=(T/T_0)^\alpha$，最后一项就是 $-\alpha (kT/q)\ln(T_0/T)$，与第三项合并成

<span id="eq-curv-term"></span>
$$
(n-\alpha)\frac{kT}{q}\ln\frac{T_0}{T}
\tag{1-14}
$$

Widlar在式子下面就写道，后两项本来就很小，让 $I_\mathrm{C}$ 与绝对温度成正比（$\alpha=1$）还能让它们更小。

令 $T=T_0(1+x)$，把[式(1-14)](#eq-curv-term)在 $T_0$ 附近展开：

<span id="eq-curv-expand"></span>
$$
(n-\alpha)\frac{kT}{q}\ln\frac{T_0}{T}
= -(n-\alpha)V_\mathrm{T0}(1+x)\ln(1+x)
\approx -(n-\alpha)V_\mathrm{T0}\left(x + \frac{x^2}{2}\right)
\tag{1-15}
$$

一次项可以和其余的一次项一起被 $\Delta V_\mathrm{BE}$ 补偿掉，剩下的 $-(n-\alpha)V_\mathrm{T0}\,x^2/2$ 就是一条开口向下的抛物线，顶点在温度系数为零的地方。

!!! aside ""
    SPICE模型里与 $n$ 对应的是温度指数XTI，默认值是3，比Widlar给的1.5大一倍。
    本章仿真里的弯曲因此可能比实际芯片大，好在不影响定性的结论。

拿第1.4节的Brokaw电路验证一下。
两管电流 $\alpha=1.00$（仿真中0 °C时90.1 μA，100 °C时123.1 μA），$n-\alpha=3-1=2$。
仿真的顶点在55 °C，即328 K，$V_\mathrm{T0}\approx 28.28$ mV。
到0 °C，$x=-0.168$，按[式(1-15)](#eq-curv-expand)估算下降 $2\times 28.28\times 0.1676^2/2\approx 0.79$ mV，仿真是0.83 mV；
到100 °C，$x=0.137$，估算0.53 mV，仿真0.52 mV。

Widlar电路的弯曲大得多，原因也在 $\alpha$ 上。
$I_0$ 固定，$Q_1$、$Q_2$ 的电流随温度增加，$Q_3$ 的电流就只能减少：$I_0$ = 1.64 mA时，它从0 °C的594.3 μA降到100 °C的344.6 μA，$\alpha\approx -1.74$，$n-\alpha\approx 4.7$，是Brokaw电路的两倍多。
不过这个电路的 $\Delta V_\mathrm{BE}$ 也不是严格的PTAT电压，$Q_1$、$Q_2$ 的电流随温度增加得不一样快（$\alpha$ 分别是0.68和0.90），所以[式(1-15)](#eq-curv-expand)只能定性地说明问题，算不准3.89 mV。

顺便可以解释第1.4节留下的问题。
设输出为 $V_\mathrm{BE}+MV_\mathrm{T}$，由[式(1-13)](#eq-vbe-exact)和[式(1-14)](#eq-curv-term)，要在 $T_0$ 处温度系数为零，须有

$$
-\frac{V_\mathrm{G0}}{T_0} + \frac{V_\mathrm{BE0}}{T_0} - (n-\alpha)\frac{k}{q} + M\frac{k}{q} = 0
$$

即 $MV_\mathrm{T0}=V_\mathrm{G0}-V_\mathrm{BE0}+(n-\alpha)V_\mathrm{T0}$，于是输出

<span id="eq-vref-zero-tc"></span>
$$
V_\mathrm{BE0} + MV_\mathrm{T0} = V_\mathrm{G0} + (n-\alpha)V_\mathrm{T0}
\tag{1-16}
$$

温度系数为零时，输出比 $V_\mathrm{G0}$ 高 $(n-\alpha)V_\mathrm{T0}$。
注意这里的 $T_0$ 是温度系数为零的温度，也就是抛物线的顶点，不一定是室温。
对Brokaw电路，SPICE的 $V_\mathrm{G0}$ 是EG = 1.11 V，顶点在55 °C，$1.11+2\times 0.02828\approx 1.1666$ V，仿真在顶点处的输出是1.1665 V。
Widlar电路的顶点在53 °C，套这个公式得1.243 V，与仿真的1.383 V差得远，原因同上，再加上第1.3节说过的基极电流。

### 高阶补偿

既然剩下的主要是二次项，就可以再加一个弯曲方向相反的电压把它抵消掉。
二次项补偿掉以后，剩下的三次项是一条S形曲线；如有必要，还可以继续补偿。

Analog Devices的AD581是一颗10 V的精密基准，七八十年代的产品。
它的手册说输出随温度的变化“consistently follows the S-curve”，见[图1-11](#fig-ad581)[^ad581]：从 $-55$ °C到125 °C，输出在9.996 V到10.004 V之间，左端低、右端高，中间先升后降。
在我看来这说明它的二次项已经补偿掉了，剩下的是三次项。

<figure id="fig-ad581" markdown="1">
![图1-11](img/ch1/ad581-fig5.png){: style="width: 504px"}
<figcaption markdown="1">图1-11　AD581的输出电压随温度的变化，S形曲线（AD581手册Figure 5）</figcaption>
</figure>

TI的REF34是现在的精密基准，[图1-12](#fig-ref34)的曲线在25 °C到75 °C之间几乎是平的，既不像抛物线，也不像S形，看起来二次、三次甚至更高次的项都补偿过了[^ref34]。

<figure id="fig-ref34" markdown="1">
![图1-12](img/ch1/ref34-fig8-3.png){: style="width: 531px"}
<figcaption markdown="1">图1-12　REF34的输出电压精度随温度的变化（TI REF34-Q1手册Figure 8-3）</figcaption>
</figure>

这样的补偿一般只有精密基准才值得做。
三端稳压器对温度系数的要求没有那么高，后面几章分析的芯片都只做了一阶补偿[^ams1117-temp]。
具体怎样用电路实现二次补偿，Bob Pease的文章《The Design of Band-Gap Reference Circuits: Trials and Tribulations》里有两个附加电路，分别改善高温和低温时的弯曲（Figure 8a、8b）[^pease]，这里不展开了。

## 1.6 历史插曲：Widlar与LM109

带隙基准是Widlar在National设计5 V稳压器LM109时发明的，一般说是1969年。
他的论文《New developments in IC voltage regulators》1970年3月投稿，1971年2月发表在 *IEEE Journal of Solid-State Circuits* 上，内容与同年2月National的应用笔记AN-42基本相同[^an42]。
AN-42没有署名，不过它引用了Widlar自己的几篇论文，可以肯定是他写的。
1971年的National线性电路手册已经收录了LM109[^ns1971]。

!!! aside ""
    Bob Pease在1990年的文章里说，第一颗带隙基准是Widlar在1971年推出的LM113，输出1.220 V[^pease]。
    两种说法并不矛盾：LM109是把带隙基准做在稳压器里面，LM113是第一颗单独的带隙基准芯片。

!!! aside ""
    带隙基准也有前史。
    据Camenzind的书[^camenzind]，1964年2月，Fairchild的David Hilbiber在ISSCC上发表了《A New Semiconductor Voltage Standard》。
    他用两种正向压降差别很大的Fairchild分立三极管，各接成一串二极管，找到一个电流，使两串的电压之差在 $\pm 2.5$ °C的范围内几乎不变，为1.2567 V。
    他想把这个电压和硅在0 K时的带隙电压联系起来，却发现它主要取决于两种管子的材料；他要的是长期稳定性，做到这一步就停了。
    六年以后Widlar补上了缺的那几块：两种管子扩散工艺的差别只是次要因素，用相同工艺做出来的两只管子反而更好。
    Widlar的论文把Hilbiber这篇文章列为参考文献。

为什么要发明一种新的基准？
Widlar在论文里说，当时的稳压器普遍用温度补偿的齐纳管做基准，它有三个缺点：击穿电压在6 V以上，限制了稳压器的最低输入电压；要保证精度，工艺控制要很严；噪声也比较大。
新的基准没有这些问题。
它的电压可以低到硅的带隙电压1.205 V；$V_\mathrm{BE}$ 是集成电路里最可预测的参数，$\Delta V_\mathrm{BE}$ 只取决于两管的匹配，初始精度容易控制，很多场合不必逐个修调；它用的是和误差放大器一样的三极管和电阻，噪声和长期稳定性也与误差放大器相当。

LM109的另一个特点是把调整管也做进了芯片，可以输出1 A以上的电流。
Widlar早先反对这样做，理由之一是调整管发热会让芯片温度大幅变化，恶化调整率。
到了LM109，他认为新技术基本解决了这些问题：给数字电路板供电的5 V稳压器对精度要求不高，用新基准，就算芯片温度变化150 °C，也比需要的稳定得多。
而且调整管和控制电路在同一块芯片上，就能直接检测结温，做过热保护，他说单这一条就值得把调整管做进芯片。

[图1-13](#fig-widlar1971-fig3)是论文里基准电压的温度特性：在 $-55$ °C到125 °C之间，输出在1.2345 V到1.238 V之间变化，不到4 mV，最高点在65 °C附近，又是一条抛物线。
这个电压比1.205 V高30多mV。
Widlar在论文里说，要温度漂移最小，实际的输出要设得比理论值略高一些，以补偿推导中没有考虑的低阶项，这与第1.5节的[式(1-16)](#eq-vref-zero-tc)是一回事。

<figure id="fig-widlar1971-fig3" markdown="1">
![图1-13](img/ch1/widlar1971-fig3.png){: style="width: 458px"}
<figcaption markdown="1">图1-13　Widlar带隙基准的温度特性（Widlar 1971年论文Fig. 3）</figcaption>
</figure>

LM109本身没有分压电阻，5 V输出是怎么来的？
[图1-14](#fig-an42-fig2)是AN-42里LM109的简化电路。
输出到地之间串着 $Q_3$、$Q_4$、$Q_5$ 三个二极管接法的三极管，再加上 $Q_8$ 的发射结，一共4个 $V_\mathrm{BE}$，这是负温度系数的部分；
$Q_6$ 的电流密度比 $Q_7$ 大得多，$R_4$ 上是 $\Delta V_\mathrm{BE}$，$R_3$ 上的电压与它成正比，这是正温度系数的部分。
两部分加起来约为带隙电压的4倍，正好是5 V左右。
[第3章](03-ua7805.md)的μA7805也是4个 $V_\mathrm{BE}$，而National自己后来的LM340（LM7805）用的是3个 $V_\mathrm{BE}$ 再加分压电阻，[第4章](04-lm7805.md)再比较。

<figure id="fig-an42-fig2" markdown="1">
![图1-14](img/ch1/an42-fig2.png){: style="width: 424px"}
<figcaption markdown="1">图1-14　LM109的简化电路，输出电压由4个 $V_\mathrm{BE}$ 和 $R_3$ 上的电压组成（AN-42 Figure 2）</figcaption>
</figure>

[^gray]: Paul R. Gray, Paul J. Hurst, Stephen H. Lewis, Robert G. Meyer, *Analysis and Design of Analog Integrated Circuits*, 第5版, 第4章“Current Mirrors, Active Loads, and References”。

[^camenzind]: Hans Camenzind, *Designing Analog Chips*, 2005年2月版, 第7章“Bandgap References”, Fig. 7-2。作者生前把这本书放在网上供免费下载：<https://www.designinganalogchips.com/>

[^is-default]: SPICE里NPN管 $I_\mathrm{S}$ 的默认值是 $10^{-16}$ A，即0.1 fA，比这里设的小一个数量级。

[^tsividis]: Yannis P. Tsividis, “Accurate analysis of temperature effects in $I_\mathrm{C}$-$V_\mathrm{BE}$ characteristics with application to bandgap reference sources,” *IEEE Journal of Solid-State Circuits*, vol. SC-15, no. 6, pp. 1076-1084, 1980. 原文：“The value of $V_\mathrm{G0r}$ is not unique, but instead depends on the temperature $T_r$ at which the straight line is tangent to the exact curve”。<https://doi.org/10.1109/JSSC.1980.1051519>

[^widlar67]: Robert J. Widlar, “An exact expression for the thermal variation of the emitter base voltage of bi-polar transistors,” *Proceedings of the IEEE*, vol. 55, no. 1, pp. 96-97, 1967. <https://ieeexplore.ieee.org/document/1447326>

[^widlar65]: Robert J. Widlar, “Some circuit design techniques for linear integrated circuits,” *IEEE Transactions on Circuit Theory*, 1965. <https://ieeexplore.ieee.org/abstract/document/1082512>

[^an42]: National Semiconductor AN-42, “IC Provides On-Card Regulation for Logic Circuits,” 1971年2月，收入1972年的《Linear Applications Handbook》。同一个电路也是Widlar同年发表在 *IEEE Journal of Solid-State Circuits*（vol. SC-6, no. 1, pp. 2-7）上的论文“New developments in IC voltage regulators”的Fig. 2。AN-42现在可以从TI下载：<http://www.ti.com/lit/an/snva512b/snva512b.pdf>；论文见<https://ieeexplore.ieee.org/document/1050151>。

[^brokaw74]: A. Paul Brokaw, “A simple three-terminal IC bandgap reference,” *IEEE Journal of Solid-State Circuits*, vol. SC-9, no. 6, pp. 388-393, 1974年12月。<https://ieeexplore.ieee.org/document/1050532>

[^ams1117]: 手册上的电路不一定是芯片的实际电路，AMS1117是否照抄了LT1083也无从确认，但原理上是说得通的。

[^lm317]: 现在的LM317手册只有框图，早期的National手册才有详细电路。俄亥俄州立大学（<https://www.osu.edu/>）ECE 327实验课的讲义“Bandgap Voltage Reference Example: LM317”把其中的带隙基准部分标了出来，任课教师见<https://pavliclab.org/about-the-pi/>。

[^ad581]: Analog Devices, AD581手册（Rev. C）, Figure 5 “Typical Temperature Characteristic”。<https://www.analog.com/media/en/technical-documentation/data-sheets/ad581.pdf>

[^ref34]: Texas Instruments, REF34-Q1手册（SBAS901C）, Figure 8-3。纵轴是输出电压的相对误差（%），横轴从 $-50$ °C到125 °C。<https://www.ti.com/lit/ds/symlink/ref34-q1.pdf>

[^ams1117-temp]: AMS1117是个例外。AMS公司的手册上，它的温度特性曲线既不是抛物线也不是S形，像是经过了相当复杂的补偿；可AMS1117并不是精密器件，我不太理解何必下这么大的力气。友台半导体（UMW）的AMS1117手册上的曲线是一条S形曲线，看起来更真实一些。AMS1117手册：<http://www.advanced-monolithic.com/pdf/ds1117.pdf>（Temperature Stability一图）；UMW AMS1117手册：<https://www.umw-ic.com/en/product?search_key=ams1117>（Figure 1）。

[^pease]: Robert A. Pease, “The Design of Band-Gap Reference Circuits: Trials and Tribulations,” 原载 *Proceedings of the 1990 IEEE Bipolar Circuits and Technology Meeting*。<https://ieeexplore.ieee.org/document/171166>。Bob Pease是LM337的设计者。

[^shirriff]: Ken Shirriff, *Reverse-engineering a counterfeit 7805 voltage regulator*, 2014年9月。原文：“the 7805's bandgap works "backwards"”“the entire chip becomes the feedback loop”。<https://www.righto.com/2014/09/reverse-engineering-counterfeit-7805.html>

[^lt1083]: Linear Technology（现属Analog Devices）, LT1083/LT1084/LT1085手册, Block Diagram。<https://www.analog.com/media/en/technical-documentation/data-sheets/108345fh.pdf>

[^ns1971]: LM109/LM209与LM309的手册，摘自National Semiconductor 1971年的《Linear Integrated Circuits》。<https://nuedc.org/img/lm109-1971.pdf>
