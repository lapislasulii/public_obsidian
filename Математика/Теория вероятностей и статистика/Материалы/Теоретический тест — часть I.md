---
предмет: Теория вероятностей и статистика
раздел: Математика
тип: материал
семестр: 3
---

# Теоретический тест (часть I) — всё в одном месте

> [!info] Как устроен тест (по сливу вариантов другой группы)
> 4 задачи. Почти каждая = **«Дайте определение …» + короткое доказательство/вывод в 2–5 строк**. Доказательства — из одного-двух шагов: аксиомы, непрерывность вероятности, свойства интеграла, линейность $\mathbb E$.
> Слитые задачи (варианты 1, 8, 11) разобраны ниже в блоках **🎯 Из слива**.
> ⭐ — пункт выделен жирным в программе = **теоретический минимум**.

Обозначения как у Лимара: $(\Omega,\mathcal F,\mathsf P)$ (или $\mathcal A$), $F_X$, $p_X$ (на тесте может быть $f_X$ — то же самое), $\mathbb E$, $\mathbb D=\operatorname{Var}$.

---

## 1. Алгебра и σ-алгебра. Аксиомы. Свойства вероятности

**⭐ Операции над событиями.** $A\cup B$ (сумма, $A+B$), $A\cap B$ (произведение, $AB$), $\overline A=\Omega\setminus A$ (противоположное), $A\setminus B=A\overline B$. Законы де Моргана: $\overline{A\cup B}=\overline A\,\overline B$, $\overline{AB}=\overline A\cup\overline B$ (и для счётных наборов).

**⭐ Несовместные события:** $AB=\varnothing$.

**⭐ Алгебра событий.** Непустое $\mathfrak A\subseteq 2^\Omega$:
1. $A\in\mathfrak A\Rightarrow \overline A\in\mathfrak A$;
2. $A,B\in\mathfrak A\Rightarrow A\cup B\in\mathfrak A$ (конечные объединения).

**⭐ σ-алгебра.** Непустое $\mathcal F\subseteq 2^\Omega$:
1. $A\in\mathcal F\Rightarrow\overline A\in\mathcal F$;
2. $A_1,A_2,\ldots\in\mathcal F\Rightarrow\bigcup_{k=1}^\infty A_k\in\mathcal F$.

*Следствия (доказываются в одну строку):* возьмём $A\in\mathcal F$: $\Omega=A\cup\overline A\in\mathcal F$, $\varnothing=\overline\Omega\in\mathcal F$; $\bigcap A_k=\overline{\bigcup\overline{A_k}}\in\mathcal F$ (де Морган); $A\setminus B=A\cap\overline B\in\mathcal F$.
Любая σ-алгебра — алгебра (взять $A_3=A_4=\dots=\varnothing$). На конечном $\Omega$ любая алгебра — σ-алгебра (в счётном наборе лишь конечно много различных множеств).

**Минимальная σ-алгебра** $\sigma(\mathfrak A)$ — пересечение всех σ-алгебр, содержащих $\mathfrak A$. Пример: $\sigma(\{A\})=\{\varnothing,A,\overline A,\Omega\}$. **Борелевская** $\mathcal B(\mathbb R)=\sigma(\text{интервалы})$.

**⭐ Аксиомы вероятности.** $\mathsf P:\mathcal F\to\mathbb R$:
1. $\mathsf P(A)\ge 0$;
2. $\mathsf P(\Omega)=1$;
3. (счётная аддитивность) $A_i$ попарно несовместны $\Rightarrow \mathsf P\big(\bigsqcup_{i=1}^\infty A_i\big)=\sum_{i=1}^\infty \mathsf P(A_i)$.

**Вероятностное пространство** — тройка $(\Omega,\mathcal F,\mathsf P)$. Примеры: классическое ($|\Omega|<\infty$, $\mathsf P(A)=|A|/|\Omega|$), дискретное ($\mathsf P(A)=\sum_{\omega_i\in A}p_i$), геометрическое ($\mathsf P(A)=\lambda(A)/\lambda(\Omega)$).

**Свойства (с доказательствами):**
- $\mathsf P(\varnothing)=0$: $\Omega=\Omega\sqcup\varnothing\sqcup\varnothing\sqcup\dots$ ⇒ $1=1+\sum\mathsf P(\varnothing)$ ⇒ $\mathsf P(\varnothing)=0$. Отсюда же конечная аддитивность.
- ⭐ $\mathsf P(\overline A)=1-\mathsf P(A)$: $\Omega=A\sqcup\overline A$ ⇒ $1=\mathsf P(A)+\mathsf P(\overline A)$.
- $A\subseteq B\Rightarrow \mathsf P(B\setminus A)=\mathsf P(B)-\mathsf P(A)$ и $\mathsf P(A)\le\mathsf P(B)$: $B=A\sqcup(B\setminus A)$.
- $0\le\mathsf P(A)\le 1$: $A\subseteq\Omega$ + монотонность.
- $\mathsf P(A\cup B)=\mathsf P(A)+\mathsf P(B)-\mathsf P(AB)$: $A\cup B=A\sqcup(B\setminus AB)$.
- $\mathsf P(A\cup B)=1-\mathsf P(\overline A\,\overline B)$ (де Морган).
- Полуаддитивность: $\mathsf P(\bigcup A_k)\le\sum\mathsf P(A_k)$.

