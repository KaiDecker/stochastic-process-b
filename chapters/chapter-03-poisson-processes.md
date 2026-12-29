# 第三章 泊松过程｜复习笔记（严格课件版）

依据《第三章.pptx》整理，P 表示原 PPT 页码。仅保留课件的定义、公式、性质、例题及课件实际给出的证明或推导；未展开证明的结论不额外证明。隐藏页中的实际推导注明为隐藏页。

## 第一节 泊松过程的定义（P2–12）

### 1. 计数过程

$N(t)$ 表示 $(0,t]$ 中事件发生次数。$N(t)$ 为非负整数，随时间非减；$N(t)-N(s)$ 表示 $(s,t]$ 内次数。独立增量：不重叠时间区间的次数独立；平稳增量：次数分布仅取决于区间长度。

### 2. 齐次泊松过程的两种定义（必背）

**定义2（分布形式）：** $N(0)=0$；独立增量；对 $s\ge0,t>0$，

$$P[N(s+t)-N(s)=k]=e^{-\lambda t}\frac{(\lambda t)^k}{k!},\quad k=0,1,\ldots.$$

即增量服从 $P(\lambda t)$。自动具有平稳增量，强度 $\lambda=EN(t)/t>0$，单位为次数/时间。

**定义3（小区间形式）：** $N(0)=0$；平稳独立增量；当 $h\downarrow0$，

$$P(N(t+h)-N(t)=1)=\lambda h+o(h),$$
$$P(N(t+h)-N(t)\ge2)=o(h).$$

于是 $P(\Delta N=0)=1-\lambda h+o(h)$。$o(h)/h\to0$，表示多个事件在很小区间发生的概率是比 $h$ 更高阶的无穷小，并不是说有限的小区间内绝对不可能发生两次。

### 3. 两种定义的等价性证明（P5–9，完整推导）

**定义2 $\Rightarrow$ 定义3：** 设 $K=N(t+h)-N(t)\sim P(\lambda h)$。由 $e^{-\lambda h}=1-\lambda h+O(h^2)$，

$$P(K=1)=\lambda h e^{-\lambda h}=\lambda h+o(h),$$
$$P(K\ge2)=1-e^{-\lambda h}(1+\lambda h)=O(h^2)=o(h).$$

定义2还直接保证独立、平稳增量，故成立。

**定义3 $\Rightarrow$ 定义2：** 记 $p_k(t)=P(N(t)=k)$。由独立、平稳增量：

$$p_k(t+h)=\sum_{j=0}^k p_{k-j}(t)p_j(h).$$

当 $k=0$，$p_0(t+h)=p_0(t)[1-\lambda h+o(h)]$，移项除以 $h$ 并令 $h\downarrow0$，得到 $p'_0(t)=-\lambda p_0(t)$。初值 $p_0(0)=1$，所以 $p_0(t)=e^{-\lambda t}$。

当 $k\ge1$，把求和拆成 $j=0,1$ 和 $j\ge2$：

$$p_k(t+h)=p_k(t)(1-\lambda h)+p_{k-1}(t)\lambda h+o(h).$$

其中后面各项总和不超过 $P(N(h)\ge2)=o(h)$。故递推微分方程

$$p'_k(t)=-\lambda p_k(t)+\lambda p_{k-1}(t),\quad p_k(0)=0.$$

乘积分因子 $e^{\lambda t}$：

$$\frac{d}{dt}[e^{\lambda t}p_k(t)]=\lambda e^{\lambda t}p_{k-1}(t).$$

$k=1$ 时右端为 $\lambda$，积分得 $p_1(t)=\lambda te^{-\lambda t}$。假设 $p_{k-1}(t)=e^{-\lambda t}(\lambda t)^{k-1}/(k-1)!$，则

$$e^{\lambda t}p_k(t)=\int_0^t\frac{\lambda^k u^{k-1}}{(k-1)!}du=\frac{(\lambda t)^k}{k!}.$$

数学归纳法得 $p_k(t)=e^{-\lambda t}(\lambda t)^k/k!$ 对所有 $k\ge0$ 成立。由增量平稳性，任意长度 $t$ 的区间均有该分布，证毕。

**证明记忆线索：** 小区间 → 增量卷积 → 微分方程 → $p_0$ → 积分因子 → 归纳。

### 4. 典型计算（P10–12）

简记 $b_k(a)=e^{-a}a^k/k!$。

例1：$P(N(3)=4)=b_4(3\lambda)$；

$$P(N(3)=4,N(7.5)=6,N(11)=9)=b_4(3\lambda)b_2(4.5\lambda)b_3(3.5\lambda).$$

条件概率 $P(N(12)=13\mid N(3)=5)=b_8(9\lambda)$。关键：累计次数彼此不独立，拆成互不重叠区间的增量才独立。

