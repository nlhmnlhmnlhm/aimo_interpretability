# The 135 hand-written versions of the second run

For each of the 68 problems: the original with its answer, then the hand-written rephrase and domain change. They were drafted by Claude Opus 5.5 and checked by the author before generation; the notebook checks that every version keeps the same numbers. Problem mu00835, an estimate about a real contest, has no domain change.

## 1. mu00027 · answer 14 · algebra

**Original**

Find out the number of sequences $(a_n)_{n=1}^{\infty}$ of integer numbers, which satisfy
$$
a_n \neq -1 \quad \text{and} \quad a_{n+2} = \frac{a_n + 2006}{a_{n+1} + 1}
$$
for every positive integer $n$.

**Rephrase**

How many infinite sequences $(a_n)_{n=1}^{\infty}$ of integers are there such that, for every positive integer $n$, $a_n \neq -1$ and
$$
a_{n+2} = \frac{a_n + 2006}{a_{n+1} + 1}?
$$

**Domain change**

A machine prints an infinite list of integer readings $(a_n)_{n=1}^{\infty}$. No reading is ever equal to $-1$, and each reading is computed from the two before it by the rule
$$
a_{n+2} = \frac{a_n + 2006}{a_{n+1} + 1}
$$
for every positive integer $n$. How many different infinite lists of readings are possible?

---

## 2. mu00030 · answer 5 · algebra

**Original**

Find the smallest positive integer $n$ such that there exist $n$ real numbers $a_1, a_2, \dots, a_n$ satisfying the following conditions:
i) $a_1 + \dots + a_n > 0$;
ii) $a_1^3 + \dots + a_n^3 < 0$; and
iii) $a_1^5 + \dots + a_n^5 > 0$.

**Rephrase**

What is the least positive integer $n$ for which there are real numbers $a_1, a_2, \dots, a_n$ with $a_1 + \dots + a_n > 0$, $a_1^3 + \dots + a_n^3 < 0$ and $a_1^5 + \dots + a_n^5 > 0$ all holding at once?

**Domain change**

A trader records her daily profits $a_1, a_2, \dots, a_n$ over $n$ days (real numbers; a loss is negative). Her auditor computes three scores: the total $a_1 + \dots + a_n$, the cubic score $a_1^3 + \dots + a_n^3$ and the quintic score $a_1^5 + \dots + a_n^5$. She wants the total to be $> 0$, the cubic score to be $< 0$ and the quintic score to be $> 0$. What is the smallest number of days $n$ for which this is possible?

---

## 3. mu00040 · answer 50 · algebra

**Original**

Let $a_0, a_1, \dots, a_{100}$ and $b_1, b_2, \dots, b_{100}$ be two real sequences such that for all $n = 0, 1, \dots, 99$
$$
a_{n+1} = \frac{a_n}{2}, \quad b_{n+1} = \frac{1}{2} - a_n \quad \text{or} \quad a_{n+1} = 2a_n^2, \quad b_{n+1} = a_n
$$
holds. If $a_{100} \le a_0$, find the maximal value of $b_1 + b_2 + \dots + b_{100}$.

**Rephrase**

Two real sequences $a_0, a_1, \dots, a_{100}$ and $b_1, b_2, \dots, b_{100}$ are such that, for each $n = 0, 1, \dots, 99$, one of two options holds: either $a_{n+1} = \frac{a_n}{2}$ and $b_{n+1} = \frac{1}{2} - a_n$, or $a_{n+1} = 2a_n^2$ and $b_{n+1} = a_n$. Given that $a_{100} \le a_0$, what is the largest possible value of $b_1 + b_2 + \dots + b_{100}$?

**Domain change**

A robot starts with a charge level $a_0$ (a real number) and makes $100$ moves. For $n = 0, 1, \dots, 99$, when its level is $a_n$ it chooses one of two moves: either it halves its level, $a_{n+1} = \frac{a_n}{2}$, and earns $b_{n+1} = \frac{1}{2} - a_n$ points; or it sets its level to $a_{n+1} = 2a_n^2$ and earns $b_{n+1} = a_n$ points. At the end, its level satisfies $a_{100} \le a_0$. What is the largest total score $b_1 + b_2 + \dots + b_{100}$ it can obtain?

---

## 4. mu00075 · answer 63 · algebra

**Original**

Three positive integers are written on a blackboard. Per move one replaces the set of these numbers by the new set in accordance with the following rule: each number of the set is replaced by the quotient of the sum of the squares of two other numbers and this number.
What is the maximum value of the sum of the initial numbers written on the blackboard if after 5 moves the sum of the numbers on the blackboard is equal to 2016?
(V. Karamzin)

**Rephrase**

Three positive integers are on a board. In one move, each of the three numbers is replaced, all at the same time, by the sum of the squares of the other two numbers divided by the number itself. After 5 moves, the three numbers on the board add up to 2016. What is the largest possible sum of the three numbers written at the start?

**Domain change**

A calculator stores three positive integers in its memory. Pressing a key replaces the three stored values at once: each value becomes the sum of the squares of the other two values, divided by that value. After the key has been pressed 5 times, the three stored values add up to 2016. What is the largest possible sum of the three integers stored at the start?

---

## 5. mu00077 · answer 9 · algebra

**Original**

Let $x_1$, $x_2$, $x_3$ and $y_1$, $y_2$, $y_3$ are 6 positive real numbers such that
$$
x_1 + x_2 + x_3 = y_1y_2y_3 \text{ and } y_1 + y_2 + y_3 = x_1x_2x_3.
$$
Find the minimum value of $T = x_1y_1 + x_2y_2 + x_3y_3$.

**Rephrase**

The $6$ positive real numbers $x_1, x_2, x_3, y_1, y_2, y_3$ satisfy $x_1 + x_2 + x_3 = y_1y_2y_3$ and $y_1 + y_2 + y_3 = x_1x_2x_3$. What is the smallest possible value of $T = x_1y_1 + x_2y_2 + x_3y_3$?

**Domain change**

A factory has three machines. Machine $i$ (for $i = 1, 2, 3$) works at a positive speed $x_i$ for a positive time $y_i$, so it produces $x_iy_i$ units; the $6$ numbers $x_1, x_2, x_3, y_1, y_2, y_3$ are real. The manager notices that $x_1 + x_2 + x_3 = y_1y_2y_3$ and $y_1 + y_2 + y_3 = x_1x_2x_3$. What is the smallest possible total output $T = x_1y_1 + x_2y_2 + x_3y_3$?

---

## 6. mu00079 · answer 11 · algebra

**Original**

If $x, y, z \in \mathbb{R}$ satisfy the nonlinear system of equations
$$
\left| \begin{array}{l} x - y + z - 1 = 0 \\ xy + 2z^2 - 6z + 1 = 0 \end{array} \right. ,
$$

find the maximum of $(x-1)^2 + (y+1)^2$.

**Rephrase**

Real numbers $x, y, z$ satisfy both $x - y + z - 1 = 0$ and $xy + 2z^2 - 6z + 1 = 0$. What is the largest possible value of $(x-1)^2 + (y+1)^2$?

**Domain change**

A drone hovers above the point $(x, y)$ of a map, at altitude $z$, where $x, y, z$ are real numbers. Its controller keeps $x - y + z - 1 = 0$ and $xy + 2z^2 - 6z + 1 = 0$. The base station is at the point $(1, -1)$ of the map. What is the largest possible value of the squared map distance $(x-1)^2 + (y+1)^2$ between the drone and the base station?

---

## 7. mu00083 · answer 42 · algebra

**Original**