**⭐ Формула включений-исключений.**
$$\mathsf P\Big(\bigcup_{k=1}^n A_k\Big)=\sum_{m=1}^n(-1)^{m-1}\!\!\sum_{k_1<\dots<k_m}\!\!\mathsf P(A_{k_1}\cdots A_{k_m}).$$
Для трёх: $\mathsf P(A\cup B\cup C)=\mathsf P(A)+\mathsf P(B)+\mathsf P(C)-\mathsf P(AB)-\mathsf P(AC)-\mathsf P(BC)+\mathsf P(ABC)$. Доказательство — индукция по $n$ через формулу для двух.

**Непрерывность вероятности** (эквивалентна счётной аддитивности при конечной):
- снизу: $A_n\uparrow A=\bigcup A_n\Rightarrow\mathsf P(A_n)\to\mathsf P(A)$;
- сверху: $B_n\downarrow B=\bigcap B_n\Rightarrow\mathsf P(B_n)\to\mathsf P(B)$.

*Доказательство снизу:* $A=A_1\sqcup(A_2\setminus A_1)\sqcup\dots$ ⇒ $\mathsf P(A)=\lim_n\big[\mathsf P(A_1)+\sum_{k=2}^n\mathsf P(A_k\setminus A_{k-1})\big]=\lim\mathsf P(A_n)$. Сверху — переходом к дополнениям.

> [!tip] Это главный инструмент для доказательств свойств $F_X$ — запомни обе формулировки.

---

## 2. Случайная величина. Распределение. Функция распределения

**⭐ Случайная величина** — функция $X:\Omega\to\mathbb R$, измеримая: $\forall B\in\mathcal B(\mathbb R)$: $X^{-1}(B)=\{\omega: X(\omega)\in B\}\in\mathcal F$.
*Зачем:* чтобы $\mathsf P(X\in B)$ было определено.

**⭐ Распределение** $X$ — мера $P_X(B)=\mathsf P(X\in B)=\mathsf P(X^{-1}(B))$, $B\in\mathcal B(\mathbb R)$.
Пример (разные СВ, одно распределение): $\Omega=\{0,1\}$ равновероятно, $X(\omega)=\omega$, $Y(\omega)=1-\omega$: $P_X=P_Y$, но $\mathsf P(X=Y)=0$.

**⭐ Функция распределения:** $F_X(t)=\mathsf P(X\le t)=P_X((-\infty,t])$.

**Свойства $F_X$ (+ доказательства):**
1. $0\le F_X\le1$ — это вероятность.
2. **Не убывает:** $t_1<t_2\Rightarrow\{X\le t_1\}\subseteq\{X\le t_2\}$ ⇒ $F(t_1)\le F(t_2)$.
3. **$\lim_{t\to+\infty}F_X(t)=1$, $\lim_{t\to-\infty}F_X(t)=0$.**
4. **Непрерывна справа:** $t_n\downarrow t\Rightarrow\{X\le t_n\}\downarrow\{X\le t\}$ ⇒ по непрерывности сверху $F(t_n)\to F(t)$.

> [!example] 🎯 Из слива (в. 8, з. 1): докажите $\lim_{x\to+\infty}F_X(x)=1$
> $F_X$ монотонна ⇒ предел существует, достаточно взять $x_n=n\to\infty$. События $A_n=\{X\le n\}$ возрастают: $A_n\subseteq A_{n+1}$, и $\bigcup_n A_n=\Omega$ (у каждого $\omega$ число $X(\omega)$ конечно, значит $X(\omega)\le n$ при больших $n$). По непрерывности снизу: $F_X(n)=\mathsf P(A_n)\to\mathsf P(\Omega)=1$.
> Аналогично $-\infty$: $\{X\le -n\}\downarrow\varnothing$ ⇒ $F_X(-n)\to\mathsf P(\varnothing)=0$.

> [!example] 🎯 Из слива (в. 11, з. 1): выразите $\mathsf P(a<X\le b)$ через $F_X$
> $\{X\le b\}=\{X\le a\}\sqcup\{a<X\le b\}$ (при $a<b$), значит $F_X(b)=F_X(a)+\mathsf P(a<X\le b)$:
> $$\mathsf P(a<X\le b)=F_X(b)-F_X(a).$$

Ещё: $\mathsf P(X=t)=F(t)-F(t-0)$ (скачок); $\mathsf P(X<t)=F(t-0)$; $\mathsf P(X>t)=1-F(t)$.

