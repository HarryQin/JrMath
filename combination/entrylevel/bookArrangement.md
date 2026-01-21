
I have 4 different math books and 4 different English books, how many ways I can put them in bookshelf if there are no math book side by side and no english book side by side


Based on the rules of combinatorics, here is the step-by-step solution for your variation of the problem.

Since you have an equal number of Math and English books (**4** of each), the only way to ensure **no** books of the same subject are side-by-side is to make them alternate perfectly.

There are two possible patterns for this:

**Case 1: Start with a Math book**
Pattern: **M — E — M — E — M — E — M — E**
* **Math Books:** You have 4 different Math books to place in the 4 "M" spots. The number of ways is **$4!$** (24).
* **English Books:** You have 4 different English books to place in the 4 "E" spots. The number of ways is **$4!$** (24).
* **Calculation:** $24 \times 24 = 576$ ways.

**Case 2: Start with an English book**
Pattern: **E — M — E — M — E — M — E — M**
* This is the exact same calculation, just swapping the starting position.
* **Calculation:** $4! \times 4! = 576$ ways.

### **Total Arrangements**
To get the final answer, add the two cases together:
$$576 + 576 = \mathbf{1,152}$$


## **Practice Set: Alternating & Adjacency Restrictions**

**Problem 1: Equal Groups (Row)**
You have 5 distinct Red cards and 5 distinct Black cards. In how many ways can you line them up in a row such that no two cards of the same color are next to each other?

**Problem 2: Unequal Groups (Row)**
A bookshelf contains 6 distinct Physics books and 5 distinct Chemistry books. In how many ways can you arrange them on a shelf if no two Chemistry books can be next to each other?

**Problem 3: The "Gap Method" vs. Alternating**
You have 6 distinct Math books and 3 distinct English books.
(a) In how many ways can you arrange them so that **no two English books** are together?
(b) Why can you **not** simply alternate them like in Problem 1?

**Problem 4: Circular Alternating**
4 boys and 4 girls want to sit around a circular table. In how many ways can they sit if they must alternate genders (Boy-Girl-Boy-Girl...)?

---

### **Solutions**

#### **Solution 1: Equal Groups**
This is identical in structure to your "4 Math, 4 English" question. Since the groups are equal ($5$ and $5$), there are two valid patterns:
1.  **R B R B R B R B R B**
2.  **B R B R B R B R B R**

* Arrange the 5 Red cards: $5! = 120$ ways.
* Arrange the 5 Black cards: $5! = 120$ ways.
* Total calculation: $2 \times (120 \times 120) = 2 \times 14,400 = \mathbf{28,800}$.

#### **Solution 2: Unequal Groups**
Since you have **6** Physics and **5** Chemistry books, the books *must* interlock perfectly to separate the Chemistry books. There is only **one** valid pattern because the larger group (Physics) must be on the ends:
* Pattern: **P C P C P C P C P C P**

* Arrange 6 Physics books: $6! = 720$ ways.
* Arrange 5 Chemistry books: $5! = 120$ ways.
* Total calculation: $720 \times 120 = \mathbf{86,400}$.

#### **Solution 3: Gap Method vs. Alternating**
**(a) No English books together**
Since the groups are very different in size (6 vs 3), you cannot simply alternate them (e.g., M E M E M...). You must use the **Gap Method**.
1.  Place the 6 Math books first: **_ M _ M _ M _ M _ M _ M _**
    * There are $6! = 720$ ways to arrange the Math books.
2.  This creates **7** spaces (including the ends) for the English books.
3.  Place the 3 English books in any of these 7 spaces:
    * $P(7, 3) = 7 \times 6 \times 5 = 210$ ways.
4.  Total: $720 \times 210 = \mathbf{151,200}$.

**(b) Why not alternate?**
You cannot alternate because there are not enough English books to separate the Math books. If you tried **M E M E M E M**, you would be left with two extra Math books that would inevitably end up next to each other (e.g., ...M **M M**).