After breakfast, the sisters Anna and Birgit depart for school, each going to a different school. Their house is next to a bicycle path running between the two schools. Anna is cycling with a constant speed of $12$ km per hour and Birgit is walking in the opposite direction with a constant speed of $4$ km per hour. They depart at the same time. Shortly after their departure, mother notes that the girls have forgotten their lunch and decides to go after them. Exactly $10$ minutes after Anna and Birgit have left, mother departs on her electric bike. First, she catches up with Anna. She hands her a lunch box, immediately turns around, and goes after Birgit. When she catches up with Birgit, she hands her a lunch box and immediately rides back home. Mother always rides at a constant speed of $24$ km per hour.
How many minutes after the departure of Anna and Birgit does mother return home?

**Rephrase**

Two sisters, Anna and Birgit, leave home at the same moment after breakfast for two different schools. Their house is next to a bicycle path that runs between the two schools, and they go in opposite directions: Anna cycles at a constant $12$ km per hour and Birgit walks at a constant $4$ km per hour. Their mother notices that they forgot their lunch. Exactly $10$ minutes after they left, she sets off on her electric bike at a constant $24$ km per hour. She first catches up with Anna and gives her a lunch box, turns around at once and goes after Birgit, gives her a lunch box, and immediately rides back home. How many minutes after the sisters left does the mother get back home?

**Domain change**

Two boats leave a harbour at the same moment and sail in opposite directions along a straight canal: a ferry at a constant $12$ km per hour and a barge at a constant $4$ km per hour. Exactly $10$ minutes later a courier boat leaves the harbour at a constant $24$ km per hour, carrying a parcel for each of them. It first catches up with the ferry and hands over a parcel, immediately turns around and goes after the barge, hands over the other parcel, and immediately returns to the harbour. How many minutes after the ferry and the barge left does the courier boat return to the harbour?

---

## 8. mu00084 · answer 4 · algebra

**Original**

Let the numbers $a$ and $b$ be such that $a^3 + b^3 = 13$ and $a^9 + b^9 = -299$. Find the value of $ab$, given that $ab$ is real.

**Rephrase**

Suppose that $a$ and $b$ satisfy $a^3 + b^3 = 13$ and $a^9 + b^9 = -299$, and that the product $ab$ is a real number. What is $ab$?

**Domain change**

Two signals have amplitudes $a$ and $b$ (possibly complex numbers). Their cubes add up to $a^3 + b^3 = 13$, and their ninth powers add up to $a^9 + b^9 = -299$. The cross term $ab$ is known to be a real number. Find $ab$.

---

## 9. mu00088 · answer 135 · algebra

**Original**

Determine the number of quadratic functions with coefficients from the set
$$
S = \{1, 2, 4, 8, 16, 32\},
$$
that have no real roots.

**Rephrase**

How many quadratic functions $ax^2 + bx + c$ have all three coefficients $a, b, c$ in the set
$$
S = \{1, 2, 4, 8, 16, 32\}
$$
and no real roots?

**Domain change**

A quality-control engineer builds test curves $y = ax^2 + bx + c$, where each of the three settings $a$, $b$, $c$ is chosen among the dial positions
$$
S = \{1, 2, 4, 8, 16, 32\}
$$
(the same position may be used more than once). A curve passes the test if it never meets the $x$-axis, that is, if $ax^2 + bx + c$ is nonzero for every real $x$. How many curves pass the test?

---

## 10. mu00093 · answer 168 · algebra

**Original**

Find the least possible denominator in the irreducible fraction which is the sum of two irreducible fractions with denominators $600$ and $700$. (I. Bogdanov)

**Rephrase**

Two irreducible fractions have denominators $600$ and $700$. Their sum is written as an irreducible fraction. What is the smallest possible denominator of this sum? (I. Bogdanov)

**Domain change**

A recipe needs two amounts of flour, each written as an irreducible fraction of a kilogram: one with denominator $600$ and one with denominator $700$. The cook adds the two amounts and writes the total as an irreducible fraction. What is the smallest possible denominator of the total?

---

## 11. mu00104 · answer 162 · algebra

**Original**

$p$, $q$ and $r$ represent the numbers $2$, $3$, $4$ in some order. What is the greatest possible value of $p^q \times r$?

**Rephrase**

The numbers $2$, $3$ and $4$ are given to $p$, $q$ and $r$, one number each, in some order. What is the largest value that $p^q \times r$ can take?

**Domain change**

In a card game you place the three cards $2$, $3$ and $4$ into the slots $p$, $q$ and $r$, one card per slot, and your score is $p^q \times r$. What is the highest score you can get?

---

## 12. mu00117 · answer 20 · algebra

**Original**

Olesya wrote down a natural number $N$. After this, Andriy wrote down one sixth, one fifth, one fourth, one third and a half of $N$. It turns out that the sum of all numbers that are written is integer. What is the least possible number that Olesya could write?

**Rephrase**

Olesya writes down a natural number $N$. Then Andriy writes down one sixth of $N$, one fifth of $N$, one quarter of $N$, one third of $N$ and one half of $N$. The total of all the numbers written down, $N$ included, turns out to be an integer. What is the smallest number Olesya could have written?

**Domain change**

A baker bakes a natural number $N$ of loaves. On the same sheet, his assistant writes $N$ and also one sixth, one fifth, one fourth, one third and one half of $N$. The sum of all the numbers on the sheet is a whole number. What is the smallest number of loaves the baker could have baked?

---

## 13. mu00127 · answer 577 · algebra

**Original**

1000 balls of mass $0.38$ and 5000 balls of mass $0.038$ must be packed in boxes. A box can contain any collection of balls with total mass at most $1$. Find the minimum number of boxes needed.

**Rephrase**

There are 1000 balls with mass $0.38$ each and 5000 balls with mass $0.038$ each. All of them must be put into boxes, and the balls in any one box may have a total mass of at most $1$. What is the smallest number of boxes that suffices?

**Domain change**

A courier must ship 1000 parcels weighing $0.38$ tonnes each and 5000 parcels weighing $0.038$ tonnes each. A van can carry any load whose total weight is at most $1$ tonne. What is the smallest number of van loads needed to ship all the parcels?

---

## 14. mu00177 · answer 16 · algebra

**Original**

Amelia wrote down a sequence of consecutive positive integers, erased one integer, and scrambled the rest, leaving the sequence below. What integer did she erase?
$$
6,12,1,3,11,10,8,15,13,9,7,4,14,5,2
$$

**Rephrase**

Amelia listed some consecutive positive integers, then removed one of them and shuffled the remaining ones, which gave the list below. Which integer did she remove?
$$
6,12,1,3,11,10,8,15,13,9,7,4,14,5,2
$$

**Domain change**

A shelf held books with consecutive positive catalogue numbers. One book was borrowed, and the remaining books were put back in random order; reading the shelf from left to right gives the catalogue numbers
$$
6,12,1,3,11,10,8,15,13,9,7,4,14,5,2
$$
What is the catalogue number of the borrowed book?

---

## 15. mu00182 · answer 2004 · algebra

**Original**

Find all four digit numbers $A$ such that
$$
\frac{1}{3} A+2000=\frac{2}{3} \bar{A}
$$
where $\bar{A}$ is the number with the same digits as $A$, but written in opposite order. (For example, $\overline{1234}=4321$.)

**Rephrase**

Determine every four-digit number $A$ satisfying
$$
\frac{1}{3} A+2000=\frac{2}{3} \bar{A},
$$
where $\bar{A}$ denotes the number obtained by writing the digits of $A$ in reverse order (for instance, $\overline{1234}=4321$).

**Domain change**

A shop's four-digit price code $A$ has a mirror code $\bar{A}$, obtained by reading the digits of $A$ from right to left (for example, $\overline{1234}=4321$). The cashier notices that
$$
\frac{1}{3} A+2000=\frac{2}{3} \bar{A}.
$$
Find all possible price codes $A$.

