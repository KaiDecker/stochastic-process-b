# 随机过程证明专项笔记（课件原记号·背诵版）

范围：第 1—4 章课件和第 1—5 次作业。按老师使用的变量、下标、矩阵记号及证明顺序整理；每个条目保留原材料页码或题号。只整理原有证明、结论推导及证明型例题，不新增题目。原稿笔误或需加条件之处用注释指出。

## 第一章　预备知识

### 1. 全期望公式（第 47 页）

**证：** 若 $(X,Y)$ 为离散型随机变量，则

$$
\begin{aligned}
\sum_{j=1}^{\infty}E(X\mid Y=y_j)P(Y=y_j)
&=\sum_{j=1}^{\infty}\sum_{i=1}^{\infty}x_iP(X=x_i\mid Y=y_j)P(Y=y_j)\\
&=\sum_{i=1}^{\infty}x_i\left[\sum_{j=1}^{\infty}P(X=x_i\mid Y=y_j)P(Y=y_j)\right]\\
&=\sum_{i=1}^{\infty}x_iP(X=x_i)=E(X).
\end{aligned}
$$

故 $E(X)=E[E(X\mid Y)]$。其中第三步为全概率公式，$X$ 可积。

### 2. 随机个随机变量和的数学期望（第一章第 48—50 页例 4、第三章第 39 页）

设 $X_1,X_2,\ldots$ 独立同分布，$N$ 为非负整数随机变量且与序列 $\{X_n\}$ 独立，相关期望有限，令 $X=\sum_{i=1}^N X_i$。

$$
\begin{aligned}
E(X)&=E[E(X\mid N)]\\
&=E\left[E\left(\sum_{i=1}^NX_i\mid N\right)\right]\\
&=\sum_{n=1}^{\infty}E\left(\sum_{i=1}^nX_i\mid N=n\right)P(N=n)\\
&=\sum_{n=1}^{\infty}nE(X_1)P(N=n)\\
&=E(X_1)E(N).
\end{aligned}
$$

故 $E[\sum_{i=1}^NX_i]=E(N)E(X_1)$。$N=0$ 时空和为零，因此可从 $n=1$ 求和。

---

## 第二章　随机过程的概念与基本类型

### 3. 证明正态过程（第 26 页，例 9）

设 $X(t)=Y\cos\omega_0t+Z\sin\omega_0t$，$Y,Z$ 相互独立且均服从 $N(0,\sigma^2)$。

**证：** 任取 $n$ 个时刻 $t_1,t_2,\ldots,t_n$，设

$$
\boldsymbol X=
\begin{pmatrix}X(t_1)\\X(t_2)\\\vdots\\X(t_n)\end{pmatrix}
=\begin{pmatrix}
\cos\omega_0t_1&\sin\omega_0t_1\\
\cos\omega_0t_2&\sin\omega_0t_2\\
\vdots&\vdots\\
\cos\omega_0t_n&\sin\omega_0t_n
\end{pmatrix}\begin{pmatrix}Y\\Z\end{pmatrix}
=K\xi.
$$

其中 $K$ 为上式 $n\times2$ 矩阵，且

$$
\xi=\begin{pmatrix}Y\\Z\end{pmatrix}\sim
N\left(\begin{pmatrix}0\\0\end{pmatrix},
\begin{pmatrix}\sigma^2&0\\0&\sigma^2\end{pmatrix}\right).
$$

故由正态向量的线性变换性质，

$$
\boldsymbol X\sim N\left(K\begin{pmatrix}0\\0\end{pmatrix},
K\begin{pmatrix}\sigma^2&0\\0&\sigma^2\end{pmatrix}K^T\right)
=N\left(\begin{pmatrix}0\\\vdots\\0\end{pmatrix},\sigma^2KK^T\right).
$$

故 $\{X(t),t\ge0\}$ 为正态过程。

### 4. 独立随机变量部分和为独立增量过程（第 30 页，例 10）

设 $\{X(n),n=0,1,2,\ldots\}$ 为相互独立的随机变量序列，令

$$Y(n)=\sum_{i=0}^nX(i).$$

任取 $n_1<n_2<\cdots<n_k$，有

$$Y(n_j)-Y(n_{j-1})=\sum_{i=n_{j-1}+1}^{n_j}X(i),\quad j=2,\ldots,k.$$

各增量为互不重叠的独立随机变量之和，故相互独立。因此 $\{Y(n)\}$ 是独立增量过程。

若 $X(i)$ 还同分布，则增量的分布只与步数之差有关，从而也是平稳独立增量过程。

### 5. 维纳过程的性质（第 31—32 页）

设 $\{W(t),t\ge0\}$ 为参数 $\sigma^2$ 的维纳过程。

**(1) 均值、方差：**

由 $W(0)=0$，$W(t)=W(t)-W(0)\sim N(0,\sigma^2t)$，故

$$m_W(t)=E[W(t)]=0,\qquad D_W(t)=\sigma^2t.$$

**(2) 相关函数及协方差函数：** 当 $s<t$ 时，

$$
\begin{aligned}
R_W(s,t)&=E[W(s)W(t)]\\
&=E[W^2(s)]+E\{[W(s)-W(0)][W(t)-W(s)]\}\\
&=E[W^2(s)]+E[W(s)-W(0)]E[W(t)-W(s)]\\
&=D[W(s)]=\sigma^2s.
\end{aligned}
$$

同理，当 $t<s$ 时，$R_W(s,t)=\sigma^2t$。故

$$R_W(s,t)=C_W(s,t)=\sigma^2\min\{s,t\}.$$

**(3) 维纳过程为正态过程：**

任取 $0<t_1<t_2<\cdots<t_n$，由独立增量性以及 $W(t_k)-W(t_{k-1})\sim N(0,\sigma^2(t_k-t_{k-1}))$（$t_0=0$），下列增量构成 $n$ 维正态向量。

$$
\begin{pmatrix}W(t_1)\\W(t_2)\\\vdots\\W(t_n)\end{pmatrix}
=\begin{pmatrix}
1&0&\cdots&0\\
1&1&\cdots&0\\
\vdots&\vdots&\ddots&\vdots\\
1&1&\cdots&1
\end{pmatrix}
\begin{pmatrix}
W(t_1)-W(0)\\
W(t_2)-W(t_1)\\
\vdots\\
W(t_n)-W(t_{n-1})
\end{pmatrix}.
$$

故 $(W(t_1),W(t_2),\ldots,W(t_n))^T$ 为 $n$ 维正态向量，维纳过程为正态过程。

### 6. 证明宽平稳、严平稳（第 35 页，例 11）

$X(t)=Y\cos\omega_0t+Z\sin\omega_0t$，$Y,Z$ 相互独立且均服从 $N(0,\sigma^2)$。

**证：**

(1) $m_X(t)=E(Y\cos\omega_0t+Z\sin\omega_0t)=0$，为常数。

(2) 由于 $EY^2=EZ^2=\sigma^2$，$E(YZ)=EY\cdot EZ=0$，