#### **Solution 4: Circular Alternating**
Circular arrangements are tricky because rotations are considered the same.
1.  **Fix one person** to anchor the circle (e.g., sit one Boy down). This handles the rotation and leaves $(n-1)$ spots relative to him.
2.  The remaining 3 Boys must sit in the specific "Boy" seats relative to the first Boy.
    * Ways to seat remaining Boys: $3! = 6$.
3.  The 4 Girls must sit in the 4 gaps between the Boys.
    * Ways to seat Girls: $4! = 24$.
4.  Total: $6 \times 24 = \mathbf{144}$.

*(Note: Unlike the row problem, you do **not** multiply by 2 for the pattern "Girl first" vs "Boy first" because in a circle, rotating the table makes those patterns identical.)*

Here are three practice problems dealing with **identical items**.

The main trap here is overcounting. When items are identical, you don't use Factorials ($n!$) to arrange them because swapping two identical items doesn't create a new arrangement. Instead, you mostly use **Combinations ($\binom{n}{k}$)** or simple counting.

### **Practice Set: Identical Items**

**Problem 1: The "Alternating" Trap**
You have 5 **identical** Red marbles and 5 **identical** Blue marbles. In how many ways can you arrange them in a row such that no two marbles of the same color are adjacent?

**Problem 2: The "Identical Gap" Method**
You have 7 **identical** white plates and 3 **identical** black plates. In how many ways can you stack them if no two black plates can be next to each other?

**Problem 3: The Hybrid (Distinct + Identical)**
You have 4 **different** Harry Potter books and 3 **identical** copies of a Dictionary. In how many ways can you arrange them on a shelf so that no two Dictionaries are next to each other?

---

### **Solutions**

#### **Solution 1: The "Alternating" Trap**
* **Logic:** Just like with distinct items, there are only two valid color patterns:
    1.  R B R B R B R B R B
    2.  B R B R B R B R B R
* **The Difference:** Since the Red marbles are identical, there is only **1 way** to place them into the "R" slots. Since the Blue marbles are identical, there is only **1 way** to place them into the "B" slots.
* **Calculation:** $1 \times 1 + 1 \times 1 = \mathbf{2}$.
* *(Compare this to the 28,800 ways when they were distinct!)*

#### **Solution 2: The "Identical Gap" Method**
* **Step 1:** Place the majority group first (the 7 White plates).
    * Since they are identical, there is only **1 way** to arrange them: $W \ W \ W \ W \ W \ W \ W$.
* **Step 2:** Identify the gaps.
    * $\_ W \_ W \_ W \_ W \_ W \_ W \_ W \_$
    * There are **8** possible spaces (6 in between + 2 ends) where we can place the Black plates.
* **Step 3:** Place the Black plates.
    * We need to choose 3 spaces out of the 8 available.
    * Since the Black plates are identical, the order in which we place them doesn't matter. We just need to select the spots.
    * Use the Combination formula: $\binom{8}{3}$.
* **Calculation:** $\frac{8 \times 7 \times 6}{3 \times 2 \times 1} = 56$.
* **Answer:** **56**.

#### **Solution 3: The Hybrid (Distinct + Identical)**
* **Step 1:** Arrange the distinct items (Harry Potter books) first.
    * There are 4 different books, so: $4! = 24$ ways.
* **Step 2:** Identify the gaps.
    * $\_ H \_ H \_ H \_ H \_$
    * There are **5** gaps created around the 4 books.
* **Step 3:** Place the identical items (Dictionaries).
    * We need to put the 3 identical dictionaries into 3 of those 5 gaps.
    * Since the dictionaries are identical, we use **Combinations** (choosing spots), not Permutations.
    * Choose 3 spots from 5: $\binom{5}{3}$.
    * $\binom{5}{3} = \frac{5 \times 4 \times 3}{3 \times 2 \times 1} = 10$.
* **Total Calculation:** (Arrangement of Distinct) $\times$ (Placement of Identical)
    * $24 \times 10 = \mathbf{240}$.

### **Summary Rule**
* **Distinct Items:** Use Factorials ($n!$) and Permutations ($P(n,k)$) because order matters.
* **Identical Items:** Use **1** (if placing all of them) or **Combinations ($\binom{n}{k}$)** (if choosing specific spots for them) because order does not matter.

---
