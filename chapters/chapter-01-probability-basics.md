# 第一章 预备知识｜复习笔记（严格课件版）

## 第一节 概率（P2–10）

### 1. 基本概念与概率公理

随机试验：相同条件可重复进行；可能结果不止一个且事先可知所有可能结果；试验前不能确定具体结果。样本空间 $\Omega$ 是全部可能结果组成的集合；样本点是基本事件；事件是可赋予概率的样本空间子集。$\Omega$ 为必然事件，$\varnothing$ 为不可能事件。

概率三公理：

1. 非负性：$P(A)\ge0$。
2. 正则性：$P(\Omega)=1$。
3. 可列可加性：若 $A_i$ 两两互斥，$P(\bigcup_i A_i)=\sum_i P(A_i)$。

常用性质：$P(\varnothing)=0$；$0\le P(A)\le1$；$P(A^c)=1-P(A)$；若 $A\subseteq B$，则 $P(B-A)=P(B)-P(A)\ge0$；$P(A\cup B)=P(A)+P(B)-P(AB)$。

### 2. 条件概率、乘法公式、全概率、贝叶斯

若 $P(A)>0$，

$$P(B\mid A)=\frac{P(AB)}{P(A)}.$$

乘法公式（各条件事件概率为正）：

$$P(A_1\cdots A_n)=P(A_1)\prod_{k=2}^n P(A_k\mid A_1\cdots A_{k-1}).$$

设 $B_1,B_2,\ldots$ 为样本空间的划分，$P(B_i)>0$，则

$$P(A)=\sum_i P(B_i)P(A\mid B_i).$$

若 $P(A)>0$，贝叶斯公式为

$$P(B_j\mid A)=\frac{P(B_j)P(A\mid B_j)}{\sum_iP(B_i)P(A\mid B_i)}.$$

### 3. 独立性

$A,B$ 独立当且仅当 $P(AB)=P(A)P(B)$。$n$ 个事件相互独立要求任意至少两个事件构成的子集都满足交事件概率等于概率之积。两两独立不代表相互独立。独立事件中任意若干个换为其对立事件，仍相互独立。

**习题1（P10）：** 第一盒3红3白，第二盒4红2白。

- 第二盒不放回抽两次，第二次红球概率：$(4/6)(3/5)+(2/6)(4/5)=2/3$。
- 每盒各抽一球放第三盒，再从第三盒抽一球，白球概率：$\tfrac12(3/6)+\tfrac12(2/6)=5/12$（也可按两盒取球结果用全概率）。

## 第二节 随机变量及其分布（P11–24）

### 1. 随机变量、分布函数、分布密度

随机变量 $X=X(\omega)$ 是样本点到实数的函数。分布函数 $F_X(x)=P(X\le x)$ 完整描述随机变量统计规律。性质：取值在 $[0,1]$；单调非减；右连续；$F(-\infty)=0,F(+\infty)=1$。$P(a<X\le b)=F(b)-F(a)$。

离散型：有限或可列个取值 $x_k$，分布列 $p_k=P(X=x_k)\ge0$，$\sum_kp_k=1$，$F(x)=\sum_{x_k\le x}p_k$。

连续型（有密度）：$f(x)\ge0$，$\int_{-\infty}^{\infty}f(x)dx=1$，$F(x)=\int_{-\infty}^xf(u)du$，在合适的可导点 $f=F'$。$P(a<X<b)=\int_a^b f(x)dx$，单点概率为0。

### 2. 多维随机变量

联合分布函数：$F(x_1,\ldots,x_n)=P(X_1\le x_1,\ldots,X_n\le x_n)$。

二维离散分布：$p_{ij}=P(X=x_i,Y=y_j)$，非负、总和1；二维连续分布：$F(x,y)=\int_{-\infty}^x\int_{-\infty}^y f(u,v)dvdu$，$f\ge0$ 且全平面积分1。矩形事件概率为对矩形积分，或 $F(b,d)-F(a,d)-F(b,c)+F(a,c)$（区间 $(a,b]\times(c,d]$）。

边缘分布：$F_X(x)=F(x,+\infty)$，$F_Y(y)=F(+\infty,y)$。