$$
\begin{aligned}
R_X(s,t)&=E[X(s)X(t)]\\
&=E[Y^2\cos\omega_0s\cos\omega_0t+Z^2\sin\omega_0s\sin\omega_0t\\
&\qquad +YZ(\cos\omega_0s\sin\omega_0t+\sin\omega_0s\cos\omega_0t)]\\
&=\sigma^2(\cos\omega_0s\cos\omega_0t+\sin\omega_0s\sin\omega_0t)\\
&=\sigma^2\cos[(s-t)\omega_0].
\end{aligned}
$$

故相关函数只与时差 $s-t$ 有关。

(3) $E[X^2(t)]=R_X(t,t)=\sigma^2<+\infty$。

由 (1)—(3)，$X(t)$ 为宽平稳过程。又 $X(t)$ 为正态过程，故也是严平稳过程。

### 7. 判断是否平稳（第 36 页，例 12）

$X(t,e_1)=1,\ X(t,e_2)=\sin t,\ X(t,e_3)=\cos t$，三者等概率发生。

$$m_X(t)=E[X(t)]=\frac13(1+\sin t+\cos t).$$

$$
\begin{aligned}
R_X(t_1,t_2)&=E[X(t_1)X(t_2)]\\
&=\frac13(1+\sin t_1\sin t_2+\cos t_1\cos t_2)\\
&=\frac13[1+\cos(t_2-t_1)].
\end{aligned}
$$

由于均值 $m_X(t)$ 与时间 $t$ 有关，故 $X(t)$ 为非平稳过程。

---

## 第三章　泊松过程

### 8. 两种定义的等价性（第 5—9 页）

共同条件：$N(0)=0$、平稳独立增量计数过程。

**定义 2 ⇒ 定义 3：**

$$
\begin{aligned}
P\{N(t+h)-N(t)=1\}&=e^{-\lambda h}\lambda h=\lambda h+o(h),\\
P\{N(t+h)-N(t)\ge2\}&=\sum_{n=2}^{\infty}e^{-\lambda h}\frac{(\lambda h)^n}{n!}=o(h).
\end{aligned}
$$

**定义 3 ⇒ 定义 2：** 设 $P_k(t)=P\{N(t)=k\}$。

(1) 当 $k=0$ 时，由独立增量，

$$P_0(t+h)=P_0(t)[1-\lambda h+o(h)].$$

故 $P'_0(t)=-\lambda P_0(t)$，由 $P_0(0)=1$ 得 $P_0(t)=e^{-\lambda t}$。

(2) 对 $k\ge1$，建立递推公式：

$$
\begin{aligned}
P_k(t+h)&=\sum_{j=0}^{k}P\{N(t)-N(0)=k-j,\ N(t+h)-N(t)=j\}\\
&=\sum_{j=0}^{k}P_{k-j}(t)P_j(h)\\
&=P_k(t)P_0(h)+P_{k-1}(t)P_1(h)+\sum_{j=2}^kP_{k-j}(t)P_j(h)\\
&=(1-\lambda h)P_k(t)+\lambda hP_{k-1}(t)+o(h).
\end{aligned}
$$

其中最后的级数项不超过 $P\{N(h)\ge2\}=o(h)$。于是

$$P'_k(t)=-\lambda P_k(t)+\lambda P_{k-1}(t),$$

$$\frac{d}{dt}[e^{\lambda t}P_k(t)]=\lambda e^{\lambda t}P_{k-1}(t).$$

(3) 当 $k=1$ 时，上式右端为 $\lambda$，由 $P_1(0)=0$ 得 $P_1(t)=\lambda te^{-\lambda t}$。

(4) 假设 $P_{k-1}(t)=e^{-\lambda t}\dfrac{(\lambda t)^{k-1}}{(k-1)!}$，由递推公式，

$$\frac{d}{dt}[e^{\lambda t}P_k(t)]=\frac{\lambda(\lambda t)^{k-1}}{(k-1)!}.$$

积分得 $e^{\lambda t}P_k(t)=\dfrac{(\lambda t)^k}{k!}+C$。由于 $P_k(0)=0$（$k\ge1$），$C=0$。

故由数学归纳法及平稳增量性，

$$P\{N(t+s)-N(s)=k\}=P_k(t)=e^{-\lambda t}\frac{(\lambda t)^k}{k!}.$$

### 9. 泊松过程的数字特征（第 13 页）

$$m_N(t)=E[N(t)]=\lambda t,\qquad D_N(t)=D[N(t)]=\lambda t.$$

当 $s<t$ 时，由独立增量，

$$
\begin{aligned}
R_N(s,t)&=E[N(s)N(t)]\\
&=E\{[N(s)-N(0)][N(t)-N(s)]\}+E[N^2(s)]\\
&=E[N(s)-N(0)]E[N(t)-N(s)]+D[N(s)]+[E(N(s))]^2\\
&=\lambda s\lambda(t-s)+\lambda s+(\lambda s)^2=\lambda s(\lambda t+1).
\end{aligned}
$$

$$C_N(s,t)=R_N(s,t)-m_N(s)m_N(t)=\lambda s.$$

同理 $s>t$ 时 $C_N(s,t)=\lambda t$，故 $C_N(s,t)=\lambda\min\{s,t\}$。

### 10. 时间间隔 $T_n$ 服从指数分布且相互独立（第 16—18 页，定理 1）

设 $\{T_n,n\ge1\}$ 为泊松过程的相邻到达时间间隔。

(1) $P\{T_1>t\}=P\{N(t)=0\}=e^{-\lambda t}$，故 $F_{T_1}(t)=1-e^{-\lambda t}$（$t\ge0$）。

(2) 对 $s>0$，

$$
\begin{aligned}
P\{T_2>t\mid T_1=s\}
&=P\{N(s+t)-N(s)=0\mid T_1=s\}\\
&=e^{-\lambda t}.
\end{aligned}
$$

(3) 同理对 $n\ge3$ 和 $s_1,\ldots,s_{n-1}>0$，

$$
\begin{aligned}
&P\{T_n>t\mid T_1=s_1,\ldots,T_{n-1}=s_{n-1}\}\\
&=P\{N(s_1+\cdots+s_{n-1}+t)-N(s_1+\cdots+s_{n-1})=0\}\\
&=e^{-\lambda t}.
\end{aligned}
$$

故 $T_n$ 服从参数 $\lambda$ 的指数分布，且与 $T_1,\ldots,T_{n-1}$ 独立，从而各 $T_n$ 相互独立。

> 注：老师的条件概率写法应理解为连续型条件分布；泊松过程在到达时刻后的未来独立于此前历史。

### 11. 到达时间 $W_n$ 服从 Gamma 分布（第 20—21 页，定理 2）

$W_n=\sum_{i=1}^nT_i$。因为 $\{W_n\le t\}\Leftrightarrow\{N(t)\ge n\}$，故 $t\ge0$ 时

$$F_{W_n}(t)=P\{W_n\le t\}=P\{N(t)\ge n\}=\sum_{j=n}^{\infty}e^{-\lambda t}\frac{(\lambda t)^j}{j!}.$$