---

## 16. mu00186 · answer 1997 · algebra

**Original**

Let $f$ be a function with the following properties:
(i) $f(n)$ is defined for every positive integer $n$;
(ii) $f(n)$ is a positive integer;
(iii) $f(f(m) + f(n)) = m + n$ for all $m$ and $n$.
Find $f(1997)$.

**Rephrase**

A function $f$ is defined for every positive integer, takes positive integer values, and satisfies $f(f(m) + f(n)) = m + n$ for all positive integers $m$ and $n$. What is $f(1997)$?

**Domain change**

A coding machine turns every positive integer $n$ into a positive integer code $f(n)$. For all positive integers $m$ and $n$, if you add the codes of $m$ and $n$ and feed the sum back into the machine, you get $m + n$; that is, $f(f(m) + f(n)) = m + n$. What code does the machine give to $1997$, i.e. what is $f(1997)$?

---

## 17. mu00222 · answer 13 · combinatorics

**Original**

Fourteen schools participate in the second Tha Sala Mathematics Talent competition, with each school sending 14 students. The students take tests in 14 rooms, with 14 students in a room such that every room does not contain students from the same school.

Among the students there are 15 students who also participated in the first Tha Sala Mathematics Talent competition. At the opening ceremony the organizers will select 2 students from those who participated in the first competition to recite the pledge of honor, with the condition that the students are from different schools and take tests in different rooms.

Let $n$ be the number of ways to select 2 students satisfying the condition. Determine the least possible $n$.

**Rephrase**

In the second Tha Sala Mathematics Talent competition, fourteen schools each send 14 students. The students sit their tests in 14 rooms, 14 students per room, and no room holds two students from the same school.

Exactly 15 of the students also took part in the first competition. At the opening ceremony, 2 of these students are chosen to recite the pledge of honor; they must come from different schools and sit in different rooms.

If $n$ is the number of ways to choose such a pair, what is the smallest possible value of $n$?

**Domain change**

A chess festival hosts fourteen clubs, each bringing 14 players. The players are split among 14 halls, 14 players per hall, and no hall has two players from the same club.

Among all the players, 15 are former champions. The organizers will choose 2 former champions to light the festival torch, on the condition that they come from different clubs and play in different halls.

Let $n$ be the number of ways to choose such a pair. What is the least possible value of $n$?

---

## 18. mu00232 · answer 10 · combinatorics

**Original**

Milou has 100 long envelopes of different sizes. Each envelope has a width equal to one of the integers $21, \ldots, 30$ and a height equal to one of the integers $11, \ldots, 20$ and each combination occurs exactly once. Milou wants to organise the envelopes into piles. An envelope may only be placed on top of another envelope if both its width and height are smaller than that of the envelope she is placing it on. So the size $26 \times 15$ envelope is allowed on top of the $29 \times 17$ envelope, but not on the $29 \times 15$ envelope or the $26 \times 17$ envelope.
What is the smallest number of piles into which Milou can organise the envelopes?

**Rephrase**

Milou owns 100 long envelopes, all of different sizes: each width is one of the integers $21, \ldots, 30$, each height is one of the integers $11, \ldots, 20$, and every width–height combination appears exactly once. She sorts them into piles; an envelope may be put on top of another only if it is smaller in both width and height. For example, the $26 \times 15$ envelope may go on the $29 \times 17$ one, but not on the $29 \times 15$ one or on the $26 \times 17$ one.
What is the minimum number of piles she needs?

**Domain change**

A furniture maker has 100 rectangular tabletops, all different: each has a length that is one of the integers $21, \ldots, 30$ and a depth that is one of the integers $11, \ldots, 20$, and every length–depth pair occurs exactly once. He stores them in stacks; a tabletop may lie on another only if it is smaller in both length and depth. For instance, a $26 \times 15$ top may lie on a $29 \times 17$ top, but not on a $29 \times 15$ top or on a $26 \times 17$ top.
What is the smallest number of stacks he can use?

---

## 19. mu00243 · answer 36 · combinatorics

**Original**

In a group of $108$ people, $1$ in $4$ of them has a pen and $1$ in $3$ has a pencil. What is the minimum possible number of people that have something to write with?

**Rephrase**

A group consists of $108$ people. Exactly $1$ in $4$ of them owns a pen, and exactly $1$ in $3$ owns a pencil. At least how many people in the group own something to write with?

**Domain change**

A village has $108$ households. Exactly $1$ in $4$ of them owns a car, and exactly $1$ in $3$ owns a bicycle. What is the smallest possible number of households that own a car or a bicycle (or both)?

---

## 20. mu00250 · answer 9 · combinatorics

**Original**

Let $A$ be a set of seven positive numbers. Determine the maximal number of triples $(x, y, z)$ of elements of $A$ satisfying $x<y$ and $x+y=z$.

**Rephrase**

A set $A$ consists of seven positive numbers. Among all triples $(x, y, z)$ of elements of $A$ with $x<y$ and $x+y=z$, how many can there be at most?

**Domain change**

A shop uses exactly seven different positive prices; let $A$ be the set of these prices. A combo is a triple $(x, y, z)$ of prices in $A$ with $x<y$ such that an item at price $x$ and an item at price $y$ together cost exactly as much as one item at price $z$, i.e. $x+y=z$. What is the largest possible number of combos?

---

## 21. mu00297 · answer 12 · combinatorics

**Original**

Find the number of ways in which the letters in "HMMTHMMT" can be rearranged so that each letter is adjacent to another copy of the same letter. For example, "MMMMTTHH" satisfies this property, but "HHTMMMTM" does not.

**Rephrase**

How many rearrangements of the letters of "HMMTHMMT" have the property that every letter stands next to at least one other copy of the same letter? For instance, "MMMMTTHH" has this property, while "HHTMMMTM" does not.

**Domain change**

Eight beads are threaded in a row: two hazel beads (H), four mint beads (M) and two teal beads (T), for example in the pattern "HMMTHMMT". A pattern is tidy if every bead touches at least one bead of its own colour. For example, "MMMMTTHH" is tidy but "HHTMMMTM" is not. How many tidy patterns can be made with these beads?

---

## 22. mu00327 · answer 90 · combinatorics

**Original**

20 teams compete in a competition. What is the smallest number of games that must be played to ensure that given any three teams at least two play each other?

**Rephrase**

There are 20 teams in a competition. What is the minimum number of games that must be played so that, among any three teams, some two of them have played each other?

**Domain change**

At a conference with 20 researchers, some pairs of researchers hold a private meeting. What is the smallest number of meetings needed so that, among any three researchers, at least two have met each other?

---

## 23. mu00401 · answer 1003 · geometry

**Original**

A diagonal of a regular 2006-gon is called odd if its endpoints divide the boundary into two parts, each composed of an odd number of sides. Sides are also regarded as odd diagonals.
Suppose the 2006-gon has been dissected into triangles by 2003 nonintersecting diagonals. Find the maximum possible number of isosceles triangles with two odd sides.
(Serbia)

**Rephrase**

In a regular 2006-gon, call a diagonal odd if its two endpoints split the boundary into two parts that each consist of an odd number of sides; every side also counts as an odd diagonal.
The 2006-gon is cut into triangles by 2003 diagonals, no two of which cross. What is the largest possible number of isosceles triangles that have two odd sides?
(Serbia)

**Domain change**

A park has the shape of a regular 2006-gon. A straight path between two corners of the park is called odd if it splits the park's boundary into two parts, each made of an odd number of boundary edges; the boundary edges themselves also count as odd paths.
A gardener lays 2003 straight paths between corners, no two of them crossing, which cut the park into triangular lawns. What is the largest possible number of isosceles lawns with two odd sides?

---