| | 离散 | 连续 |
|---|---|---|
| 边缘分布 | $p_{i\cdot}=\sum_jp_{ij},\ p_{\cdot j}=\sum_ip_{ij}$ | $f_X(x)=\int f(x,y)dy,\ f_Y(y)=\int f(x,y)dx$ |
| 独立的充要条件 | $p_{ij}=p_{i\cdot}p_{\cdot j}$ 对所有 $i,j$ | $f(x,y)=f_X(x)f_Y(y)$ 几乎处处 |
| 条件分布 | $P(X=x_i\mid Y=y_j)=p_{ij}/p_{\cdot j}$ | $f_{X\mid Y}(x\mid y)=f(x,y)/f_Y(y)$ |

另一方向条件分布交换 $X,Y$。分母必须为正。一般独立性定义：$F(x,y)=F_X(x)F_Y(y)$ 对一切 $x,y$ 成立。

**习题2（P23–24）：** 原题联合分布可由答案重建为

| $X\backslash Y$ | 0 | 1 | 边缘 |
|---|---:|---:|---:|
| 0 | 1/4 | 1/8 | 3/8 |
| 1 | 3/8 | 1/4 | 5/8 |
| 边缘 | 5/8 | 3/8 | 1 |

$F_X(x)$ 在 $x<0,0\le x<1,x\ge1$ 分别为 $0,3/8,1$；$F_Y(y)$ 同理为 $0,5/8,1$。联合分布函数：若任一变量小于0为0；两者在 $[0,1)$ 为1/4；$x\ge1,0\le y<1$ 为5/8；$0\le x<1,y\ge1$ 为3/8；两者均至少1为1。$p_{00}=1/4\ne(3/8)(5/8)$，故不独立。

## 第三节 随机变量的数字特征（P25–33）

### 1. 期望与方差

$$EX=\sum_kx_kp_k\quad\text{或}\quad EX=\int xf(x)dx.$$

函数期望：$E[g(X)]=\sum g(x_k)p_k$ 或 $\int g(x)f(x)dx$。

$$DX=E[(X-EX)^2]=EX^2-(EX)^2,\qquad \sigma_X=\sqrt{DX}.$$

性质：$E(c)=c,D(c)=0$；$E(cX)=cEX,D(cX)=c^2DX$；$E(\sum X_i)=\sum EX_i$（不要求独立）；独立时 $E(XY)=EX\,EY$、$D(X\pm Y)=DX+DY$。

Schwarz 不等式：若二阶矩有限，$|E(XY)|^2\le EX^2EY^2$。

### 2. 协方差与相关系数

$$\operatorname{Cov}(X,Y)=E[(X-EX)(Y-EY)]=E(XY)-EX\,EY.$$

$$r_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sqrt{DX\,DY}}\quad(DX,DY>0).$$

正、负、零分别表示正相关、负相关、不相关。独立推出不相关，反之一般不成立。$|r_{XY}|\le1$；$|r|=1$ 当且仅当以概率1满足 $Y=aX+b$（方差非零）。

$$\operatorname{Cov}(aX+b,cY)=ac\operatorname{Cov}(X,Y),$$
$$D(X\pm Y)=DX+DY\pm2\operatorname{Cov}(X,Y),$$

### 3. 矩

$EX^k$：$k$ 阶原点矩；$E[(X-EX)^k]$：$k$ 阶中心矩；$E(X^kY^l)$：$k+l$ 阶混合矩；$E[(X-EX)^k(Y-EY)^l]$：中心混合矩。期望是一阶原点矩，方差是二阶中心矩，协方差是二阶中心混合矩。

**习题3 匹配问题（P32–33）：** $n$ 人随机拿帽子，$X$ 为拿到自己帽子的人数。设 $I_i=1$ 表示第 $i$ 人拿对，否则0，则 $X=\sum I_i$。$EI_i=1/n$，$EI_iI_j=1/[n(n-1)]$（$i\ne j,n\ge2$）。所以 $EX=1$，

$$EX^2=\sum_i EI_i+2\sum_{i<j}EI_iI_j=1+1=2,$$
$$DX=2-1^2=1.$$

$n=1$ 时方差为0。此题说明期望线性不要求独立。

## 第四节 矩母函数与特征函数（P34–44）

### 1. 矩母函数

$$\psi_X(s)=E(e^{sX}).$$

