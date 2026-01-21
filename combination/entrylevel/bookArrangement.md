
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