## 24. mu00410 · answer 45 · geometry

**Original**

Let $ABC$ be a triangle with $\angle BAC > 90^\circ$. Let $D$ be a point on the segment $BC$ and $E$ be a point on the line $AD$ such that $AB$ is tangent to the circumcircle of triangle $ACD$ at $A$ and $BE$ is perpendicular to $AD$. Given that $CA = CD$ and $AE = CE$, determine $\angle BCA$ in degrees.

**Rephrase**

In triangle $ABC$, the angle $\angle BAC$ is greater than $90^\circ$. A point $D$ lies on segment $BC$ and a point $E$ lies on line $AD$, such that line $AB$ is tangent at $A$ to the circle through $A$, $C$ and $D$, and $BE$ is perpendicular to $AD$. Suppose also that $CA = CD$ and $AE = CE$. How many degrees is $\angle BCA$?

**Domain change**

A surveyor places three stakes $A$, $B$, $C$ in a flat field so that the angle $\angle BAC$ at stake $A$ is greater than $90^\circ$. She places a fourth stake $D$ on the straight fence from $B$ to $C$, and a fifth stake $E$ on the straight line through $A$ and $D$. The circle through $A$, $C$ and $D$ touches the line $AB$ at $A$; the line $BE$ is perpendicular to the line $AD$; and the distances satisfy $CA = CD$ and $AE = CE$. What is the angle $\angle BCA$, in degrees?

---

## 25. mu00412 · answer 120 · geometry

**Original**

A circle is circumscribed around an isosceles triangle whose two base angles are equal to $x^\circ$. Two points are chosen independently and randomly on the circle, and a chord is drawn between them. The probability that the chord intersects the triangle is $\frac{14}{25}$. Find the sum of the largest and smallest possible value of $x$.

**Rephrase**

An isosceles triangle whose two base angles both equal $x^\circ$ is inscribed in a circle. Two points are chosen on the circle independently and uniformly at random, and the chord joining them is drawn. The chord meets the triangle with probability $\frac{14}{25}$. What is the sum of the largest and the smallest possible values of $x$?

**Domain change**

Three marshal posts stand on a circular race track and form an isosceles triangle whose two base angles each measure $x^\circ$. Two spectators each pick a point of the track, independently and uniformly at random, and a straight rope is stretched between them. The probability that the rope meets the triangle formed by the marshal posts is $\frac{14}{25}$. Find the sum of the largest and the smallest possible values of $x$.

---

## 26. mu00417 · answer 3 · geometry

**Original**

Let $A$, $B$, $C$ be three distinct points on a unit circle. Let $G$ and $H$ be the centroid and the orthocenter of the triangle $ABC$, respectively. Let $F$ be the midpoint of the segment $GH$. Evaluate $|AF|^2 + |BF|^2 + |CF|^2$.

**Rephrase**

Three distinct points $A$, $B$, $C$ lie on a circle of radius one. Let $G$ be the centroid and $H$ the orthocenter of triangle $ABC$, and let $F$ be the midpoint of segment $GH$. Compute $|AF|^2 + |BF|^2 + |CF|^2$.

**Domain change**

Three lighthouses $A$, $B$, $C$ stand at three different points of the shore of a circular island of radius one kilometre. An engineer marks the centroid $G$ and the orthocenter $H$ of the triangle formed by the lighthouses, and builds a radio mast at the midpoint $F$ of $GH$. What is the sum of the squared distances from the mast to the lighthouses, $|AF|^2 + |BF|^2 + |CF|^2$, in square kilometres?

---

## 27. mu00419 · answer 4 · geometry

**Original**

$n$ points are given in a plane, not three of them colinear. One observes that no matter how we label the points from $1$ to $n$, the broken line joining the points $1,2,3, \ldots, n$ (in this order) does not intersect itself.
Find the maximal value of $n$.

**Rephrase**

We are given $n$ points in the plane, no three on a line. Whichever way the points are numbered from $1$ to $n$, the broken line that joins them in the order $1,2,3, \ldots, n$ never crosses itself. What is the largest possible value of $n$?

**Domain change**

A delivery company has $n$ drop-off points in a flat city, no three of them on a straight line. However the points are numbered from $1$ to $n$, the route that drives in straight lines from point to point in the order $1,2,3, \ldots, n$ never crosses itself. What is the largest possible number $n$ of drop-off points?

---

## 28. mu00421 · answer 2008 · geometry

**Original**

A regular $2010$-gon is divided into pieces of triangular shape. Find the least possible number of pieces.

**Rephrase**

A regular polygon with $2010$ sides is cut into pieces, each of which is a triangle. What is the smallest possible number of pieces?

**Domain change**

A glass-maker has a window shaped like a regular $2010$-gon and wants to cut it into panes that are all triangles. What is the least number of panes she can cut it into?

---

## 29. mu00422 · answer 40 · geometry

**Original**

We draw a rectangle in a grid. The four midpoints of the four sides of the rectangle turn out to be the vertices $(-3, 0)$, $(2, 0)$, $(5, 4)$, and $(0, 4)$.
What is the area of the rectangle?

**Rephrase**

A rectangle is drawn on a coordinate grid. The midpoints of its four sides are the points $(-3, 0)$, $(2, 0)$, $(5, 4)$ and $(0, 4)$. What is the area of the rectangle?

**Domain change**

A farmer fences a rectangular field, drawn on a map with a coordinate grid. She puts a marker at the midpoint of each of the four fences; the markers are at $(-3, 0)$, $(2, 0)$, $(5, 4)$ and $(0, 4)$. What is the area of the field, in square grid units?

---

## 30. mu00424 · answer 11 · geometry

**Original**

The lengths of all sides of a triangle are prime numbers. If two sides are $5$ and $7$ what is the longest possible length of the third side?

**Rephrase**

Every side of a triangle has a length that is a prime number. Two of the sides measure $5$ and $7$. What is the greatest possible length of the third side?

**Domain change**

A child makes a triangle out of three sticks whose lengths, in centimetres, are all prime numbers. Two of the sticks are $5$ cm and $7$ cm long. What is the longest possible length, in centimetres, of the third stick?

---

## 31. mu00427 · answer 24 · geometry

**Original**

$ABC$ is an equilateral triangle. $D$ is the midpoint of $BC$, $E$ is a point on $AC$ between $A$ and $C$ and $F$ is a point on $AB$ between $A$ and $B$. The area of $\triangle EDC$ is $24\sqrt{3}$, the area of $\triangle AFE$ is $24\sqrt{3}$ and the area of $\triangle FBD$ is $54\sqrt{3}$. Find the length of the sides of the triangle $ABC$.

**Rephrase**

In the equilateral triangle $ABC$, $D$ is the midpoint of side $BC$, $E$ is a point of side $AC$ between $A$ and $C$, and $F$ is a point of side $AB$ between $A$ and $B$. The triangles $EDC$, $AFE$ and $FBD$ have areas $24\sqrt{3}$, $24\sqrt{3}$ and $54\sqrt{3}$ respectively. How long are the sides of triangle $ABC$?

**Domain change**

A garden has the shape of an equilateral triangle $ABC$. A fountain $D$ stands at the midpoint of side $BC$, a bench $E$ on side $AC$ between $A$ and $C$, and a lamp $F$ on side $AB$ between $A$ and $B$. The triangular flower beds $EDC$, $AFE$ and $FBD$ have areas $24\sqrt{3}$, $24\sqrt{3}$ and $54\sqrt{3}$ square metres. What is the side length of the garden, in metres?

---

## 32. mu00447 · answer 26 · geometry

**Original**

The lengths of the medians from the vertices of the acute angles of the right-angled triangle are equal to $19$ and $22$.
Find the length of the hypotenuse of the triangle.