例2（流星，每小时3颗）：

- 8–12点无流星：$e^{-12}$。
- 凌晨2点至少3颗：$1-e^{-6}(1+6+6^2/2!)$。
- 任意两小时少于2颗：$e^{-6}(1+6)$。
- 已知2–5点共10颗，求2–4点6颗：令 $A=N(4)-N(2),B=N(5)-N(4)$，独立且参数为6、3。$P(A=6\mid A+B=10)=b_6(6)b_4(3)/b_{10}(9)=\binom{10}{6}(2/3)^6(1/3)^4$。

## 第二节 泊松过程的基本性质（P13–25）

### 1. 数字特征（P13–14）

$$E[N(t)-N(s)]=D[N(t)-N(s)]=\lambda(t-s),\quad s<t.$$
$$m_N(t)=EN(t)=\lambda t,\quad D_N(t)=\lambda t,$$
$$R_N(s,t)=\lambda\min(s,t)+\lambda^2st,\qquad C_N(s,t)=\lambda\min(s,t).$$

**证明：** $s<t$ 时 $N(t)=N(s)+[N(t)-N(s)]$，后者与 $N(s)$ 独立。

$$E[N(s)N(t)]=EN^2(s)+EN(s)E[N(t)-N(s)]$$
$$=\lambda s+(\lambda s)^2+\lambda s\cdot\lambda(t-s)=\lambda s+\lambda^2st.$$

$s>t$ 对称，减去均值乘积即得协方差。

例3：每小时30名顾客，10点为0时刻，到13点期望人数90；任意3小时增量方差90。

### 2. 时间间隔与到达时间（P15–22）

$W_n$ 为第 $n$ 次事件到达时刻；$T_n=W_n-W_{n-1}$ 为第 $n-1$ 次到第 $n$ 次的时间间隔，$W_0=0$。

$$W_n=T_1+\cdots+T_n,\quad \{W_n\le t\}=\{N(t)\ge n\}.$$

**定理1：** $T_1,T_2,\ldots$ 相互独立且同服从 $Exp(\lambda)$。

$$P(T_n>t)=e^{-\lambda t},\quad f_{T_n}(t)=\lambda e^{-\lambda t}\ (t>0).$$

**证明（P17–18）：** $\{T_1>t\}=\{N(t)=0\}$，故 $P(T_1>t)=e^{-\lambda t}$。在第一到达时刻 $W_1=s$ 给定后，$T_2>t$ 当且仅当 $(s,s+t]$ 内无事件。由泊松过程的独立、平稳增量在到达时刻的延续性质，条件生存概率为 $e^{-\lambda t}$，不依赖 $s$。更一般地，给定 $T_1=s_1,\ldots,T_{n-1}=s_{n-1}$，$W_{n-1}=\sum s_i$，

$$P(T_n>t\mid T_1=s_1,\ldots,T_{n-1}=s_{n-1})=e^{-\lambda t}.$$

因此每个 $T_n$ 与前面整个间隔向量独立，并服从相同指数分布。由条件概率乘法公式得全体相互独立。

例4：每小时30人，平均每分钟0.5人。相继到达间隔大于2分钟：$e^{-1}$；小于4分钟：$1-e^{-2}$；1至3分钟：$e^{-0.5}-e^{-1.5}$。

**定理2：** $W_n\sim\Gamma(n,\lambda)$（Erlang分布），

$$F_{W_n}(t)=1-\sum_{k=0}^{n-1}e^{-\lambda t}\frac{(\lambda t)^k}{k!},\quad t\ge0,$$
$$f_{W_n}(t)=\frac{\lambda^nt^{n-1}e^{-\lambda t}}{(n-1)!},\quad t>0.$$

**证明（P20–21，按课件的无穷和求导）：** 第 $n$ 次到达不晚于 $t$ 等价于 $t$ 前至少发生 $n$ 次。故

$$F_{W_n}(t)=P(N(t)\ge n)=\sum_{j=n}^\infty e^{-\lambda t}\frac{(\lambda t)^j}{j!}.$$

对 $t$ 求导：

$$\begin{aligned} f_{W_n}(t)&=-\lambda\sum_{j=n}^\infty e^{-\lambda t}\frac{(\lambda t)^j}{j!}+\lambda\sum_{j=n}^\infty e^{-\lambda t}\frac{(\lambda t)^{j-1}}{(j-1)!}\\&=\lambda e^{-\lambda t}\frac{(\lambda t)^{n-1}}{(n-1)!}.\end{aligned}$$

两项级数下标错开一项，其余项相消。又 $W_n=\sum T_i$，故为 $n$ 个独立同服从指数分布的随机变量之和的分布。