在0的邻域有限时，可逐次求导：$EX^k=\psi_X^{(k)}(0)$，$DX=\psi_X''(0)-[\psi_X'(0)]^2$。

独立随机变量和的矩母函数：$\psi_{\sum X_i}(s)=\prod_i\psi_{X_i}(s)$。

**例1 正态分布矩母函数（P36）：** $X\sim N(\mu,\sigma^2)$，令 $w=(x-\mu)/\sigma$，则

$$\begin{aligned}\psi_X(s)&=\int\frac{1}{\sqrt{2\pi}\sigma}e^{sx-(x-\mu)^2/(2\sigma^2)}dx\\&=e^{\mu s+\sigma^2s^2/2}\int\frac1{\sqrt{2\pi}}e^{-(w-\sigma s)^2/2}dw\\&=e^{\mu s+\sigma^2s^2/2}.\end{aligned}$$

求导：$\psi'=(\mu+\sigma^2s)\psi$，$\psi''=[(\mu+\sigma^2s)^2+\sigma^2]\psi$，故 $EX=\mu,EX^2=\mu^2+\sigma^2,DX=\sigma^2$。

**P37 隐藏页原有推导：高斯积分。** 令 $J=\int_{-\infty}^{\infty}e^{-x^2/2}dx$。用极坐标，$J^2=\iint_{\mathbb R^2}e^{-(x^2+y^2)/2}dxdy=\int_0^{2\pi}\int_0^\infty e^{-r^2/2}rdrd\theta=2\pi$，故 $J=\sqrt{2\pi}$。这是正态密度归一化和例1配方积分的依据。

**例2 正态分布可加性（P38）：** 独立 $X\sim N(\mu_1,\sigma_1^2),Y\sim N(\mu_2,\sigma_2^2)$，乘矩母函数得 $X+Y\sim N(\mu_1+\mu_2,\sigma_1^2+\sigma_2^2)$。

**习题4（P39）：** $X\sim P(\lambda)$，

$$\psi(s)=\sum_{k=0}^\infty e^{sk}e^{-\lambda}\lambda^k/k!=e^{\lambda(e^s-1)}.$$

$\psi'=\lambda e^s\psi$，$\psi''=(\lambda e^s+\lambda^2e^{2s})\psi$，所以 $EX=\lambda,DX=\lambda$。

**不存在的例子（P40）：** $P(X=k)=6/(\pi^2k^2),k\ge1$，矩母函数级数 $\sum_{k\ge1}e^{sk}/k^2$ 的相邻项比趋于 $e^s>1$（$s>0$），故发散。并非所有随机变量均有矩母函数。

### 2. 特征函数

$$\varphi_X(s)=E(e^{isX})=\sum_ke^{isx_k}p_k\quad\text{或}\quad\int e^{isx}f(x)dx.$$

这里 $i=\sqrt{-1}$。特征函数总存在，因为 $|e^{isX}|=1$。

性质（P42–43）：

1. 有界：$\varphi(0)=1,|\varphi(s)|\le1$。
2. 一致连续：$\varphi(s)$ 在实数轴上一致连续。
3. 共轭对称：$\varphi(-s)=\overline{\varphi(s)}$；对实常数 $a,b$，$\varphi_{aX+b}(s)=e^{isb}\varphi_X(as)$。
4. 非负定：对实数 $s_j$、复数 $z_j$，$\sum_{j,k}z_j\overline z_k\varphi(s_j-s_k)\ge0$。
5. 独立和：$\varphi_{\sum X_i}=\prod_i\varphi_{X_i}$。
6. 若 $E|X|^n<\infty$，则可微分 $n$ 次，$\varphi^{(k)}(0)=i^kEX^k$（$k\le n$）。因此 $EX=\varphi'(0)/i,EX^2=-\varphi''(0)$。

逆转公式（课件给出结论）：若 $a<b$ 为 $F$ 的连续点，

$$F(b)-F(a)=\lim_{T\to\infty}\frac1{2\pi}\int_{-T}^T\frac{e^{-isa}-e^{-isb}}{is}\varphi(s)ds.$$

在适当可积条件下，$f(x)=\frac1{2\pi}\int_{-\infty}^\infty e^{-isx}\varphi(s)ds$（如 $\varphi$ 可积）。分布与特征函数相互唯一确定。

**习题5（P44）：** $X\sim B(n,p),q=1-p$，二项式展开得 $\varphi(s)=(q+pe^{is})^n$。由一、二阶导数得到 $EX=np,EX^2=npq+n^2p^2,DX=npq$。

## 第五节 条件期望（P45–51）

离散：$E(X\mid Y=y)=\sum_x xP(X=x\mid Y=y)$；连续：$E(X\mid Y=y)=\int x f_{X\mid Y}(x\mid y)dx$。条件分布函数相应为对 $x\le a$ 的条件概率求和或积分。$E(X\mid Y)$ 是随机变量 $Y$ 的函数，非固定数；$E(X\mid Y=y)$ 是给定 $y$ 后的数。

**全期望公式及证明（P47）：** 若 $X$ 可积，$EX=E[E(X\mid Y)]$。离散情形：

$$\begin{aligned}E[E(X\mid Y)]&=\sum_y\sum_x xP(X=x\mid Y=y)P(Y=y)\\&=\sum_x x\sum_yP(X=x,Y=y)=\sum_xxP(X=x)=EX.\end{aligned}$$

P47 同时列出连续情形的公式，课件仅展开离散情形的证明。

**随机个独立同分布变量之和的期望（P49–50）：** $N$ 非负整数，与 iid 序列 $X_i$ 独立，$EN<\infty,E|X_1|<\infty$，空和为0，则

$$E\left(\sum_{k=1}^{N}X_k\right)=EN\,EX_1.$$

证明：令 $S=\sum_{k=1}^N X_k$，由独立性 $E(S\mid N=n)=\sum_{k=1}^n EX_k=nEX_1$，所以 $ES=\sum_n nEX_1 P(N=n)=EN\,EX_1$。

例4（P48–49）：平均100人进店，每人平均花10元且与人数独立，营业额期望1000元。

习题6（P51）：矿工等概率选3条路；第一条3小时脱险，第二、三条分别5、7小时返回起点。无记忆，设总时间期望为 $m$，则 $m=(3+(5+m)+(7+m))/3$，解得 $m=15$ 小时。

## 第六节 常见分布（P52–61，建议整表背诵）

设 $q=1-p$，$i$ 为虚数单位，指数分布和Gamma分布使用**率参数** $\lambda$。

| 分布 | 分布列/密度 | 期望 | 方差 | 特征函数 |
|---|---|---|---|---|
| 二项 $B(n,p)$ | $\binom nkp^kq^{n-k}, k=0,\ldots,n$ | $np$ | $npq$ | $(q+pe^{is})^n$ |
| 几何 $Ge(p)$ | $pq^{k-1}, k=1,2,\ldots$ | $1/p$ | $q/p^2$ | $pe^{is}/(1-qe^{is})$ |
| 泊松 $P(\lambda)$ | $e^{-\lambda}\lambda^k/k!, k\ge0$ | $\lambda$ | $\lambda$ | $e^{\lambda(e^{is}-1)}$ |
| 均匀 $U(a,b)$ | $1/(b-a), a<x<b$ | $(a+b)/2$ | $(b-a)^2/12$ | $(e^{isb}-e^{isa})/[is(b-a)]$（$s=0$ 取1） |
| 指数 $Exp(\lambda)$ | $\lambda e^{-\lambda x},x>0$ | $1/\lambda$ | $1/\lambda^2$ | $\lambda/(\lambda-is)$ |
| 正态 $N(\mu,\sigma^2)$ | $\frac1{\sqrt{2\pi}\sigma}e^{-(x-\mu)^2/(2\sigma^2)}$ | $\mu$ | $\sigma^2$ | $e^{i\mu s-\sigma^2s^2/2}$ |

连续分布在支持集外密度为0。标准正态是 $N(0,1)$；$ (X-\mu)/\sigma\sim N(0,1)$。$\lambda$ 在泊松过程中表示单位时间平均次数，但泊松分布参数一般为该区间期望次数。

**无记忆性（P54、57，只记结论）：** 几何 $P(X>m+n\mid X>m)=P(X>n)$；指数 $P(X>s+t\mid X>t)=P(X>s)$。

**多维正态（P59–60）：** $X\sim N(a,C)$，均值向量 $a=(EX_1,\ldots,EX_n)^T$，协方差矩阵 $C_{ij}=\operatorname{Cov}(X_i,X_j)$，若 $C$ 正定，联合密度为

$$f(x)=\frac{\exp[-(x-a)^TC^{-1}(x-a)/2]}{(2\pi)^{n/2}|C|^{1/2}}.$$