**Rephrase**

In a right triangle, the medians drawn from the two vertices with acute angles have lengths $19$ and $22$. How long is the hypotenuse?

**Domain change**

A carpenter builds a frame in the shape of a right triangle. From each of the two corners with acute angles she fixes a straight brace to the midpoint of the opposite side; the two braces are $19$ and $22$ units long. How long is the longest side of the frame?

---

## 33. mu00462 · answer 384 · geometry

**Original**

The base of a right square pyramid has sides of length $12$, and the height of the pyramid is of length $8$. Find the surface area of the pyramid. (Nikola Adžaga)

**Rephrase**

A right pyramid has a square base with sides of length $12$ and a height of $8$. What is its total surface area? (Nikola Adžaga)

**Domain change**

A tent has the shape of a right pyramid with a square floor of side $12$ metres and a height of $8$ metres. How many square metres of fabric are needed to make the tent, floor included?

---

## 34. mu00483 · answer 18 · geometry

**Original**

We call $n$ lines in the plane three-way if they can be separated into three nonempty sets, $X, Y, Z$. Every two lines from the same set are parallel to each other, no two lines from different sets are parallel to each other, and no three lines intersect at a point.

By $S_n$ we denote the maximum number of regions into which $n$ three-way lines can divide the plane. As a region we consider a connected part of the plane, not necessarily finite, whose boundaries are defined by three-way lines.

What is the largest $n$ for which $S_n < 128$?

(Konstantin Delchev)

**Rephrase**

A collection of $n$ lines in the plane is called three-way if it can be split into three nonempty groups $X, Y, Z$ such that any two lines in the same group are parallel, no two lines in different groups are parallel, and no three of the lines pass through one point.

Let $S_n$ be the largest number of regions into which $n$ three-way lines can divide the plane, where a region is a connected part of the plane, bounded or not, whose boundary is made of the lines.

What is the largest $n$ with $S_n < 128$?

**Domain change**

A city planner draws $n$ straight streets on an endless flat plain. The streets run in exactly three directions and so form three nonempty families $X, Y, Z$: streets of the same family are parallel, streets of different families are not parallel, and no three streets meet at one point.

Let $S_n$ be the largest number of districts (connected pieces of the plain, possibly unbounded, separated by the streets) that $n$ such streets can create.

What is the largest $n$ for which $S_n < 128$?

---

## 35. mu00484 · answer 5 · geometry

**Original**

What is the maximum number of non-collinear points that can be placed on the plane in such a way that no three of them form an obtuse triangle?

**Rephrase**

At most how many non-collinear points can be placed in the plane so that no three of them are the vertices of an obtuse triangle?

**Domain change**

An artist hammers non-collinear nails into a flat board so that no three of the nails are the corners of an obtuse triangle. What is the largest number of nails she can use?

---

## 36. mu00487 · answer 4 · geometry

**Original**

Suppose points $F_1$, $F_2$ are the foci of the ellipse $\frac{x^2}{9} + \frac{y^2}{4} = 1$, $P$ is a point on the ellipse, and $|PF_1| : |PF_2| = 2 : 1$. Then the area of $\triangle PF_1F_2$ is equal to ________.

**Rephrase**

Let $F_1$ and $F_2$ be the foci of the ellipse $\frac{x^2}{9} + \frac{y^2}{4} = 1$, and let $P$ be a point of the ellipse such that $|PF_1| : |PF_2| = 2 : 1$. What is the area of triangle $PF_1F_2$?

**Domain change**

A running track has the shape of the ellipse $\frac{x^2}{9} + \frac{y^2}{4} = 1$, and two water stations stand at its foci $F_1$ and $F_2$. A runner stops at a point $P$ of the track where $|PF_1| : |PF_2| = 2 : 1$. What is the area of the triangle $PF_1F_2$ formed by the runner and the two stations?

---

## 37. mu00496 · answer 9 · geometry

**Original**

Let $A$, $B$, $C$, $D$ (written in the order from left to right) be four equally-spaced collinear points. Let $\omega$ and $\omega'$ be the circles with diameters $AD$ and $BD$, respectively. A line through $A$ that is tangent to $\omega'$ intersects $\omega$ again at point $E$. If $AB = 2\sqrt{3}\ \mathrm{cm}$, what is $AE$?

**Rephrase**

Four points $A$, $B$, $C$, $D$ lie on a line in this order from left to right, with equal distances between neighbouring points. Let $\omega$ be the circle with diameter $AD$ and $\omega'$ the circle with diameter $BD$. A line through $A$ that is tangent to $\omega'$ meets $\omega$ a second time at $E$. Given that $AB = 2\sqrt{3}\ \mathrm{cm}$, find $AE$.

**Domain change**

Four buoys $A$, $B$, $C$, $D$ float on a straight line, in this order from left to right and equally spaced. A circular fishing zone $\omega$ has diameter $AD$, and a circular zone $\omega'$ has diameter $BD$. A boat sails from $A$ along a straight line that just touches the boundary of $\omega'$, and crosses the boundary circle of $\omega$ again at a point $E$. If $AB = 2\sqrt{3}\ \mathrm{cm}$ on the map, what is $AE$ on the map?

---

## 38. mu00602 · answer 62 · number theory

**Original**

We color the numbers $1, 2, 3, \ldots, 20$ with two colors, white and blank, in such a way that both colors are used. Find the number of ways we can perform this coloring if the product of white numbers and the product of blank numbers have maximal common divisor equal to $1$. (P. Bregiannis)

**Rephrase**

Each of the numbers $1, 2, 3, \ldots, 20$ is painted white or black, and both colours are used. In how many ways can this be done so that the product of the white numbers and the product of the black numbers have greatest common divisor equal to $1$? (P. Bregiannis)

**Domain change**

A teacher shares the $20$ cards numbered $1, 2, 3, \ldots, 20$ between two teams, Red and Blue, so that each team gets at least one card. Each team multiplies the numbers on its cards. In how many ways can the cards be shared so that the two products have greatest common divisor equal to $1$?

---

## 39. mu00612 · answer 14 · number theory

**Original**

Find the smallest natural number $n$ for which there exist integers $a_1, \dots, a_n$ (that do not have to be different) such that $a_1^4 + \dots + a_n^4 = 2013$.

**Rephrase**

What is the least natural number $n$ such that $2013$ can be written as $a_1^4 + \dots + a_n^4$ for some integers $a_1, \dots, a_n$ (which need not be different)?

**Domain change**

In a game, each token is worth $a^4$ points, for some integer $a$ printed on it; several tokens may carry the same integer. Writing the values of $n$ tokens as $a_1^4, \dots, a_n^4$, what is the smallest number $n$ of tokens whose values can add up to exactly $2013$ points?

---

## 40. mu00615 · answer 16384 · number theory

**Original**

How many pairs of positive integers $x, y$ are there, with $x \leq y$, and such that $\operatorname{gcd}(x, y)=5!$ and $\operatorname{lcm}(x, y)=50!$.

Note. $\operatorname{gcd}(x, y)$ denotes the greatest common divisor of $x$ and $y$, $\operatorname{lcm}(x, y)$ denotes the least common multiple of $x$ and $y$, and $n!=n \times(n-1) \times \cdots \times 2 \times 1$.

**Rephrase**

Count the pairs of positive integers $(x, y)$ with $x \leq y$ whose greatest common divisor is $5!$ and whose least common multiple is $50!$.

Note. Here $n!=n \times(n-1) \times \cdots \times 2 \times 1$.

**Domain change**

Two gears have $x$ and $y$ teeth, where $x \leq y$ are positive integers. The engineer requires the greatest common divisor of $x$ and $y$ to be $5!$ and their least common multiple to be $50!$, where $n!=n \times(n-1) \times \cdots \times 2 \times 1$. How many pairs $(x, y)$ meet the requirement?