由 P37 的 Gamma 分布性质：$EW_n=n/\lambda,\ DW_n=n/\lambda^2$。

例5：每小时3颗流星，第一颗的到达时间 $W_1\sim Exp(3)$，$F(t)=1-e^{-3t}$（$t\ge0$），否则0。

### 3. 到达时间的条件分布（P23–25，证明重点）

**已知 $N(t)=1$，则 $W_1\mid N(t)=1\sim U(0,t)$。证明：** 当 $0\le s<t$，

$$\begin{aligned}P(W_1\le s\mid N(t)=1)&=\frac{P(N(s)=1,N(t)-N(s)=0)}{P(N(t)=1)}\\&=\frac{\lambda s e^{-\lambda s}e^{-\lambda(t-s)}}{\lambda te^{-\lambda t}}=s/t.\end{aligned}$$

$s<0$ 为0，$s\ge t$ 为1；求导得密度 $1/t$（$0<s<t$）。

**定理3：** 已知 $N(t)=n$，到达时刻 $(W_1,\ldots,W_n)$ 与 $n$ 个 iid $U(0,t)$ 的顺序统计量分布相同，条件联合密度

$$f(w_1,\ldots,w_n\mid N(t)=n)=\frac{n!}{t^n},\quad 0<w_1<\cdots<w_n<t,$$

其余为0。

**证明（P25）：** 任取 $0<w_1<\cdots<w_n<t$，取很小 $h_j>0$ 使区间 $(w_j,w_j+h_j]$ 两两不交。要在各小区间恰好到达一次且其它区间无到达，由独立增量，其概率为

$$e^{-\lambda t}\prod_{j=1}^n\lambda h_j=e^{-\lambda t}\lambda^n\prod_jh_j.$$

除以 $P(N(t)=n)=e^{-\lambda t}(\lambda t)^n/n!$，再除以 $\prod h_j$ 并取极限，得到条件密度 $n!/t^n$。而 $n$ 个独立均匀变量无序联合密度为 $1/t^n$，排序的 $n!$ 种排列概率密度相同，所以其顺序统计量密度也是 $n!/t^n$，证毕。

注意：到达时刻已经排序，条件下不是彼此独立的均匀变量；只有无序的 $n$ 个位置对应独立均匀。

## 第三节 非齐次泊松过程（P26–29）

### 1. 两种定义

强度为非负函数 $\lambda(t)$，令累计强度（均值函数）$m(t)=\int_0^t\lambda(u)du$。$N(0)=0$，独立增量，且

$$N(t)-N(s)\sim P(m(t)-m(s))=P\left(\int_s^t\lambda(u)du\right),\quad s<t.$$

小区间等价形式（在强度连续点）：$P(\Delta N=1)=\lambda(t)h+o(h)$，$P(\Delta N\ge2)=o(h)$；$P(\Delta N=0)=1-\lambda(t)h+o(h)$。不再一般具有平稳增量。

### 2. 例6 地铁（P28–29，课件题解区间不一致）

6点为0时刻，强度为

$$\lambda(t)=\begin{cases}400+1200t,&0\le t\le1,\\1600,&1<t\le3,\\1600-1200(t-3),&3<t\le4.\end{cases}$$

课件 P28 题干问 8–10 点；P29 解答却改为 7–10 点，二者不一致。以下保留课件 P29 的解答，不将其当作 8–10 点的结果。

课件P29答案实际上计算7–10点（$[1,4]$），期望4200，对应概率 $e^{-4200}4200^{2500}/2500!$。请以考试题目实际时间为准，不要混用。

## 第四节 复合泊松过程（P30–34）

定义6：$N(t)$ 是强度 $\lambda$ 的泊松过程；$Y_k$ iid 且与整个 $N$ 独立；令

$$X(t)=\sum_{k=1}^{N(t)}Y_k$$

（$N(t)=0$ 时为空和0）。课件例：$N(t)$ 为商店顾客人数，$Y_k$ 为第 $k$ 名顾客的消费，$X(t)$ 为营业额。

### 定理4及证明（P31–33）

**(1) 独立增量。** 对 $t_0<\cdots<t_m$，

$$X(t_j)-X(t_{j-1})=\sum_{k=N(t_{j-1})+1}^{N(t_j)}Y_k.$$

给定各区间计数，增量来自互不重叠的 iid 变量块，条件独立，且每块条件分布仅依赖该块计数。各区间计数独立，取消条件后联合分布仍分解为各增量边缘分布的乘积，故独立增量。

**(2) 特征函数。** 设 $g_Y(u)=Ee^{iuY_1}$，则