对 $t$ 求导，

$$
\begin{aligned}
f_{W_n}(t)&=\frac{dF_{W_n}(t)}{dt}\\
&=-\sum_{j=n}^{\infty}\lambda e^{-\lambda t}\frac{(\lambda t)^j}{j!}
+\sum_{j=n}^{\infty}\lambda e^{-\lambda t}\frac{(\lambda t)^{j-1}}{(j-1)!}\\
&=\lambda e^{-\lambda t}\frac{(\lambda t)^{n-1}}{(n-1)!}.
\end{aligned}
$$

$t<0$ 时密度为 0，故 $W_n$ 服从参数为 $n,\lambda$ 的 Gamma 分布（埃尔朗分布）。

### 12. 到达一次时 $W_1$ 的条件分布（第 23—24 页）

对 $0<s<t$，

$$
\begin{aligned}
P\{W_1\le s\mid N(t)=1\}
&=\frac{P\{N(s)\ge1,N(t)=1\}}{P\{N(t)=1\}}\\
&=\frac{P\{N(s)-N(0)=1,N(t)-N(s)=0\}}{P\{N(t)=1\}}\\
&=\frac{\lambda s e^{-\lambda s}e^{-\lambda(t-s)}}{\lambda t e^{-\lambda t}}=\frac{s}{t}.
\end{aligned}
$$

$$F_{W_1\mid N(t)=1}(s)=
\begin{cases}0,&s<0,\\s/t,&0\le s<t,\\1,&s\ge t.\end{cases}$$

故条件分布服从 $[0,t]$ 上的均匀分布。

### 13. 到达 $n$ 次的条件联合密度（第 25 页，定理 3）

设 $0<t_1<t_2<\cdots<t_n<t$，取 $h_i>0$ 充分小，使各 $[t_i,t_i+h_i]$ 不相交且在 $[0,t]$ 内。

$$
\begin{aligned}
&P\{t_1\le W_1\le t_1+h_1,\ldots,t_n\le W_n\le t_n+h_n\mid N(t)=n\}\\
&=\frac{P\{[t_i,t_i+h_i]\text{ 各发生一次，其他区间无事件}\}}{P\{N(t)=n\}}\\
&=\frac{e^{-\lambda h_1}\lambda h_1\cdots e^{-\lambda h_n}\lambda h_n e^{-\lambda(t-h_1-\cdots-h_n)}}{e^{-\lambda t}(\lambda t)^n/n!}\\
&=\frac{n!}{t^n}h_1h_2\cdots h_n.
\end{aligned}
$$

两边除以 $h_1h_2\cdots h_n$，令 $h_i\to0$，得条件联合密度

$$
f_{W_1W_2\cdots W_n\mid N(t)=n}(t_1,\ldots,t_n)=
\begin{cases}
n!/t^n,&0<t_1<\cdots<t_n<t,\\0,&\text{其他}.
\end{cases}
$$

故与 $n$ 个独立 $U(0,t)$ 随机变量的顺序统计量具有相同分布。

### 14. 复合泊松过程的性质（第 31—33 页，定理 4）

设 $X(t)=\sum_{k=1}^{N(t)}Y_k$ 为复合泊松过程，$Y_k$ 独立同分布且与 $N(t)$ 过程独立。

**(1) 独立增量：** 任取 $0\le t_0<t_1<\cdots<t_m$，

$$X(t_k)-X(t_{k-1})=\sum_{i=N(t_{k-1})+1}^{N(t_k)}Y_i,\quad k=1,2,\ldots,m.$$

给定各区间计数，各增量由互不重叠的独立 $Y_i$ 构成，且计数相互独立，故 $X(t)$ 是独立增量过程。

**(2) 特征函数：** 设 $g_Y(u)=E(e^{iuY_1})$。

$$
\begin{aligned}
g_{X(t)}(u)&=E[e^{iuX(t)}]
=E\left[E\left(e^{iu\sum_{k=1}^{N(t)}Y_k}\mid N(t)\right)\right]\\
&=\sum_{n=0}^{\infty}E\left[\prod_{k=1}^{n}e^{iuY_k}\right]e^{-\lambda t}\frac{(\lambda t)^n}{n!}\\
&=\sum_{n=0}^{\infty}[g_Y(u)]^n e^{-\lambda t}\frac{(\lambda t)^n}{n!}\\
&=e^{-\lambda t}\sum_{n=0}^{\infty}\frac{[\lambda tg_Y(u)]^n}{n!}\\
&=\exp\{\lambda t[g_Y(u)-1]\}.
\end{aligned}
$$

**(3) 均值、方差：** 若 $E(Y_1^2)<\infty$，由 $\varphi^{(k)}(0)=i^kEX^k$，$g_Y(0)=1$，