---

## 41. mu00635 · answer 21 · number theory

**Original**

A shop sells golf balls, golf clubs and golf hats. Golf balls can be purchased at a rate of 25 cents for two balls. Golf hats cost $1 each. Golf clubs cost $10 each. At this shop, Ross purchased 100 items for a total cost of exactly $100 (Ross purchased at least one of each type of item). How many golf hats did Ross purchase?

**Rephrase**

A shop sells golf balls at 25 cents for two balls, golf hats at $1 each and golf clubs at $10 each. Ross bought 100 items in total, at least one of each kind, and paid exactly $100. How many golf hats did he buy?

**Domain change**

A bakery sells cookies at 25 cents for two cookies, muffins at $1 each and cakes at $10 each. Lena bought 100 items for exactly $100, including at least one cookie, one muffin and one cake. How many muffins did she buy?

---

## 42. mu00660 · answer 4423 · number theory

**Original**

Call an integer $n>1$ radical if $2^{n}-1$ is prime. What is the 20th smallest radical number? If $A$ is your answer, and $S$ is the correct answer, you will get $\max \left(25\left(1-\frac{|A-S|}{S}\right), 0\right)$ points, rounded to the nearest integer.

**Rephrase**

An integer $n>1$ is called radical when $2^{n}-1$ is a prime number. Find the 20th smallest radical number. If $A$ is your answer, and $S$ is the correct answer, you will get $\max \left(25\left(1-\frac{|A-S|}{S}\right), 0\right)$ points, rounded to the nearest integer.

**Domain change**

A cryptographer calls an integer $n>1$ a key length when $2^{n}-1$, the largest number a register of $n$ bits can store, is prime. What is the 20th smallest key length? If $A$ is your answer, and $S$ is the correct answer, you will get $\max \left(25\left(1-\frac{|A-S|}{S}\right), 0\right)$ points, rounded to the nearest integer.

---

## 43. mu00669 · answer 36 · number theory

**Original**

Find the smallest positive integer that can be inserted between numbers $20$ and $16$ so that the resulting number $20\ldots16$ is a multiple of $2016$. (Radek Horenský)

**Rephrase**

What is the smallest positive integer that, written between the numbers $20$ and $16$, gives a number $20\ldots16$ divisible by $2016$? (Radek Horenský)

**Domain change**

A locksmith makes codes by writing $20$, then a positive integer, then $16$, which gives a number of the form $20\ldots16$. A code opens the safe exactly when it is a multiple of $2016$. What is the smallest positive integer he can write in the middle to open the safe?

---

## 44. mu00686 · answer 1342 · number theory

**Original**

Find all integers $n > 1$ such that the sum of $n$ and its second-largest divisor is 2013.

**Rephrase**

Determine every integer $n > 1$ for which $n$ plus its second-largest divisor equals 2013.

**Domain change**

A gardener has $n > 1$ seedlings. She can plant them in equal rows only if the row length divides $n$; the longest possible row holds all $n$ seedlings. Adding the second-longest possible row length to $n$ gives 2013. Find all possible numbers $n$ of seedlings.

---

## 45. mu00694 · answer 3 · number theory

**Original**

Suppose for some positive integer $n$, the numbers $2^n$ and $5^n$ have equal first digit. What are the possible values of this first digit?

**Rephrase**

For some positive integer $n$, the numbers $2^n$ and $5^n$ begin with the same digit. Which values can this common first digit take?

**Domain change**

Two bacteria cultures each start from one cell: the first doubles every hour, the second multiplies by five every hour, so after $n$ hours ($n$ a positive integer) they contain $2^n$ and $5^n$ cells. A lab assistant notices that both counts begin with the same digit. What can this digit be?

---

## 46. mu00716 · answer 11 · number theory

**Original**

Find the smallest prime number which divides $n^2 - 3n + 13$ for some integer $n$.

**Rephrase**

What is the least prime number that divides $n^2 - 3n + 13$ for at least one integer $n$?

**Domain change**

A code generator outputs the value $n^2 - 3n + 13$ for any integer input $n$. What is the smallest prime number that divides at least one output of the generator?

---

## 47. mu00725 · answer 175 · number theory

**Original**

For a three-digit positive integer, we can multiply the three digits together. We call the result the *digit product* of that number. For example, $123$ has digit product $1 \times 2 \times 3 = 6$ and $524$ has digit product $5 \times 2 \times 4 = 40$. A number cannot begin with the digit $0$.
Determine the three-digit number that equals exactly five times its own digit product.

**Rephrase**

The digit product of a three-digit positive integer is the product of its three digits. For instance, $123$ has digit product $1 \times 2 \times 3 = 6$, and $524$ has digit product $5 \times 2 \times 4 = 40$. (The first digit of a number is never $0$.)
Find the three-digit number that is exactly five times its own digit product.

**Domain change**

A three-digit locker number (whose first digit is not $0$) has a key value equal to the product of its three digits: locker $123$ has key value $1 \times 2 \times 3 = 6$, and locker $524$ has key value $5 \times 2 \times 4 = 40$.
Which locker number is exactly five times its own key value?

---

## 48. mu00753 · answer 3 · number theory

**Original**

(Peter Boyvalenkov) Find the least positive integer which cannot be written in the form $x^3 - x^2y + y^2 + x - y$, where $x$ and $y$ are positive integers.

**Rephrase**

What is the smallest positive integer that cannot be expressed as $x^3 - x^2y + y^2 + x - y$ with $x$ and $y$ positive integers? (Peter Boyvalenkov)

**Domain change**

A game machine has two dials, each set to a positive integer: $x$ on the first and $y$ on the second. It then displays the number $x^3 - x^2y + y^2 + x - y$. What is the smallest positive integer that the machine can never display?

---

## 49. mu00755 · answer 36 · number theory

**Original**

Determine the natural numbers $n$ that are perfect squares, $2 \le n \le 1000$, such that $n = a^2 + b^2 + c^2$, where $a$ is the smallest proper divisor of $n$, and $b$ and $c$ are divisors of $n$, not necessarily distinct, greater than 1.

**Rephrase**

Find the perfect squares $n$ with $2 \le n \le 1000$ for which $n = a^2 + b^2 + c^2$, where $a$ is the smallest proper divisor of $n$, and $b$ and $c$ are divisors of $n$ greater than 1 (possibly equal).

**Domain change**

A tiler has $n$ unit tiles, where $n$ is a perfect square with $2 \le n \le 1000$. She wants to regroup all of them into three square patches with sides $a$, $b$ and $c$, so that $n = a^2 + b^2 + c^2$, where $a$ is the smallest proper divisor of $n$, and $b$ and $c$ are divisors of $n$ greater than 1 (possibly equal). For which $n$ is this possible?

---

## 50. mu00757 · answer 729 · number theory

**Original**

Find the number of 4-digit numbers (in base 10) having non-zero digits and which are divisible by 4 but not by 8.

**Rephrase**

How many 4-digit numbers in base 10 have no zero digit and are divisible by 4 but not by 8?

**Domain change**

A lottery prints tickets with 4-digit numbers (in base 10) that contain no digit zero. A ticket wins if its number is divisible by 4 but not by 8. How many winning tickets are there?

---

## 51. mu00775 · answer 634 · number theory

**Original**

The boat is sinking! Passengers must then be saved, but the rescuer must know their count. If the passengers group themselves into $7$, one group will only have $4$ passengers. If the passengers group themselves into $11$, one group will only have $7$ passengers. If the passengers group themselves into $13$, one group will only have $10$ passengers. How many passengers are there if the boat carried at most $1000$ passengers?

**Rephrase**