**Теорема о достаточности:** любая $F$ с 2–4 — функция распределения некоторой СВ; $F$ однозначно задаёт распределение.

**Дискретная СВ:** $\exists$ не более чем счётное $E$, $\mathsf P(X\in E)=1$. $F$ — ступенчатая: $F(t)=\sum_{x_k\le t}p_k$. Вырожденная $X\equiv c$: $F=\mathbb 1\{t\ge c\}$, плотности нет (скачок 1).

---

## 3. ⭐ Абсолютно непрерывные СВ. Плотность

**⭐ Определение.** $X$ (и $P_X$) абсолютно непрерывна, если $\exists\,p_X:\mathbb R\to\mathbb R$ такая, что
$$\mathsf P(X\in B)=\int_B p_X(x)\,dx\quad\forall B\in\mathcal B(\mathbb R).$$
$p_X$ — **плотность распределения**.

**⭐ Свойства плотности:**
1. $p_X\ge0$ (почти всюду).
2. **Нормировка** $\int_{-\infty}^{+\infty}p_X(x)\,dx=1$.
3. $F_X(t)=\int_{-\infty}^t p_X(x)\,dx$; $F_X$ **непрерывна**; $F_X'(t)=p_X(t)$ почти всюду (в точках непрерывности $p_X$).
4. $\mathsf P(X=a)=0$ для любого $a$ ⇒ $\mathsf P(a<X\le b)=\mathsf P(a\le X\le b)=\dots=\int_a^bp_X=F(b)-F(a)$.
5. $\mathsf P(x_0\le X\le x_0+h)\approx p_X(x_0)h$; плотность — не вероятность, может быть $>1$ (например, $U[0,\tfrac12]$: $p=2$).

> [!example] 🎯 Из слива (в. 8, з. 2): докажите $\int_{-\infty}^{+\infty}f_X(x)\,dx=1$
> Возьмём в определении $B=\mathbb R$: $\int_{\mathbb R}f_X(x)\,dx=\mathsf P(X\in\mathbb R)=\mathsf P(\Omega)=1$.
> (Вариант через $F$: $\int_{-\infty}^{+\infty}f_X=\lim_{t\to+\infty}\int_{-\infty}^tf_X=\lim_{t\to+\infty}F_X(t)=1$.)

> [!example] 🎯 Из слива (в. 11, з. 2): докажите $\mathsf P(X=a)=0$
> Способ 1: $\mathsf P(X=a)=\int_{\{a\}}p_X(x)\,dx=0$ — интеграл по множеству меры (длины) нуль.
> Способ 2: $\{X=a\}\subseteq\{a-\tfrac1n<X\le a\}$ ⇒ $0\le\mathsf P(X=a)\le F(a)-F(a-\tfrac1n)=\int_{a-1/n}^ap_X\to0$, т.к. $F$ — интеграл с переменным верхним пределом, т.е. непрерывна.

---

## 4. ⭐ Равномерное распределение $U[a,b]$

$$p_X(x)=\frac{1}{b-a}\mathbb 1_{[a,b]}(x),\qquad F_X(t)=\begin{cases}0,&t<a\\ \dfrac{t-a}{b-a},&a\le t\le b\\ 1,&t>b\end{cases}$$
Смысл: вероятность попасть в отрезок $\subseteq[a,b]$ пропорциональна его длине (геометрическая вероятность).
Линейность: $X\sim U[a,b]$, $c>0$ ⇒ $cX+d\sim U[ca+d,\,cb+d]$.
$\mathbb EX=\dfrac{a+b}2$, $\mathbb DX=\dfrac{(b-a)^2}{12}$, медиана $\dfrac{a+b}{2}$, мода — любая точка $[a,b]$.

---

## 5. ⭐ Нормальное распределение