$$
\begin{aligned}
EX(t)&=\left.\frac{g'_{X(t)}(u)}{i}\right|_{u=0}\\
&=\left.\frac{\lambda tg'_Y(u)\exp\{\lambda t[g_Y(u)-1]\}}{i}\right|_{u=0}\\
&=\lambda t\frac{g'_Y(0)}{i}=\lambda tE[Y_1].
\end{aligned}
$$

$$
\begin{aligned}
E[X^2(t)]&=\left.\frac{g''_{X(t)}(u)}{i^2}\right|_{u=0}\\
&=\lambda t\frac{g''_Y(0)}{i^2}+(\lambda t)^2\left[\frac{g'_Y(0)}{i}\right]^2\\
&=\lambda tE[Y_1^2]+(\lambda tE[Y_1])^2.
\end{aligned}
$$

从而 $D[X(t)]=E[X^2(t)]-[EX(t)]^2=\lambda tE[Y_1^2]$。

---


## 第四章　马尔可夫链

本章沿用课件的初始概率 $p_i=P\{X_0=i\}$，绝对概率 $p_j(n)=P\{X_n=j\}$，初始概率向量 $p^T(0)=(p_1,p_2,\ldots)$、绝对概率向量 $p^T(n)=(p_1(n),p_2(n),\ldots)$，以及 $p_{ij}^{(n)}$、$P^{(n)}$ 表示 $n$ 步转移概率及转移矩阵。

### 15. 马尔可夫过程的两个例子（第 6 页，例 1、2）

**例 1：** 独立过程是马尔可夫过程。

设 $\{X(t),t\in T\}$ 为独立过程。对 $t_1<t_2<\cdots<t_n$，

$$
\begin{aligned}
&P\{X(t_n)\le x_n\mid X(t_1)=x_1,\ldots,X(t_{n-1})=x_{n-1}\}\\
&=P\{X(t_n)\le x_n\}\\
&=P\{X(t_n)\le x_n\mid X(t_{n-1})=x_{n-1}\}.
\end{aligned}
$$

故为马尔可夫过程。

**例 2：** 独立增量过程 $\{X(t),t\ge0\}$（$X(0)=0$）是马尔可夫过程。

$$
\begin{aligned}
&P\{X(t_n)\le x_n\mid X(t_1)=x_1,\ldots,X(t_{n-1})=x_{n-1}\}\\
&=P\{X(t_n)-X(t_{n-1})\le x_n-x_{n-1}\mid X(t_1)-X(0)=x_1,\ldots,\\
&\qquad X(t_{n-1})-X(t_{n-2})=x_{n-1}-x_{n-2}\}\\
&=P\{X(t_n)-X(t_{n-1})\le x_n-x_{n-1}\}\\
&=P\{X(t_n)\le x_n\mid X(t_{n-1})=x_{n-1}\}.
\end{aligned}
$$

故为马尔可夫过程。

### 16. C-K 方程（第 19—20 页，定理 1）

**证：** 由全概率公式及马尔可夫性，

$$
\begin{aligned}
p_{ij}^{(m+n)}
&=P\{X_{m+n}=j\mid X_0=i\}\\
&=\sum_{k\in I}P\{X_m=k,X_{m+n}=j\mid X_0=i\}\\
&=\sum_{k\in I}P\{X_m=k\mid X_0=i\}P\{X_{m+n}=j\mid X_m=k,X_0=i\}\\
&=\sum_{k\in I}P\{X_m=k\mid X_0=i\}P\{X_{m+n}=j\mid X_m=k\}\\
&=\sum_{k\in I}p_{ik}^{(m)}p_{kj}^{(n)}.
\end{aligned}
$$

故 $P^{(m+n)}=P^{(m)}P^{(n)}$，且 $P^{(n)}=P^n$。其中 $m,n\ge0$，$P^{(0)}$ 为单位矩阵。

### 17. 绝对概率公式（第 22 页，定理 2）

(1)

$$
\begin{aligned}
p_j(n)&=P\{X_n=j\}=\sum_{i\in I}P\{X_{n-1}=i,X_n=j\}\\
&=\sum_{i\in I}P\{X_{n-1}=i\}P\{X_n=j\mid X_{n-1}=i\}\\
&=\sum_{i\in I}p_i(n-1)p_{ij}.
\end{aligned}
$$

故 $p^T(n)=p^T(n-1)P$。

(2)

$$
\begin{aligned}
p_j(n)&=P\{X_n=j\}=\sum_{i\in I}P\{X_0=i,X_n=j\}\\
&=\sum_{i\in I}P\{X_0=i\}P\{X_n=j\mid X_0=i\}\\
&=\sum_{i\in I}p_i p_{ij}^{(n)}.
\end{aligned}
$$

故 $p^T(n)=p^T(0)P^{(n)}$（绝对概率公式）。

### 18. 互通是等价关系（第 30 页，定理 3）

(1) 自反性：$p_{ii}^{(0)}=1$，故 $i\leftrightarrow i$。

(2) 对称性：若 $i\leftrightarrow j$，则 $j\leftrightarrow i$。

(3) 传递性：若 $i\leftrightarrow k,\ k\leftrightarrow j$，则存在 $m,n\ge0$，使 $p_{ik}^{(m)}>0,\ p_{kj}^{(n)}>0$。由 C-K 方程，

$$p_{ij}^{(m+n)}=\sum_{r\in I}p_{ir}^{(m)}p_{rj}^{(n)}\ge p_{ik}^{(m)}p_{kj}^{(n)}>0.$$

故 $i\to j$。同理 $j\to i$，所以 $i\leftrightarrow j$。得证。

### 19. 首达概率的性质（第 36—38 页）

设 $T_{ij}=\min\{n:X_0=i,X_n=j,n\ge1\}$，$f_{ij}^{(n)}=P\{T_{ij}=n\mid X_0=i\}$，$f_{ij}=\sum_{n=1}^\infty f_{ij}^{(n)}$。

**(1) 首达分解：**

$$
\begin{aligned}
p_{ij}^{(n)}&=P\{X_n=j\mid X_0=i\}\\
&=\sum_{m=1}^nP\{T_{ij}=m,X_n=j\mid X_0=i\}\\
&=\sum_{m=1}^nP\{T_{ij}=m\mid X_0=i\}\\
&\qquad\cdot P\{X_n=j\mid X_0=i,X_1\ne j,\ldots,X_{m-1}\ne j,X_m=j\}\\
&=\sum_{m=1}^nP\{T_{ij}=m\mid X_0=i\}P\{X_n=j\mid X_m=j\}\\
&=\sum_{m=1}^nf_{ij}^{(m)}p_{jj}^{(n-m)}.
\end{aligned}
$$

**(2) $f_{ij}>0\Leftrightarrow i\to j$（不同状态）：**

若 $i\to j$，则存在 $n\ge1$ 使 $p_{ij}^{(n)}>0$。由 (1)，$f_{ij}^{(1)},\ldots,f_{ij}^{(n)}$ 至少有一个为正，故 $f_{ij}>0$。

若 $f_{ij}>0$，则存在 $n\ge1$ 使 $f_{ij}^{(n)}>0$。由 (1)，

$$p_{ij}^{(n)}\ge f_{ij}^{(n)}p_{jj}^{(0)}=f_{ij}^{(n)}>0.$$

故 $i\to j$。同理 $i\leftrightarrow j$ 当且仅当 $f_{ij}>0,\ f_{ji}>0$（$i\ne j$）。

> 注：若 $i=j$，课件允许零步自反可达，不能据此推出正步首返概率大于零。

### 20. 常返态无穷次返回、非常返态有限次返回（第 40 页，定理 4）

若 $f_{ii}=1$，则从 $i$ 出发，经过有限次转移后以概率 1 回到 $i$。每次回到 $i$ 后再出发仍以概率 1 返回，故随时间推移无穷次访问 $i$ 的概率为 1。

若 $f_{ii}<1$，每次回到 $i$ 后均有正概率 $1-f_{ii}$ 不再返回。将“不再返回 $i$”看作成功，则首次成功出现的次数服从参数 $1-f_{ii}$ 的几何分布，平均访问次数（含第 0 步）为 $\dfrac1{1-f_{ii}}<\infty$。因此以概率 1 只有有限次返回。

### 21. 常返的判别（第 41 页，定理 5）

令

$$I_n=\begin{cases}1,&X_n=i,\\0,&X_n\ne i,\end{cases}\quad n=0,1,2,\ldots$$

则过程访问状态 $i$ 的总次数为 $\sum_{n=0}^\infty I_n$。

$$
\begin{aligned}
E\left[\sum_{n=0}^\infty I_n\mid X_0=i\right]
&=\sum_{n=0}^\infty E[I_n\mid X_0=i]\\
&=\sum_{n=0}^\infty P\{X_n=i\mid X_0=i\}\\
&=\sum_{n=0}^\infty p_{ii}^{(n)}.
\end{aligned}
$$

由定理 4，常返态访问次数几乎必然无穷，非常返态平均访问次数为 $\frac1{1-f_{ii}}$。故

$$i\text{ 是常返态}\iff\sum_{n=0}^\infty p_{ii}^{(n)}=\infty.$$

$$i\text{ 是非常返态}\iff\sum_{n=0}^\infty p_{ii}^{(n)}=\frac1{1-f_{ii}}<\infty.$$

### 22. 互通状态具有相同常返性（第 42 页，定理 6）

设 $i$ 为常返态，且 $i\leftrightarrow j$，则存在 $m,n\ge0$ 使 $p_{ij}^{(m)}>0,\ p_{ji}^{(n)}>0$。对任意 $s\ge0$，由 C-K 方程，

$$
p_{jj}^{(n+s+m)}
=\sum_{k\in I}\sum_{l\in I}p_{jk}^{(n)}p_{kl}^{(s)}p_{lj}^{(m)}
\ge p_{ji}^{(n)}p_{ii}^{(s)}p_{ij}^{(m)}.
$$

两边对 $s$ 求和，

$$
\sum_{s=0}^\infty p_{jj}^{(m+n+s)}
\ge p_{ji}^{(n)}p_{ij}^{(m)}\sum_{s=0}^\infty p_{ii}^{(s)}=\infty.
$$

由定理 5，$j$ 也为常返态。交换 $i,j$ 同理，故互通状态的常返性相同。

### 23. 全体常返态构成闭集（第 43 页，定理 7）

设 $i$ 为常返态且 $i\to j$。若从 $j$ 出发不能到达 $i$，则从 $i$ 出发以正概率到达 $j$ 后便不能返回 $i$，与 $i$ 常返矛盾。

故 $j\to i$，即 $i\leftrightarrow j$。由定理 6，$j$ 亦为常返态。

所以从常返态出发只能到达常返态，故所有常返态构成闭集。

### 24. 周期的两个最大公约数相等（第 48 页，引理 1）

令

$$d=\gcd\{n:n\ge1,p_{ii}^{(n)}>0\},\quad
t=\gcd\{n:n\ge1,f_{ii}^{(n)}>0\}.$$

因 $p_{ii}^{(n)}\ge f_{ii}^{(n)}$，有 $d\mid t$。以下证明 $t$ 是所有正返回步数的公约数。

当 $t>1$、$n=mt+r,\ 1\le r\le t-1$ 时，利用归纳法：

(1) $m=0$ 时，$n<t$，所有 $f_{ii}^{(k)}=0$（$1\le k\le n$），故 $p_{ii}^{(n)}=0$。

(2) 设对 $m=0,1,\ldots,N-1$ 结论成立，当 $m=N$ 时，

$$
\begin{aligned}
p_{ii}^{(Nt+r)}
&=\sum_{k=1}^{Nt+r} f_{ii}^{(k)}p_{ii}^{(Nt+r-k)}\\
&=f_{ii}^{(t)}p_{ii}^{((N-1)t+r)}+\cdots+f_{ii}^{(Nt)}p_{ii}^{(r)}=0.
\end{aligned}
$$

故 $t\nmid n$ 时 $p_{ii}^{(n)}=0$，从而 $t\mid d$。综上 $d=t$。（$t=1$ 时显然；返回集合为空时周期规定为 $\infty$。）

### 25. 互通状态的周期相同（第 49 页，定理 8）

若 $i\leftrightarrow j$ 且 $i\ne j$，则存在 $m,n\ge1$ 使 $p_{ij}^{(m)}>0,\ p_{ji}^{(n)}>0$。

由 C-K 方程，

$$p_{ii}^{(m+n)}\ge p_{ij}^{(m)}p_{ji}^{(n)}>0,$$

故 $d_i\mid(m+n)$。

对所有使 $p_{jj}^{(s)}>0$ 的 $s$，有

$$p_{ii}^{(m+s+n)}\ge p_{ij}^{(m)}p_{jj}^{(s)}p_{ji}^{(n)}>0,$$

故 $d_i\mid(m+s+n)$。于是 $d_i\mid s$，从而 $d_i\mid d_j$。

类似地可证 $d_j\mid d_i$。故 $d_i=d_j$。

### 26. 零常返态和遍历态的判别（第 50—51 页，定理 10）

设 $i$ 为周期 $d$ 的常返态，平均首次返回时间为 $\mu_i$。定理 9 给出

$$\lim_{n\to\infty}p_{ii}^{(nd)}=\frac{d}{\mu_i}.$$

**(1) $i$ 为零常返态 $\Leftrightarrow\lim_{n\to\infty}p_{ii}^{(n)}=0$：**

若零常返，则 $\mu_i=\infty$，由定理 9，$p_{ii}^{(nd)}\to0$，且 $m$ 不是 $d$ 的倍数时 $p_{ii}^{(m)}=0$，故 $p_{ii}^{(n)}\to0$。

反之，若 $p_{ii}^{(n)}\to0$ 而 $i$ 正常返，则 $\mu_i<\infty$，由定理 9 得 $p_{ii}^{(nd)}\to d/\mu_i>0$，矛盾，故 $i$ 为零常返态。

**(2) $i$ 为遍历态 $\Leftrightarrow\lim_{n\to\infty}p_{ii}^{(n)}=\dfrac1{\mu_i}>0$：**

必要性：$d=1$，$\mu_i<\infty$，由定理 9 可得。

充分性：若 $\displaystyle\lim_{n\to\infty}p_{ii}^{(n)}=1/\mu_i>0$，则 $\mu_i<\infty$，且由定理 9，$d/\mu_i=1/\mu_i$，所以 $d=1$，故为遍历态。

> 必须先知道 $i$ 为常返态；否则极限为零也可能是非常返态。

### 27. 互通的常返态同为正常返或同为零常返（第 53 页，定理 11）

若 $i,j$ 为常返态且 $i\leftrightarrow j$，存在正整数 $n,m$，使 $p_{ij}^{(n)}=\alpha>0,\ p_{ji}^{(m)}=\beta>0$。

对任意正整数 $r$，由 C-K 方程，

$$p_{ii}^{(n+r+m)}\ge p_{ij}^{(n)}p_{jj}^{(r)}p_{ji}^{(m)}=\alpha\beta p_{jj}^{(r)},$$

$$p_{jj}^{(n+r+m)}\ge p_{ji}^{(m)}p_{ii}^{(r)}p_{ij}^{(n)}=\alpha\beta p_{ii}^{(r)}.$$

若 $i$ 零常返，则 $p_{ii}^{(n+r+m)}\to0$，由第一式得 $p_{jj}^{(r)}\to0$，故 $j$ 零常返。反之同理，所以二者同为零常返或同为正常返。由定理 8，周期也相同。

### 28. 状态空间分解（第 54—55 页，定理 12）

记 $C$ 为全体常返态所构成的集合，$N=I-C$ 为非常返态全体。由定理 7 知 $C$ 为闭集。

将 $C$ 按互通关系分类：任取 $i_1\in C$，与 $i_1$ 互通的全部状态组成 $C_1$；从剩余状态中任取 $i_2$，组成 $C_2$；依次类推。

由互通是等价关系，各 $C_k$ 互不相交且分解唯一。由定理 6、7、8、11，每个 $C_k$ 均为常返态组成的不可约闭集，且类内状态同类型、同周期。因此

$$I=N+C_1+C_2+\cdots.$$

这里的 $+$ 表示互不相交集合的并。$N$ 可含多个非常返互通类。

### 29. 非常返态或零常返态的转移概率极限（第 62 页，定理 14）

若 $j$ 为非常返态或零常返态，则 $p_{jj}^{(n)}\to0$。

$$
\begin{aligned}
0\le p_{ij}^{(n)}
&=\sum_{k=1}^n f_{ij}^{(k)}p_{jj}^{(n-k)}\\
&=\sum_{k=1}^N f_{ij}^{(k)}p_{jj}^{(n-k)}
+\sum_{k=N+1}^n f_{ij}^{(k)}p_{jj}^{(n-k)}\\
&\le\sum_{k=1}^N f_{ij}^{(k)}p_{jj}^{(n-k)}
+\sum_{k=N+1}^\infty f_{ij}^{(k)}.
\end{aligned}
$$

先固定 $N$，令 $n\to\infty$，因 $p_{jj}^{(n)}\to0$，第一项趋于零。又 $\sum_{k=1}^\infty f_{ij}^{(k)}=f_{ij}\le1$ 收敛，故再令 $N\to\infty$，第二项也趋于零。

所以 $\displaystyle\lim_{n\to\infty}p_{ij}^{(n)}=0,\ \forall i\in I$。

### 30. 有限马氏链的状态分类（第 65—68 页，定理 13、推论 1）

**(1) 非空非常返态集 $N$ 不可能是闭集。**

反设 $N$ 闭，则任取 $i\in N$，$\sum_{j\in N}p_{ij}^{(n)}=1$。但 $j$ 是非常返态，由定理 14 得

$$1=\lim_{n\to\infty}\sum_{j\in N}p_{ij}^{(n)}=\sum_{j\in N}\lim_{n\to\infty}p_{ij}^{(n)}=0,$$

矛盾（$N$ 有限）。

**(2) 不可能全是非常返态。** 否则 $I=N$ 为闭集，与 (1) 矛盾。

**(3) 不存在零常返态。** 反设 $i$ 为零常返态，取 $C=\{j:i\leftrightarrow j\}$，则 $C$ 为有限不可约闭集，其中均为零常返态。由定理 14，

$$1=\lim_{n\to\infty}\sum_{j\in C}p_{ij}^{(n)}=\sum_{j\in C}\lim_{n\to\infty}p_{ij}^{(n)}=0,$$

矛盾。

**(4) 至少有一个正常返态。** 由 (2)、(3) 得。

**(5) 若链不可约，则各状态均正常返。** 因整个有限状态空间只有一个互通闭类，由 (4) 及定理 6、11 得。

**(6) 状态空间分解：** $I=N+C_1+\cdots+C_k$，由定理 12、(3) 可知各 $C_i$ 均为正常返闭互通类。

推论 1：若有一个零常返态，则其所在互通类均为零常返态，且为闭集。若该类有限，与 (3) 同样矛盾。故有无限多个零常返态。

### 31. 正常返态的转移概率极限（第 68—69 页，定理 15）

若 $j$ 为周期 $d$ 的正常返态，记

$$f_{ij}(r)=\sum_{m=0}^\infty f_{ij}^{(md+r)},\quad 0\le r\le d-1,\quad f_{ij}^{(0)}=0.$$

因 $n$ 不是 $d$ 的倍数时 $p_{jj}^{(n)}=0$，故令 $v-r=md$，

$$p_{ij}^{(nd+r)}=\sum_{v=0}^{nd+r}f_{ij}^{(v)}p_{jj}^{(nd+r-v)}
=\sum_{m=0}^n f_{ij}^{(md+r)}p_{jj}^{((n-m)d)}.$$

对 $1\le N\le n$，有

$$
\begin{aligned}
\sum_{m=0}^N f_{ij}^{(md+r)}p_{jj}^{((n-m)d)}
&\le p_{ij}^{(nd+r)}\\
&\le\sum_{m=0}^N f_{ij}^{(md+r)}p_{jj}^{((n-m)d)}
+\sum_{m=N+1}^\infty f_{ij}^{(md+r)}.
\end{aligned}
$$

固定 $N$，先令 $n\to\infty$，再令 $N\to\infty$，由定理 9 及首达概率级数收敛，得

$$\lim_{n\to\infty}p_{ij}^{(nd+r)}=f_{ij}(r)\frac{d}{\mu_j}.$$

特别地，当 $d=1$ 时，$\displaystyle\lim_{n\to\infty}p_{ij}^{(n)}=f_{ij}/\mu_j$。不可约常返链中 $f_{ij}=1$。

### 32. 平均访问次数、绝对分布极限及平稳分布不变性（第 70、73—74 页）

**(1) 平均访问次数（第 70 页）**

令 $I_n=1$（$X_n=j$），$I_n=0$（$X_n\ne j$），则

$$
E\left[\sum_{n=0}^\infty I_n\mid X_0=i\right]
=\sum_{n=0}^\infty E[I_n\mid X_0=i]
=\sum_{n=0}^\infty P\{X_n=j\mid X_0=i\}
=\sum_{n=0}^\infty p_{ij}^{(n)}.
$$

**(2) 绝对分布的极限（第 73 页）**

若链遍历，$\lim_{n\to\infty}p_{ij}^{(n)}=\pi_j$，与 $i$ 无关。则

$$
\lim_{n\to\infty}p_j(n)
=\lim_{n\to\infty}\sum_{i\in I}p_i(0)p_{ij}^{(n)}
=\sum_{i\in I}p_i(0)\pi_j=\pi_j.
$$

即 $\displaystyle\lim_{n\to\infty}p_j(n)=\lim_{n\to\infty}p_{ij}^{(n)}=\pi_j$。可列情形求和换序由 $\sum_i p_i(0)=1$ 保证支配收敛。

**(3) 初始分布为平稳分布（第 74 页）**

若初始分布 $\{p_j,j\in I\}$ 为平稳分布，则

$$p_j(1)=P\{X_1=j\}=\sum_{i\in I}p_ip_{ij}=p_j.$$

假设 $p_i(n-1)=p_i$，则

$$p_j(n)=\sum_{i\in I}p_i(n-1)p_{ij}=\sum_{i\in I}p_ip_{ij}=p_j.$$

故归纳得 $p_j=p_j(1)=p_j(2)=\cdots=p_j(n)$。对平稳分布 $\pi$，还有 $\pi=\pi P=\pi P^2=\cdots=\pi P^n$。

### 33. 遍历链存在唯一平稳分布（第 75 页，定理 16）

**存在性：** 遍历链的极限分布 $\pi_j=\lim_{n\to\infty}p_{ij}^{(n)}=1/\mu_j$。由 C-K 方程，

$$p_{ij}^{(n+1)}=\sum_{k\in I}p_{ik}^{(n)}p_{kj}.$$

两边取极限得

$$\pi_j=\sum_{k\in I}\pi_kp_{kj}.$$

又 $\sum_j\pi_j=1$，$\pi_j>0$，故 $\{\pi_j,j\in I\}$ 为平稳分布。

**唯一性：** 假设还存在平稳分布 $\{\tilde\pi_j,j\in I\}$，则

$$\tilde\pi_j=\sum_{i\in I}\tilde\pi_i p_{ij}^{(n)},\quad n=1,2,\ldots.$$

令 $n\to\infty$，有

$$\tilde\pi_j=\sum_{i\in I}\tilde\pi_i\lim_{n\to\infty}p_{ij}^{(n)}
=\sum_{i\in I}\tilde\pi_i\pi_j=\pi_j.$$

故平稳分布唯一且等于极限分布。

> 注：有限链直接换极限与求和；可列遍历链利用极限分布总概率为 1。

### 34. 不可约的非常返链或零常返链不存在平稳分布（第 76 页，推论 4）

反证法：假设存在平稳分布 $\{\pi_j,j\in I\}$，则

$$\pi_j=\sum_{i\in I}\pi_i p_{ij}^{(n)},\quad n=1,2,\ldots.$$

因 $j$ 是非常返态或零常返态，由定理 14，$p_{ij}^{(n)}\to0$，故

$$\pi_j=\lim_{n\to\infty}\sum_{i\in I}\pi_ip_{ij}^{(n)}
=\sum_{i\in I}\pi_i\cdot0=0,\quad j\in I.$$

这与 $\sum_{j\in I}\pi_j=1$ 矛盾，故不存在平稳分布。

### 35. 证明链的遍历性（第 78、80、82 页，例 18—20）

使用定理 17：有限链若存在正整数 $n_0$，使对一切 $i,j\in I$ 都有 $p_{ij}^{(n_0)}>0$，则该链遍历。

**例 18：** 两盒交换球，状态空间 $\{0,1,2\}$。

$$P=\begin{pmatrix}1/3&2/3&0\\2/9&5/9&2/9\\0&2/3&1/3\end{pmatrix},\qquad
P^{(2)}=P^2=\begin{pmatrix}7/27&16/27&4/27\\16/81&49/81&16/81\\4/27&16/27&7/27\end{pmatrix}.$$

$P^{(2)}$ 无零元，故链遍历。

**例 19：** 两个反射壁的随机游动。以 $\times$ 代表正元，

$$P^{(2)}=P^2\text{ 的正零模式为 }
\begin{pmatrix}\times&\times&\times&0&0\\\times&\times&\times&\times&0\\\times&\times&\times&\times&\times\\0&\times&\times&\times&\times\\0&0&\times&\times&\times\end{pmatrix}.$$

因为 $P^2$ 第 3 列和第 3 行全正，故 $P^{(4)}=P^4$ 全正，无零元，链遍历。

**例 20：**

$$P=\begin{pmatrix}0&1/3&2/3\\2/3&1/3&0\\1/3&0&2/3\end{pmatrix},\qquad P^{(2)}=P^2=
\begin{pmatrix}4/9&1/9&4/9\\2/9&1/3&4/9\\2/9&1/9&2/3\end{pmatrix}.$$

因此取 $n_0=2$，对一切 $i,j\in I$ 有 $p_{ij}^{(2)}>0$，故该链遍历。

---


## 作业中的证明

原题明确要求证明的四道题，按老师讲解顺序整理。考试前建议优先背熟这四题。

### 36. 第二次作业第 3 题：证明正态过程

设 $X(t)=X_0+Vt$，$X_0,V$ 相互独立且均服从 $N(0,1)$。

**证：** 设

$$
\boldsymbol X=\begin{pmatrix}X(t_1)\\X(t_2)\\\vdots\\X(t_n)\end{pmatrix}
=\begin{pmatrix}1&t_1\\1&t_2\\\vdots&\vdots\\1&t_n\end{pmatrix}
\begin{pmatrix}X_0\\V\end{pmatrix}=K\xi,
$$

其中

$$K=\begin{pmatrix}1&t_1\\1&t_2\\\vdots&\vdots\\1&t_n\end{pmatrix},\quad
\xi=\begin{pmatrix}X_0\\V\end{pmatrix}\sim N\left(\begin{pmatrix}0\\0\end{pmatrix},\begin{pmatrix}1&0\\0&1\end{pmatrix}\right).$$

故

$$\boldsymbol X\sim N\left(K\begin{pmatrix}0\\0\end{pmatrix},K\begin{pmatrix}1&0\\0&1\end{pmatrix}K^T\right)
=N\left(\begin{pmatrix}0\\\vdots\\0\end{pmatrix},KK^T\right).$$

故 $\{X(t),t\ge0\}$ 为正态过程。

### 37. 第二次作业第 4 题：平移后的维纳过程

已知 $\{W(t),t\ge0\}$ 为参数 $\sigma^2$ 的维纳过程，$\widetilde W(t)=W(t+a)-W(a)$，$a>0,t\ge0$。

**证：**

(1) $\widetilde W(0)=W(0+a)-W(a)=0$。

(2) 对任意 $n,\ t_1<t_2<\cdots<t_n$，其中 $t_1\ge0$，$\{\widetilde W(t),t\ge0\}$ 的一组增量为

$$\widetilde W(t_2)-\widetilde W(t_1),\ \widetilde W(t_3)-\widetilde W(t_2),\ldots,\widetilde W(t_n)-\widetilde W(t_{n-1}),$$

即

$$W(t_2+a)-W(t_1+a),\ W(t_3+a)-W(t_2+a),\ldots,W(t_n+a)-W(t_{n-1}+a).$$

此组增量正是维纳过程的一组增量，故相互独立。所以 $\{\widetilde W(t),t\ge0\}$ 是独立增量过程。

又因为 $\{W(t),t\ge0\}$ 为维纳过程，对 $0\le s<t$、$h>0$，

$$\widetilde W(t+h)-\widetilde W(s+h)=W(t+h+a)-W(s+h+a)$$

与 $\widetilde W(t)-\widetilde W(s)=W(t+a)-W(s+a)$ 同分布，故为平稳增量过程。

(3)

$$\widetilde W(t)-\widetilde W(s)=W(t+a)-W(s+a)\sim N(0,\sigma^2|t-s|).$$

由 (1)—(3)，$\{\widetilde W(t),t\ge0\}$ 为参数 $\sigma^2$ 的维纳过程。

原题均值及相关函数：$m_{\widetilde W}(t)=0$，

$$
\begin{aligned}
R_{\widetilde W}(t_1,t_2)
&=E[(W(t_1+a)-W(a))(W(t_2+a)-W(a))]\\
&=R_W(t_1+a,t_2+a)-R_W(a,t_1+a)-R_W(a,t_2+a)+R_W(a,a)\\
&=\sigma^2[\min\{t_1+a,t_2+a\}-a-a+a]\\
&=\sigma^2\min\{t_1,t_2\}.
\end{aligned}
$$

### 38. 第二次作业第 5 题：证明宽平稳过程

设 $X(t)=\xi\cos(\omega_0t+\eta)$，$\xi$ 与 $\eta$ 相互独立，$\eta\sim U(-\pi,\pi)$，$\xi$ 服从 Rayleigh 分布，$f_\xi(x)=\frac{x}{\sigma^2}e^{-x^2/(2\sigma^2)}$（$x\ge0$）。

**证：**

(1) 均值函数

$$
\begin{aligned}
m_X(t)&=E[\xi\cos(\omega_0t+\eta)]
=E(\xi)E[\cos(\omega_0t+\eta)]\\
&=E(\xi)\int_{-\pi}^{\pi}\cos(\omega_0t+\eta)\frac1{2\pi}d\eta\\
&=\left.E(\xi)\frac{\sin(\omega_0t+\eta)}{2\pi}\right|_{-\pi}^{\pi}=0.
\end{aligned}
$$

其中 $E(\xi)=\sqrt{\frac{\pi}{2}}\sigma$（有限），故均值为常数。

(2) 相关函数

$$R_X(t_1,t_2)=E(\xi^2)E[\cos(\omega_0t_1+\eta)\cos(\omega_0t_2+\eta)].$$

$$
\begin{aligned}
E(\xi^2)&=\int_0^{+\infty}x^2\frac{x}{\sigma^2}e^{-x^2/(2\sigma^2)}dx\\
&=\left.-x^2e^{-x^2/(2\sigma^2)}\right|_0^{+\infty}
+\int_0^{+\infty}2xe^{-x^2/(2\sigma^2)}dx=2\sigma^2.
\end{aligned}
$$

利用积化和差 $\cos\alpha\cos\beta=\frac12[\cos(\alpha+\beta)+\cos(\alpha-\beta)]$，

$$
\begin{aligned}
&E[\cos(\omega_0t_1+\eta)\cos(\omega_0t_2+\eta)]\\
&=\frac{1}{2\pi}\int_{-\pi}^{\pi}\frac12
[\cos(\omega_0(t_1+t_2)+2\eta)+\cos\omega_0(t_1-t_2)]d\eta\\
&=\frac12\cos\omega_0(t_1-t_2).
\end{aligned}
$$

故 $R_X(t_1,t_2)=\sigma^2\cos\omega_0(t_1-t_2)$，只与时差 $t_1-t_2$ 有关。

(3) $E[X^2(t)]=R_X(t,t)=\sigma^2<+\infty$，故为二阶矩过程。

由 (1)—(3)，$X(t)$ 为宽平稳过程。

### 39. 第四次作业第 1 题：联合概率公式

设 $\{X_n,n\ge0\}$ 为马尔可夫链，证明对任意 $i_1,\ldots,i_n\in I$ 和 $n\ge1$，

$$P\{X_1=i_1,\ldots,X_n=i_n\}=\sum_{i\in I}p_i p_{ii_1}p_{i_1i_2}\cdots p_{i_{n-1}i_n}.$$

**证：** 由乘法公式和马尔可夫性，

$$
\begin{aligned}
&P\{X_1=i_1,\ldots,X_n=i_n\}\\
&=P\{X_n=i_n\mid X_1=i_1,\ldots,X_{n-1}=i_{n-1}\}\\
&\qquad\cdot P\{X_1=i_1,\ldots,X_{n-1}=i_{n-1}\}\\
&=P\{X_n=i_n\mid X_{n-1}=i_{n-1}\}\cdot P\{X_1=i_1,\ldots,X_{n-1}=i_{n-1}\}\\
&=\cdots\\
&=P\{X_n=i_n\mid X_{n-1}=i_{n-1}\}\cdots P\{X_2=i_2\mid X_1=i_1\}P\{X_1=i_1\}\\
&=p_{i_{n-1}i_n}\cdots p_{i_1i_2}\sum_{i\in I}p_i p_{ii_1}\\
&=\sum_{i\in I}p_i p_{ii_1}p_{i_1i_2}\cdots p_{i_{n-1}i_n}.
\end{aligned}
$$

最后一步使用绝对概率公式 $P\{X_1=i_1\}=\sum_{i\in I}p_i p_{ii_1}$。

---

## 附：原作业中与证明直接相关的判断和推导

以下并非新增证明题，只保留原题的关键式。

**第三次作业第 1 题 (6)，条件二项：**

$$
P\{N(4)=6\mid N(6)=10\}
=\frac{P\{N(4)=6\}P\{N(6)-N(4)=4\}}{P\{N(6)=10\}}
=\frac{e^{-12}12^6/6!\cdot e^{-6}6^4/4!}{e^{-18}18^{10}/10!}
=\binom{10}{6}(4/6)^6(2/6)^4.
$$

**第四次作业第 5 题，状态分类：** 互通类 $\{1\},\{2\},\{3,4\}$，其中 $\{3,4\}$ 为闭类。$f_{11}=0,\ f_{22}=1/3$。状态 3 的首返概率

$$f_{33}^{(1)}=\frac13,\quad f_{33}^{(n)}=\frac12\left(\frac14\right)^{n-2}\ (n\ge2).$$

$$f_{33}=\frac13+\frac12\sum_{n=2}^\infty(1/4)^{n-2}=1,\qquad
\mu_3=\frac13+\frac12\sum_{n=2}^\infty n(1/4)^{n-2}=\frac{17}{9}.$$

状态 3、4 正常返且周期为 1；状态 1、2 非常返，周期分别为 $\infty,1$。分解 $I=N+C_1$，$N=\{1,2\},C_1=\{3,4\}$。原讲解的部分状态下标笔误以此为准。

**第五次作业第 1 题，状态分类：** 有限不可约链，各状态均有自环，故全部为遍历态。按老师首返法，

$$f_{11}^{(1)}=\frac59,\quad f_{11}^{(n)}=\frac13\left(\frac14\right)^{n-2}\ (n\ge2),$$

$$f_{11}=\frac59+\frac13\sum_{n=2}^\infty(1/4)^{n-2}=1,\qquad
\mu_1=\frac59+\frac13\sum_{n=2}^\infty n(1/4)^{n-2}=\frac{43}{27}.$$

因 1、2、3 互通，所以同为正常返，且 $d_1=d_2=d_3=1$。

**第五次作业第 2 题 (1)，遍历性：** 原题 $P$ 全正，取 $n_0=1$ 即可由定理 17 判遍历。

---

## 考前背诵顺序（个人复习建议，不是老师划定的考点）

1. **作业四道证明：** 36—39（矩阵 $K\xi$、平移维纳、宽平稳、联合概率）。
2. **短证明：** 1、2、3、5、6、15—18、21—23、25、33—35。
3. **泊松过程：** 8—14。
4. **马氏链较长证明：** 19、20、24、26—32。

课件第 50 页定理 9、第 71 页长期平均极限定理、第 77 页定理 17 只有结论，未额外编写证明。数学上必须注明的条件和原课件明显的下标笔误仍保留必要提示。