The boat is sinking, and the rescuer needs to know how many passengers there are. When the passengers form groups of $7$, one group has only $4$ passengers; in groups of $11$, one group has only $7$; in groups of $13$, one group has only $10$. The boat carried at most $1000$ passengers. How many passengers are there?

**Domain change**

A shop has at most $1000$ jars of honey to pack. In boxes of $7$, the last box holds only $4$ jars; in boxes of $11$, the last box holds only $7$; and in boxes of $13$, the last box holds only $10$. How many jars of honey are there?

---

## 52. mu00803 · answer 4 · other

**Original**

Find the exact value of $\frac{\sqrt{3}}{\sin 20^{\circ}}-\frac{1}{\cos 20^{\circ}}$.

**Rephrase**

Compute the exact value of $\frac{\sqrt{3}}{\sin 20^{\circ}}-\frac{1}{\cos 20^{\circ}}$.

**Domain change**

A surveyor's formula for a measurement taken at an angle of $20^{\circ}$ gives the length $\frac{\sqrt{3}}{\sin 20^{\circ}}-\frac{1}{\cos 20^{\circ}}$ metres. What is this length, exactly?

---

## 53. mu00804 · answer 840 · other

**Original**

In how many ways can the letters of the word ALGEBRA be arranged if the order of the vowels must remain unchanged?

**Rephrase**

How many arrangements of the letters of the word ALGEBRA keep its vowels in the same order as in the word?

**Domain change**

Seven letter tiles A, L, G, E, B, R, A spell the word ALGEBRA. The tiles are rearranged in a row. How many different seven-letter strings can be formed in which the vowels appear in the same order as in ALGEBRA, that is A, then E, then A?

---

## 54. mu00805 · answer 840 · other

**Original**

In how many ways can the letters of the word SPECIAL be permuted if the vowels are to appear in alphabetical order?

**Rephrase**

How many permutations of the letters of the word SPECIAL have the vowels in alphabetical order?

**Domain change**

Seven different flags, marked S, P, E, C, I, A and L, are hung in a row. The flags marked with vowels must appear in alphabetical order. In how many ways can the flags be hung?

---

## 55. mu00806 · answer 3 · other

**Original**

Find the number of real roots of the equation
$$
4 \cos (2007 a) = 2007 a
$$

**Rephrase**

How many real solutions $a$ does the equation
$$
4 \cos (2007 a) = 2007 a
$$
have?

**Domain change**

A spring oscillates so that its position at time $a$ (a real number) is $4 \cos (2007 a)$, while a cart moves along the same axis with position $2007 a$. At how many real times $a$ are they at the same position, i.e. how many real solutions does $4 \cos (2007 a) = 2007 a$ have?

---

## 56. mu00808 · answer 793 · other

**Original**

You roll a fair 12-sided die repeatedly. The probability that all the primes show up at least once before seeing any of the other numbers can be expressed as a fraction $p / q$ in lowest terms. What is $p+q$?

**Rephrase**

A fair 12-sided die is rolled again and again. Let $p / q$, in lowest terms, be the probability that every prime number shows up at least once before any number that is not prime shows up. What is $p+q$?

**Domain change**

A spinner is divided into 12 equal sectors carrying the same numbers as the faces of a standard 12-sided die. It is spun again and again. The probability that every prime number appears at least once before any other number appears is $p / q$ in lowest terms. What is $p+q$?

---

## 57. mu00812 · answer 16 · other

**Original**

Thomas and Michael are just two people in a large pool of well qualified candidates for appointment to a problem writing committee for a prestigious college math contest. It is 40 times more likely that both will serve if the size of the committee is increased from its traditional 3 members to a whopping $n$ members. Determine $n$. (Each person in the pool is equally likely to be chosen.)

**Rephrase**

Thomas and Michael are two of the many well-qualified candidates for a problem-writing committee of a prestigious college math contest, and every candidate is equally likely to be chosen. If the committee grows from its traditional 3 members to $n$ members, it becomes 40 times more likely that both of them serve. Find $n$.

**Domain change**

A large pool of volunteers includes two friends, Sara and Lina. A team is drawn at random from the pool, every volunteer being equally likely to be chosen. If the team size goes up from 3 to $n$ volunteers, the probability that both friends are on the team becomes 40 times as large. What is $n$?

---

## 58. mu00813 · answer 13 · other

**Original**

Let $\ell$ be the line through $(0,0)$ and tangent to the curve $y = x^{3} + x + 16$. Find the slope of $\ell$.

**Rephrase**

The line $\ell$ passes through the origin $(0,0)$ and is tangent to the curve $y = x^{3} + x + 16$. What is the slope of $\ell$?

**Domain change**

A laser placed at the point $(0,0)$ sends a straight beam that just grazes (is tangent to) a hill whose profile is the curve $y = x^{3} + x + 16$. What is the slope of the beam?

---

## 59. mu00814 · answer 14400 · other

**Original**

You are trapped in ancient Japan, and a giant enemy crab is approaching! You must defeat it by cutting off its two claws and six legs and attacking its weak point for massive damage. You cannot cut off any of its claws until you cut off at least three of its legs, and you cannot attack its weak point until you have cut off all of its claws and legs. In how many ways can you defeat the giant enemy crab? (Note that the legs are distinguishable, as are the claws.)

**Rephrase**

To defeat a giant enemy crab in ancient Japan, you must cut off its two claws and its six legs, one at a time, and then attack its weak point. No claw may be cut off before at least three legs have been cut off, and the weak point may only be attacked once all claws and legs are gone. The legs are distinguishable, and so are the claws. In how many ways can you defeat the crab?

**Domain change**

A technician must dismantle a robot by removing its two arms and its six wheels, one at a time, and then switching off its core. No arm may be removed before at least three wheels have been removed, and the core can only be switched off once all arms and wheels are removed. The wheels are distinguishable, and so are the arms. In how many orders can the technician dismantle the robot?

---

## 60. mu00818 · answer 25 · other

**Original**

Spencer is making burritos, each of which consists of one wrap and one filling. He has enough filling for up to four beef burritos and three chicken burritos. However, he only has five wraps for the burritos; in how many orders can he make exactly five burritos?

**Rephrase**

Spencer is making burritos, each made of one wrap and one filling. He has filling for at most four beef burritos and at most three chicken burritos, but he only has five wraps. In how many orders can he make exactly five burritos?

**Domain change**

A florist makes bouquets, each made of one vase and one kind of flower. She has enough roses for at most four rose bouquets and enough tulips for at most three tulip bouquets, but she only has five vases. In how many orders can she make exactly five bouquets?

---

## 61. mu00821 · answer 46 · other

**Original**

Jerry has ten distinguishable coins, each of which currently has heads facing up. He chooses one coin and flips it over, so it now has tails facing up. Then he picks another coin (possibly the same one as before) and flips it over. How many configurations of heads and tails are possible after these two flips?

**Rephrase**

Jerry has ten distinguishable coins, all showing heads. He picks one coin and turns it over, so that it shows tails. Then he picks a coin again (it may be the same one) and turns it over. How many different configurations of heads and tails are possible after these two flips?

**Domain change**

A row of ten distinguishable light switches is all off. A child flips one switch, then flips a switch again (possibly the same one). How many different on/off patterns of the ten switches are possible after these two flips?

---

## 62. mu00823 · answer 1011 · other

**Original**

Two players play a game where they are each given 10 indistinguishable units that must be distributed across three locations. (Units cannot be split.) At each location, a player wins at that location if the number of units they placed there is at least 2 more than the units of the other player. If both players distribute their units randomly (i.e. there is an equal probability of them distributing their units for any attainable distribution across the 3 locations), the probability that at least one location is won by one of the players can be expressed as $\frac{a}{b}$, where $a, b$ are relatively prime positive integers. Compute $100 a+b$.