**⭐ Определение.** $X\sim\mathcal N(\mu,\sigma^2)$, $\mu\in\mathbb R$, $\sigma>0$:
$$p_X(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\Big(-\frac{(x-\mu)^2}{2\sigma^2}\Big).$$
Стандартное: $\mathcal N(0,1)$, $\varphi(x)=\frac1{\sqrt{2\pi}}e^{-x^2/2}$. $\mathbb EX=\mu$, $\mathbb DX=\sigma^2$.

**⭐ Линейное преобразование.** $X\sim\mathcal N(\mu,\sigma^2)$, $a\neq0$ ⇒ $aX+b\sim\mathcal N(a\mu+b,\,a^2\sigma^2)$.
*Доказательство* (через $F$, $a>0$): $F_Y(t)=\mathsf P(aX+b\le t)=F_X\big(\tfrac{t-b}a\big)$ ⇒ $p_Y(t)=\frac1a p_X\big(\tfrac{t-b}a\big)=\frac{1}{a\sigma\sqrt{2\pi}}\exp\Big(-\frac{(t-b-a\mu)^2}{2a^2\sigma^2}\Big)$ — плотность $\mathcal N(a\mu+b,a^2\sigma^2)$. При $a<0$ — так же, получится $\frac1{|a|}$. (Или сразу теоремой из п. 7.)

**Стандартизация (задача с фото, в. 1):** $Y=\dfrac{X-\mu}{\sigma}=\frac1\sigma X-\frac\mu\sigma$, т.е. $a=\frac1\sigma>0$, $b=-\frac\mu\sigma$ ⇒ $Y\sim\mathcal N\big(\frac\mu\sigma-\frac\mu\sigma,\ \frac{\sigma^2}{\sigma^2}\big)=\mathcal N(0,1)$.

**Специальные функции:**
- $\Phi(t)=\dfrac1{\sqrt{2\pi}}\displaystyle\int_{-\infty}^te^{-x^2/2}dx$ — ф. р. $\mathcal N(0,1)$; $\Phi(0)=\frac12$, $\Phi(-t)=1-\Phi(t)$.
- $\Phi_0(t)=\dfrac1{\sqrt{2\pi}}\displaystyle\int_0^te^{-x^2/2}dx$ — функция Лапласа; нечётная, $\Phi_0(0)=0$; $\Phi=\frac12+\Phi_0$.
- $\operatorname{erf}(x)=\dfrac2{\sqrt\pi}\displaystyle\int_0^xe^{-t^2}dt$; $\operatorname{erf}(x)=2\Phi_0(\sqrt2x)$, $\Phi(t)=\frac12+\frac12\operatorname{erf}\big(\tfrac t{\sqrt2}\big)$.
- $F_X(t)=\Phi\big(\frac{t-\mu}\sigma\big)$ для $X\sim\mathcal N(\mu,\sigma^2)$.
- Правило $c$ сигм: $\mathsf P(|X-\mu|\le c\sigma)=2\Phi(c)-1=2\Phi_0(c)$: $0.683,\ 0.954,\ 0.997$ при $c=1,2,3$.

---

## 6. Экспоненциальное и Коши

**$\operatorname{Exp}(\lambda)$, $\lambda>0$:** $p(x)=\lambda e^{-\lambda x}\mathbb 1\{x\ge0\}$, $F(t)=(1-e^{-\lambda t})\mathbb 1\{t\ge0\}$. $\mathbb EX=\frac1\lambda$, $\mathbb DX=\frac1{\lambda^2}$, медиана $\frac{\ln2}\lambda$, мода $0$. Отсутствие памяти: $\mathsf P(X>s+t\mid X>s)=\mathsf P(X>t)$. Время ожидания.

**$\operatorname{Cauchy}(\mu,\gamma)$, $\gamma>0$:** $p(x)=\dfrac{1}{\pi\gamma\big(1+(\frac{x-\mu}\gamma)^2\big)}$, стандартное: $\dfrac1{\pi(1+x^2)}$, $F(t)=\frac12+\frac1\pi\arctan\frac{t-\mu}\gamma$. Тяжёлые хвосты, **моментов нет** (см. п. 11). Медиана и мода $=\mu$.

---

## 7. Теорема о плотности преобразования

**Теорема.** $X$ абсолютно непрерывна с плотностью $p_X$; $g$ — гладкая строго монотонная (биекция, $g'\neq0$), $Y=g(X)$. Тогда
$$p_Y(y)=p_X\big(g^{-1}(y)\big)\,\big|(g^{-1})'(y)\big|=\frac{p_X(g^{-1}(y))}{|g'(g^{-1}(y))|}$$
для $y$ из образа $g$, и $0$ вне.

*Доказательство* ($g\uparrow$): $F_Y(y)=\mathsf P(g(X)\le y)=\mathsf P(X\le g^{-1}(y))=F_X(g^{-1}(y))$; дифференцируем: $p_Y=p_X(g^{-1}(y))(g^{-1})'(y)$. Для $g\downarrow$: $F_Y=1-F_X(g^{-1}(y))$, производная со знаком минус, а $(g^{-1})'<0$ ⇒ модуль.

**Обобщение (кусочно-монотонная $g$):** $p_Y(y)=\sum_{j:\,g(x_j)=y}\dfrac{p_X(x_j)}{|g'(x_j)|}$ — сумма по всем прообразам. Пример: $Y=|X|$, $X\sim\mathcal N(0,1)$: $p_Y(y)=2\varphi(y)=\sqrt{\tfrac2\pi}e^{-y^2/2}$ при $y>0$.

---

## 8. ⭐ Случайные векторы. Совместная функция распределения

**⭐ Случайный вектор** $(X_1,\dots,X_n)^\top$ — каждая $X_i$ случайная величина (эквивалентно: $X:\Omega\to\mathbb R^n$ измеримо относительно $\mathcal B(\mathbb R^n)$).
**⭐ Совместное распределение:** $P_X(B)=\mathsf P(X\in B)$, $B\in\mathcal B(\mathbb R^n)$.
**⭐ Совместная функция распределения:**
$$F_{X,Y}(x,y)=\mathsf P(X\le x,\ Y\le y)=\mathsf P(\{X\le x\}\cap\{Y\le y\}).$$

**Свойства:**
1. $0\le F\le1$.
2. **Не убывает по каждому аргументу.**
3. $F\to0$, если хотя бы один аргумент $\to-\infty$; $F\to1$, если все $\to+\infty$.
4. Непрерывна справа по каждому аргументу.
5. Маргинальная: $F_X(x)=\lim_{y\to+\infty}F_{X,Y}(x,y)$ (непрерывность снизу: $\{X\le x,Y\le n\}\uparrow\{X\le x\}$).
6. Прямоугольник: $\mathsf P(x_1<X\le x_2,\ y_1<Y\le y_2)=F(x_2,y_2)-F(x_1,y_2)-F(x_2,y_1)+F(x_1,y_1)\ge0$.

> [!example] 🎯 Из слива (в. 11, з. 3): докажите, что $F_{X,Y}$ не убывает по каждому аргументу
> Пусть $x_1<x_2$, $y$ фиксировано. $\{X\le x_1\}\subseteq\{X\le x_2\}$ ⇒ $\{X\le x_1,\,Y\le y\}\subseteq\{X\le x_2,\,Y\le y\}$ ⇒ по монотонности вероятности $F(x_1,y)\le F(x_2,y)$. По $y$ — симметрично.

Независимость: $X_1,\dots,X_n$ независимы $\iff F=\prod F_{X_i}$ ($\iff p=\prod p_{X_i}$ в а.н. случае).

---

## 9. ⭐ Абсолютно непрерывные векторы. Маргинальные плотности

**⭐ Определение.** $(X,Y)$ абсолютно непрерывен, если $\exists\,p_{X,Y}\ge0$ (совместная плотность):
$$\mathsf P((X,Y)\in B)=\iint_B p_{X,Y}(x,y)\,dx\,dy\quad\forall B\in\mathcal B(\mathbb R^2).$$
Свойства: $\iint_{\mathbb R^2}p_{X,Y}=1$; $F_{X,Y}(x,y)=\int_{-\infty}^x\!\int_{-\infty}^yp_{X,Y}$; $p_{X,Y}=\dfrac{\partial^2F_{X,Y}}{\partial x\,\partial y}$ п.в.; $\mathsf P(a<X\le b,c<Y\le d)=\int_a^b\!\int_c^dp_{X,Y}\,dy\,dx$.

> [!example] 🎯 Из слива (в. 8, з. 3): докажите $\iint_{\mathbb R^2}f_{X,Y}=1$
> $B=\mathbb R^2$: $\iint_{\mathbb R^2}f_{X,Y}(x,y)\,dx\,dy=\mathsf P((X,Y)\in\mathbb R^2)=\mathsf P(\Omega)=1$.

**⭐ Маргинальные величины** — компоненты $X$, $Y$ вектора; **маргинальное распределение** $P_X(B)=\mathsf P((X,Y)\in B\times\mathbb R)$.
**⭐ Теорема (плотность маргинального закона):**
$$p_X(x)=\int_{-\infty}^{+\infty}p_{X,Y}(x,y)\,dy,\qquad p_Y(y)=\int_{-\infty}^{+\infty}p_{X,Y}(x,y)\,dx.$$
*Доказательство:* $\mathsf P(X\in B)=\mathsf P((X,Y)\in B\times\mathbb R)=\int_B\Big(\int_{\mathbb R}p_{X,Y}(x,y)\,dy\Big)dx$ (Фубини) — значит внутренний интеграл и есть плотность $X$ по определению.

> [!example] 🎯 Задача с фото (в. 1, з. 3): $\int_{-\infty}^{+\infty}f_X(x)\,dx=1$, где $f_X$ — маргинальная
> $\int_{\mathbb R}f_X(x)\,dx=\int_{\mathbb R}\int_{\mathbb R}f_{X,Y}(x,y)\,dy\,dx=\iint_{\mathbb R^2}f_{X,Y}=\mathsf P((X,Y)\in\mathbb R^2)=1$.

Пример: $p=2$ на $0<x<y<1$ ⇒ $p_X=2(1-x)$, $p_Y=2y$ на $(0,1)$.

**Преобразования векторов.** $Z=g(X,Y)$: $\mathsf P(Z\in B)=\iint_{\{(x,y):g(x,y)\in B\}}p_{X,Y}\,dx\,dy$. Линейные: $Y=AX+b$ ⇒ $\mathbb EY=A\mathbb EX+b$, $\operatorname{Cov}Y=A\operatorname{Cov}(X)A^\top$; если $X\sim\mathcal N(0,E_n)$, то $AX+b\sim\mathcal N(b,AA^\top)$. Свёртка (независимые): $p_{X+Y}(t)=\int p_X(t-y)p_Y(y)\,dy$.
Стандартный гауссовский вектор: $p(x)=(2\pi)^{-n/2}e^{-\|x\|^2/2}$. Равномерный на $D$: $p=\mathbb 1_D/\operatorname{vol}D$.

---

## 10. ⭐ Матожидание, дисперсия, СКО

**⭐ Математическое ожидание:**
- дискретно: $\mathbb EX=\sum_kx_kp_k$ (если $\sum|x_k|p_k<\infty$);
- а.н.: $\mathbb EX=\int_{\mathbb R}x\,p_X(x)\,dx$ (если $\int|x|p_X<\infty$, т.е. $\mathbb E|X|<\infty$).
- Функция: $\mathbb Eg(X)=\int g(x)p_X(x)\,dx$; $\mathbb Eg(X,Y)=\iint g\,p_{X,Y}$.

**Свойства $\mathbb E$:** $\mathbb Ec=c$; $\mathbb E(aX+b)=a\mathbb EX+b$; $\mathbb E(X+Y)=\mathbb EX+\mathbb EY$ (всегда); $X\ge0\Rightarrow\mathbb EX\ge0$; $X\le Y\Rightarrow\mathbb EX\le\mathbb EY$; независимы ⇒ $\mathbb E(XY)=\mathbb EX\,\mathbb EY$; $X\ge0$: $\mathbb EX=\int_0^\infty(1-F(x))dx$.

> [!example] 🎯 Из слива (в. 1 и 8, з. 4): плотность симметрична, $\mathbb E|X|<\infty$ ⇒ $\mathbb EX=0$
> $\mathbb E|X|<\infty$ ⇒ интеграл $\int_{\mathbb R}x f_X(x)dx$ сходится абсолютно, его можно разбить:
> $$\mathbb EX=\int_{-\infty}^0xf_X(x)\,dx+\int_0^{+\infty}xf_X(x)\,dx.$$
> В первом замена $x=-u$: $\int_{-\infty}^0xf_X(x)dx=\int_{+\infty}^{0}(-u)f_X(-u)(-du)=-\int_0^{+\infty}uf_X(u)\,du$ (симметрия $f_X(-u)=f_X(u)$).
> Слагаемые равны по модулю и противоположны по знаку, оба конечны ⇒ $\mathbb EX=0$.
> *Короче:* замена $x\to-x$ во всём интеграле даёт $\mathbb EX=-\mathbb EX$, а т.к. $\mathbb EX$ конечно, $\mathbb EX=0$.
> **Зачем условие $\mathbb E|X|<\infty$:** иначе получим $\infty-\infty$ (Коши — симметрична, но $\mathbb EX$ не существует).

**⭐ Дисперсия:** $\mathbb DX=\operatorname{Var}X=\mathbb E(X-\mathbb EX)^2$.
**Вывод формулы:** $\mathbb E(X-\mathbb EX)^2=\mathbb E\big(X^2-2X\mathbb EX+(\mathbb EX)^2\big)=\mathbb EX^2-2(\mathbb EX)^2+(\mathbb EX)^2=\mathbb EX^2-(\mathbb EX)^2$.

**Свойства $\mathbb D$:**
- $\mathbb DX\ge0$; $\mathbb DX=0\iff X=\text{const}$ п.н. (неотрицательная $(X-\mathbb EX)^2$ с нулевым средним равна 0 п.н.).
- $\mathbb D(aX+b)=a^2\mathbb DX$: $\mathbb D(aX+b)=\mathbb E(aX+b-a\mathbb EX-b)^2=a^2\mathbb E(X-\mathbb EX)^2$.
- $\mathbb D(X\pm Y)=\mathbb DX+\mathbb DY\pm2\operatorname{Cov}(X,Y)$; независимы ⇒ $\mathbb D(X+Y)=\mathbb DX+\mathbb DY$.
- $\mathbb EX=\arg\min_c\mathbb E(X-c)^2$, минимум $=\mathbb DX$.

**⭐ Среднее квадратическое отклонение:** $\sigma_X=\sqrt{\mathbb DX}$ (в тех же единицах, что $X$).
$\sigma_{aX+b}=\sqrt{a^2\mathbb DX}=|a|\sigma_X$ — **если конечно** (ответ на в. 11, з. 4: связь $\sigma^2_X=\mathbb DX$, $\sigma_{aX+b}=|a|\sigma_X$).

**Неравенства.** Маркова: $X\ge0$, $c>0$: $\mathsf P(X\ge c)\le\frac{\mathbb EX}c$. Чебышёва: $\mathsf P(|X-\mathbb EX|\ge\varepsilon)\le\frac{\mathbb DX}{\varepsilon^2}$ (Марков для $(X-\mathbb EX)^2$ и $\varepsilon^2$).

---

## 11. Моменты конкретных распределений

| | $\mathbb EX$ | $\mathbb DX$ |
|---|---|---|
| ⭐ $U[a,b]$ | $\frac{a+b}2$ | $\frac{(b-a)^2}{12}$ |
| ⭐ $\mathcal N(\mu,\sigma^2)$ | $\mu$ | $\sigma^2$ |
| $\operatorname{Exp}(\lambda)$ | $\frac1\lambda$ | $\frac1{\lambda^2}$ |
| Коши | нет | нет |

**$U[a,b]$:** $\mathbb EX=\frac1{b-a}\int_a^bx\,dx=\frac{b^2-a^2}{2(b-a)}=\frac{a+b}2$; $\mathbb EX^2=\frac{b^3-a^3}{3(b-a)}=\frac{a^2+ab+b^2}3$; $\mathbb DX=\frac{a^2+ab+b^2}{3}-\frac{(a+b)^2}4=\frac{(b-a)^2}{12}$.

**$\mathcal N(\mu,\sigma^2)$:** $X=\mu+\sigma Z$, $Z\sim\mathcal N(0,1)$. $\mathbb EZ=0$ (нечётная подынтегральная, интеграл сходится); $\mathbb EZ^2=\frac1{\sqrt{2\pi}}\int x\cdot xe^{-x^2/2}dx$ — по частям $=\frac1{\sqrt{2\pi}}\int e^{-x^2/2}dx=1$. Итого $\mathbb EX=\mu$, $\mathbb DX=\sigma^2$.

**$\operatorname{Exp}(\lambda)$:** $\mathbb EX=\int_0^\infty x\lambda e^{-\lambda x}dx=\frac1\lambda$ (по частям), $\mathbb EX^2=\frac2{\lambda^2}$, $\mathbb DX=\frac1{\lambda^2}$.

**Коши — нет моментов:** $\mathbb E|X|=\frac2\pi\int_0^\infty\frac{x}{1+x^2}dx=\frac1\pi\ln(1+x^2)\Big|_0^\infty=+\infty$ ⇒ $\mathbb EX$ не существует, а значит и все моменты порядка $\ge1$. Симметрия не спасает (см. п. 10).

---

## 12. Квантиль (⭐), медиана, мода, моменты

**⭐ Квантиль порядка $\alpha\in(0,1)$** — число $x_\alpha$:
$$\mathsf P(X\le x_\alpha)\ge\alpha,\qquad\mathsf P(X\ge x_\alpha)\ge1-\alpha.$$
Если $F$ непрерывна и строго возрастает — единственное решение $F(x_\alpha)=\alpha$.

**Медиана** — квантиль порядка $\frac12$: $\mathsf P(X\le m)\ge\frac12$, $\mathsf P(X\ge m)\ge\frac12$. При $\mathbb E|X|<\infty$: $\operatorname{med}X\in\arg\min_c\mathbb E|X-c|$. Может быть не единственной (дискретный случай).

**Мода:** дискретно — $\arg\max_x\mathsf P(X=x)$; а.н. — точка (глобального) максимума плотности $\arg\max p_X(x)$. Может быть несколько.

**Моменты:** начальный $\alpha_k=\mathbb EX^k=\int x^kp_X\,dx$; центральный $\mu_k=\mathbb E(X-\mathbb EX)^k$; абсолютный $\mathbb E|X|^k$. $\mathbb EX=\alpha_1$, $\mathbb DX=\mu_2$. Асимметрия $\gamma_1=\mu_3/\sigma^3$, эксцесс $\gamma_2=\mu_4/\sigma^4-3$. Если существует момент порядка $k$, то существуют все порядка $<k$.

---

## 13. Ковариация (⭐), корреляция (⭐), матрица ковариаций

**⭐ Ковариация:** $\operatorname{Cov}(X,Y)=\mathbb E\big[(X-\mathbb EX)(Y-\mathbb EY)\big]=\mathbb E(XY)-\mathbb EX\,\mathbb EY$.
**⭐ Коэффициент корреляции:** $\rho(X,Y)=\dfrac{\operatorname{Cov}(X,Y)}{\sqrt{\mathbb DX\,\mathbb DY}}$ (при $\mathbb DX,\mathbb DY>0$).

**Свойства:**
- $\operatorname{Cov}(X,X)=\mathbb DX$; $\operatorname{Cov}(X,c)=0$; симметрична; билинейна: $\operatorname{Cov}(aX+bY,Z)=a\operatorname{Cov}(X,Z)+b\operatorname{Cov}(Y,Z)$.
- Независимы ⇒ $\operatorname{Cov}=0$ (из $\mathbb EXY=\mathbb EX\mathbb EY$). **Обратное неверно:** $X\sim U[-1,1]$, $Y=X^2$: $\operatorname{Cov}=\mathbb EX^3-\mathbb EX\,\mathbb EX^2=0$, но зависимы. Для компонент гауссовского вектора — верно.
- $|\rho|\le1$: Коши–Буняковский $|\mathbb E(UV)|\le\sqrt{\mathbb EU^2\,\mathbb EV^2}$ для $U=X-\mathbb EX$, $V=Y-\mathbb EY$.
- $|\rho|=1\iff Y=aX+b$ п.н., $\operatorname{sgn}\rho=\operatorname{sgn}a$. Пример: $\rho(X,7-X)=-1$.
- $\rho$ не меняется при $X\to aX+b$, $a>0$.

**Вектор матожиданий** $\mathbb EX=(\mathbb EX_1,\dots,\mathbb EX_n)^\top$; $\mathbb E(AX+b)=A\mathbb EX+b$.
**Матрица ковариаций** $\Sigma=\operatorname{Cov}(X)=\mathbb E\big[(X-\mathbb EX)(X-\mathbb EX)^\top\big]$, $\Sigma_{ij}=\operatorname{Cov}(X_i,X_j)$, на диагонали дисперсии.
Свойства: симметрична; неотрицательно определена: $t^\top\Sigma t=\mathbb E\big(t^\top(X-\mathbb EX)\big)^2=\mathbb D(t^\top X)\ge0$; $\operatorname{Cov}(AX+b)=A\Sigma A^\top$.

---

## 14. Условные распределения и характеристики

**Дискретно:** $\mathsf P(X=x_i\mid Y=y_j)=\dfrac{\mathsf P(X=x_i,Y=y_j)}{\mathsf P(Y=y_j)}$.
**Условная плотность** (при $p_Y(y)>0$): $p_{X\mid Y}(x\mid y)=\dfrac{p_{X,Y}(x,y)}{p_Y(y)}$ — плотность по $x$ (интеграл по $x$ равен 1).
- Полная вероятность: $p_X(x)=\int p_{X\mid Y}(x\mid y)p_Y(y)\,dy$.
- Байес: $p_{X\mid Y}(x\mid y)=\dfrac{p_{Y\mid X}(y\mid x)p_X(x)}{p_Y(y)}$.

**Условное матожидание:** $\mathbb E(X\mid Y=y)=\int x\,p_{X\mid Y}(x\mid y)\,dx$ — функция $h(y)$; $\mathbb E(X\mid Y)=h(Y)$ — **случайная величина**.
Свойства: линейность; $\mathbb E(f(Y)X\mid Y)=f(Y)\mathbb E(X\mid Y)$, $\mathbb E(f(Y)\mid Y)=f(Y)$; независимы ⇒ $\mathbb E(X\mid Y)=\mathbb EX$.
**Полное матожидание:** $\mathbb EX=\mathbb E\big[\mathbb E(X\mid Y)\big]$. *Вывод:* $\int h(y)p_Y(y)dy=\iint x\,p_{X\mid Y}(x\mid y)p_Y(y)\,dx\,dy=\iint x\,p_{X,Y}=\mathbb EX$.
Оптимальность: $\mathbb E(X\mid Y)=\arg\min_{g(Y)}\mathbb E(X-g(Y))^2$ — ортогональная проекция $X$ на пространство функций от $Y$.

**Условная дисперсия:** $\mathbb D(X\mid Y)=\mathbb E\big[(X-\mathbb E(X\mid Y))^2\mid Y\big]=\mathbb E(X^2\mid Y)-(\mathbb E(X\mid Y))^2$.
**Полная дисперсия:** $\mathbb DX=\mathbb E\,\mathbb D(X\mid Y)+\mathbb D\,\mathbb E(X\mid Y)$.

Гауссовский вектор: $X_1\mid X_2\sim\mathcal N\big(\mu_1+\Sigma_{12}\Sigma_{22}^{-1}(X_2-\mu_2),\ \Sigma_{11}-\Sigma_{12}\Sigma_{22}^{-1}\Sigma_{21}\big)$.

---

## Шаблоны доказательств — что применять

| Что доказать | Инструмент |
|---|---|
| Что-то лежит в σ-алгебре | дополнение + счётное объединение + де Морган |
| Свойство $\mathsf P$ | разбить на **несовместные** куски + аддитивность |
| Монотонность $F$ (одномерной или совместной) | вложение событий + монотонность $\mathsf P$ |
| Пределы $F$ на $\pm\infty$, непрерывность справа | **непрерывность вероятности** снизу/сверху по последовательности $n$, $t_n\downarrow t$ |
| Нормировка плотности | подставить $B=\mathbb R$ / $\mathbb R^2$ в определение |
| $\mathsf P(X=a)=0$ | интеграл по точке / непрерывность $F$ |
| Маргинальная плотность | $\mathsf P(X\in B)=\mathsf P((X,Y)\in B\times\mathbb R)$ + Фубини |
| Распределение $g(X)$ | $F_Y$ через $F_X$, потом дифференцировать (или теорема из п. 7) |
| $\mathbb EX=0$, $\mathbb E Z^{2k+1}=0$ | симметрия + замена $x\to-x$ + **конечность** |
| Свойства $\mathbb D$, $\operatorname{Cov}$ | раскрыть скобки + линейность $\mathbb E$ |