$$\begin{aligned}g_X(t,u)&=E[E(e^{iuX(t)}\mid N(t))]\\&=\sum_{n=0}^\infty [g_Y(u)]^n e^{-\lambda t}(\lambda t)^n/n!\\&=\boxed{\exp[\lambda t(g_Y(u)-1)]}.\end{aligned}$$

利用了 iid 随机变量和的特征函数等于乘积。

**(3) 数字特征。** 令 $a=EY_1,b=EY_1^2<\infty$，

$$EX(t)=\lambda ta,\qquad DX(t)=\lambda tb.$$

课件特征函数法：$g_X'=\lambda tg_Y'g_X$，$g_X''=[\lambda tg_Y''+(\lambda t)^2(g_Y')^2]g_X$。由 $g_Y'(0)=ia,g_Y''(0)=-b$、$g_X(t,0)=1$，得 $EX=\lambda ta, EX^2=\lambda tb+(\lambda ta)^2$，减去均值平方即得方差。

**例7（P34）：** 每月平均5次索赔，赔付额 iid $U(2000,10000)$ 元，$EY=6000$，一年 $EN(12)=60$，故总赔付期望 $60\times6000=360000$ 元。

### 本章附录（P35–39）

泊松、指数分布见第一章表。Gamma分布一般形状参数 $\alpha>0$、率参数 $\lambda>0$：

$$f(x)=\frac{\lambda^\alpha x^{\alpha-1}e^{-\lambda x}}{\Gamma(\alpha)},\quad x>0,\quad \Gamma(\alpha)=\int_0^\infty u^{\alpha-1}e^{-u}du.$$

$EX=\alpha/\lambda,DX=\alpha/\lambda^2$，$\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$，整数 $n$ 时 $\Gamma(n)=(n-1)!$；$\alpha=1$ 即指数分布。P38 无正文。

**P39 随机个随机变量和的数学期望（课件证明）：** 若 $N$ 为非负整数随机变量且与独立同分布序列 $X_i$ 独立，令 $S=\sum_{i=1}^N X_i$，则

$$E(S)=E[E(S\mid N)]=\sum_n E(S\mid N=n)P(N=n)=\sum_n nEX_1 P(N=n)=EN\cdot EX_1.$$

---

# 本章考前附录

## 本章证明题背诵索引

只列课件实际给出的证明和推导；例题计算另列，不当作额外定理证明。

| 章节与课件页码 | 定理/证明型计算 | 记忆线索 |
|---|---|---|
| 三 P5–9 | 泊松过程两种定义等价 | 泰勒展开；卷积、微分方程、归纳 |
| 三 P13 | 泊松相关函数推导 | 把较晚时刻拆为较早时刻加独立增量 |
| 三 P16–18 | 到达间隔 iid 指数 | 零次到达、给定过去间隔 |
| 三 P20–21 | 到达时间Gamma分布 | $W_n\le t\iff N(t)\ge n$，求导 |
| 三 P23–25 | 条件均匀分布与顺序统计量 | 独立增量、条件概率、小区间联合密度 |
| 三 P31–33 | 复合泊松过程定理4 | 条件独立、特征函数、求导 |
| 三 P39（与第一章 P48–51 的随机和期望公式相衔接） | 随机个数个 iid 随机变量之和的期望 | 对随机个数条件化，再用全期望 |

## 本章公式速查

- $N(t)-N(s)\sim P(\lambda(t-s))$；$P(\Delta N=1)=\lambda h+o(h),\ P(\Delta N\ge2)=o(h)$。
- $EN(t)=DN(t)=\lambda t$；$C(s,t)=\lambda\min(s,t)$；$R(s,t)=C(s,t)+\lambda^2st$。
- $T_n\sim Exp(\lambda)$ iid；$W_n\sim\Gamma(n,\lambda)$；$W_n=\sum_{k=1}^nT_k$。
- $P(W_n\le t)=P(N(t)\ge n)$；$f_{W_n}(t)=\lambda^nt^{n-1}e^{-\lambda t}/(n-1)!$。
- 给定 $N(t)=n$，有序到达时间条件联合密度 $n!/t^n$（在有序区域）。
- 非齐次：区间参数 $\int_s^t\lambda(u)du$。
- 复合：$X(t)=\sum_{k=1}^{N(t)}Y_k$，$EX=\lambda tEY$，$DX=\lambda tEY^2$，$g_X(u)=e^{\lambda t(g_Y(u)-1)}$。

## 本章复习自查清单

- [ ] 能默写泊松过程两种定义并完整证明等价性。
- [ ] 能证明间隔指数、到达时间 Gamma、条件顺序统计量。
- [ ] 能计算非齐次积分参数与复合泊松数字特征，并证明复合过程定理。

**说明：** 泊松过程的两种定义等价性证明、到达时间和复合泊松过程证明均在正文展开；本附录只提供背诵索引与公式速查。