**Rephrase**

Each of two players receives 10 identical units and splits them among three locations (units cannot be divided). A player wins a location if the number of units they put there is at least 2 more than the other player's. Both players choose their distributions at random, every possible distribution over the 3 locations being equally likely. The probability that at least one location is won by one of the players is $\frac{a}{b}$, where $a, b$ are relatively prime positive integers. Compute $100 a+b$.

**Domain change**

Two generals each command 10 identical soldiers, whom they send to three hills (soldiers cannot be split). A general captures a hill if he sends at least 2 more soldiers there than the other general. Each general chooses his distribution of soldiers over the 3 hills at random, every possible distribution being equally likely. The probability that at least one hill is captured by one of the generals is $\frac{a}{b}$, where $a, b$ are relatively prime positive integers. Compute $100 a+b$.

---

## 63. mu00824 · answer 109 · other

**Original**

Ainsley and Buddy play a game where they repeatedly roll a standard fair six-sided die. Ainsley wins if two multiples of $3$ in a row are rolled before a non-multiple of $3$ followed by a multiple of $3$, and Buddy wins otherwise. If the probability that Ainsley wins is $\frac{a}{b}$ for relatively prime positive integers $a$ and $b$, compute $100a + b$.

**Rephrase**

Ainsley and Buddy roll a fair standard six-sided die over and over. Ainsley wins if two multiples of $3$ come up in a row before a non-multiple of $3$ is immediately followed by a multiple of $3$; otherwise Buddy wins. Ainsley's probability of winning is $\frac{a}{b}$, with $a$ and $b$ relatively prime positive integers. Compute $100a + b$.

**Domain change**

A weather station records every day whether it is stormy. Each day is stormy with the same chance as rolling a multiple of $3$ on a fair six-sided die, independently of the other days. Team A wins a bet if two stormy days in a row occur before a calm day is immediately followed by a stormy day; otherwise Team B wins. The probability that Team A wins is $\frac{a}{b}$ for relatively prime positive integers $a$ and $b$. Compute $100a + b$.

---

## 64. mu00825 · answer 26597 · other

**Original**

Alice draws three cards from a standard 52-card deck with replacement. Ace through 10 are worth 1 to 10 points respectively, and the face cards King, Queen, and Jack are each worth 10 points. The probability that the sum of the point values of the cards drawn is a multiple of 10 can be written as $\frac{m}{n}$, where $m, n$ are positive integers and $\operatorname{gcd}(m, n)=1$. Find $100 m+n$.

**Rephrase**

Alice draws three cards, with replacement, from a standard 52-card deck. The cards Ace through 10 are worth 1 to 10 points respectively, and each King, Queen and Jack is worth 10 points. Let $\frac{m}{n}$, with $m, n$ positive integers and $\operatorname{gcd}(m, n)=1$, be the probability that the total of the points is a multiple of 10. Find $100 m+n$.

**Domain change**

A carnival wheel has 52 equal sectors, one for each card of a standard deck, and each sector is worth the points of its card: Ace through 10 are worth 1 to 10 points respectively, and King, Queen and Jack are each worth 10 points. Mia spins the wheel three times. The probability that her total is a multiple of 10 can be written as $\frac{m}{n}$, where $m, n$ are positive integers and $\operatorname{gcd}(m, n)=1$. Find $100 m+n$.

---

## 65. mu00828 · answer 125 · other

**Original**

Azar, Carl, Jon, and Sergey are the four players left in a singles tennis tournament. They are randomly assigned opponents in the semifinal matches, and the winners of those matches play each other in the final match to determine the winner of the tournament. When Azar plays Carl, Azar will win the match with probability $\frac{2}{3}$. When either Azar or Carl plays either Jon or Sergey, Azar or Carl will win the match with probability $\frac{3}{4}$. Assume that outcomes of different matches are independent. The probability that Carl will win the tournament is $\frac{p}{q}$, where $p$ and $q$ are relatively prime positive integers. Find $p+q$.

**Rephrase**

Four players remain in a singles tennis tournament: Azar, Carl, Jon and Sergey. The semifinal pairings are drawn at random, and the two semifinal winners play the final. When Azar plays Carl, Azar wins with probability $\frac{2}{3}$. When Azar or Carl plays Jon or Sergey, Azar or Carl wins with probability $\frac{3}{4}$. Outcomes of different matches are independent. The probability that Carl wins the tournament is $\frac{p}{q}$, where $p$ and $q$ are relatively prime positive integers. Find $p+q$.

**Domain change**

Four chess robots, Ares, Cato, Juno and Sol, reach the semifinals of a knockout tournament. The semifinal pairs are drawn at random, and the two winners play the final. When Ares plays Cato, Ares wins with probability $\frac{2}{3}$. When Ares or Cato plays Juno or Sol, Ares or Cato wins with probability $\frac{3}{4}$. Results of different games are independent. The probability that Cato wins the tournament is $\frac{p}{q}$, where $p$ and $q$ are relatively prime positive integers. Find $p+q$.

---

## 66. mu00829 · answer 209 · other

**Original**

A jar contains 8 red balls and 2 blue balls. Every minute, a ball is randomly removed. The probability that there exists a time during this process where there are more blue balls than red balls in the jar can be expressed as $\frac{a}{b}$ for relatively prime integers $a$ and $b$. Compute $100 a+b$.

**Rephrase**

A jar holds 8 red balls and 2 blue balls. Every minute, one ball chosen at random is taken out. The probability that at some moment the jar contains more blue balls than red balls is $\frac{a}{b}$, with $a$ and $b$ relatively prime integers. Compute $100 a+b$.

**Domain change**

A parking lot holds 8 red cars and 2 blue cars. Every minute, one of the parked cars, chosen at random, drives away. The probability that at some moment more blue cars than red cars are parked can be written as $\frac{a}{b}$ with $a$ and $b$ relatively prime integers. Compute $100 a+b$.

---

## 67. mu00833 · answer 56 · other

**Original**

Compute the number of ways to arrange the numbers $1$, $2$, $3$, $4$, $5$, $6$, and $7$ around a circle such that the product of every pair of adjacent numbers on the circle is at most $20$. (Rotations and reflections count as different arrangements.)

**Rephrase**

In how many ways can the numbers $1$, $2$, $3$, $4$, $5$, $6$ and $7$ be placed around a circle so that every two neighbouring numbers have a product of at most $20$? (Arrangements that differ by a rotation or a reflection count as different.)

**Domain change**

Seven guests with badges $1$, $2$, $3$, $4$, $5$, $6$ and $7$ sit at a round table with seven numbered chairs. Two neighbours get along only if the product of their badge numbers is at most $20$. In how many ways can the guests be seated so that all neighbours get along? (Seatings that differ by a rotation or a reflection count as different.)

---

## 68. mu00835 · answer 1000 · other

**Original**

Estimate the total number of pages that teams submitted to the Team Round this year. (All pages associated to at least one problem number count as submitted pages, even blank cover sheets for a problem.)  
Submit a positive integer $E$. If the correct answer is $A$, you will receive $\max \left(0, \left[20 \left(1 - \left(\frac{|E - A|}{100}\right)^{2 / 3}\right)\right]\right)$ points.

**Rephrase**

Give an estimate of the total number of pages that teams submitted to the Team Round this year. (Every page associated with at least one problem number counts as a submitted page, even a blank cover sheet for a problem.)
Submit a positive integer $E$. If the correct answer is $A$, you will receive $\max \left(0, \left[20 \left(1 - \left(\frac{|E - A|}{100}\right)^{2 / 3}\right)\right]\right)$ points.

**Domain change:** none (the answer depends on a real contest)

---
