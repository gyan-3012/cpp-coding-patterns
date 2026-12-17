# GROKKING THE CODING INTERVIEW PATTERNS (C++)

---

# PATTERN 1 : TWO POINTERS

## Pattern Trigger

- Compare from both ends
- Sorted array pair search
- In-place modifications
- Reduce O(n²) → O(n)

### Common Setup

```cpp
i = 0;
j = n - 1;

while (i < j)
```

---

## Quick Revision Table

| Problem | Pointer Movement |
|----------|----------------|
| Palindrome | Both move inward |
| Reverse Array | Swap + move inward |
| Pair Sum (Sorted) | Small sum → left++, Large sum → right-- |
| Valid Palindrome | Skip invalid chars + move inward |
| 3Sum | Fix i, then Pair Sum using left++ / right-- |
| Remove Nth Node from End | Fast gains (n+1) gap, then move fast & slow together |
| Sort Colors | 0 → low++,mid++ ; 1 → mid++ ; 2 → high-- |
| Reverse Words in a String | Store words → reverse with i,j |
| Valid Word Abbreviation | Letter match, number skip |
| Strobogrammatic Number | Match rotated pairs (6↔9, 0↔0...) |
| Minimum Moves to Palindrome | Match from right, swap to position |
| Next Palindrome Using Same Digits | Next permutation of left half, then mirror to build larger palindrome |
| Lowest Common Ancestor of a Binary Tree III | Move up via parent; jump to other starting node at root |
| Count Pairs Whose Sum is Less than Target | Sort ascending; if sum < target add (high - low) and low++, else high-- |
| Count Subarrays With Fixed Bounds | Track last minK, maxK, and out-of-bounds index; add max(0, min(min_pos, max_pos) - left_bound) |
| Get the Maximum Score | Two pointers on sorted arrays; take max running sum + switch at equal elements |
| Find the Lexicographically Largest String From Box II | Two pointers i, j with offset k; skip shared prefixes in O(n) |

---

# 1) Detect Palindrome

```text
i = 0, j = n - 1

while(i < j)
    s[i] != s[j] ? ❌
    i++, j--

✅ Palindrome
```

**Example**

```text
"madam" ✅
```

---

# 2) Reverse Array

```text
i = 0, j = n - 1

while(i < j)
    swap(A[i], A[j])
    i++, j--
```

**Example**

```text
[1,2,3,4] → [4,3,2,1]
```

**STL**

```cpp
swap(a, b)
```

- Swaps two values.

---

# 3) Pair With Given Sum (Sorted Array)

```text
Target = X

i = 0, j = n - 1

while(i < j)
    sum = A[i] + A[j]

    sum < X ? i++
    sum > X ? j--
    sum == X ? ✅
```

**Example**

```text
[1,2,4,6,8]
Target = 10

2 + 8 = 10 ✅
```

**Key**

```text
Sorted array allows
eliminating one side each step.
```

---

# 4) Valid Palindrome

```text
i = 0, j = n - 1

while(i < j)

    skip non-alphanumeric

    tolower(s[i]) != tolower(s[j]) ? ❌

    i++, j--

✅ Valid Palindrome
```

**Example**

```text
"A man, a plan, a canal: Panama" ✅
```

**STL**

```cpp
isalnum(ch)
```

- Letter or digit?

```cpp
tolower(ch)
```

- Convert to lowercase.

**Key**

```text
Detect Palindrome
+ Ignore Case
+ Ignore Special Chars
```

---

# 5) 3Sum (Triplet Sum to Zero)

```text
sort(A)

for i = 0 → n-3

    if duplicate A[i] → continue
    if A[i] > 0 → break

    left  = i + 1
    right = n - 1

    while(left < right)

        sum = A[i] + A[left] + A[right]

        sum < 0 ? left++
        sum > 0 ? right--

        sum == 0 ?

            store triplet ✅

            skip duplicate left
            skip duplicate right

            left++
            right--
```

**Example**

```text
[-3,0,1,2,-1,1,-2]

[-3,1,2]
[-2,0,2]
[-2,1,1]
[-1,0,1]
```

**STL**

```cpp
sort(nums.begin(), nums.end())
```

- Enables Two Pointers.
- Makes duplicate removal easy.

**Key**

```text
Sort

Fix first element

Use Two Pointers
for remaining pair

Skip duplicates
to avoid repeated triplets
```

**Pointer Movement**

```text
sum < 0 → left++
sum > 0 → right--
sum = 0 → save answer
```

**Remember**

```text
Skip duplicates at:

1. i
2. left
3. right

Early exit:

A[i] > 0 → break
```

---

# 6) Remove Nth Node from End of List

```text
dummy -> head

fast = dummy
slow = dummy

move fast (n + 1) steps

while(fast != NULL)

    fast = fast->next
    slow = slow->next

slow->next = slow->next->next

return dummy->next
```

**Example**

```text
[10,20,30,40,50]

n = 1

Result:
[10,20,30,40]
```

**Key**

```text
Maintain a gap of
(n + 1) nodes between

fast and slow

When fast reaches end,

slow points to node
before target node
```

**Pointer Movement**

```text
1. Move fast (n + 1) steps

2. Move fast & slow together

3. fast reaches NULL

4. slow is just before
   node to delete
```

**Complexity**

```text
Time  : O(sz)

fast moves (n + 1) steps

then both pointers move
(sz - n) steps

Total = sz + 1 = O(sz)

Space : O(1)

Uses only:
dummy, fast, slow
```

**Remember**

```text
Use dummy node

Handles head deletion
without extra checks

Target node:
slow->next

Delete by:

slow->next =
slow->next->next
```

---

# 7) Sort Colors

```text
low  = 0
mid  = 0
high = n - 1

while(mid <= high)

    A[mid] == 0 ?

        swap(A[low], A[mid])
        low++
        mid++

    A[mid] == 1 ?

        mid++

    A[mid] == 2 ?

        swap(A[mid], A[high])
        high--

        ❗ do NOT move mid
```

**Example**

```text
[2,0,2,1,1,0]

↓

[0,0,1,1,2,2]
```

**STL**

```cpp
swap(a, b)
```

- Swap elements in-place.

**Key**

```text
Dutch National Flag

[0 ... low-1]     → all 0s

[low ... mid-1]   → all 1s

[mid ... high]    → unknown

[high+1 ... n-1]  → all 2s
```

**Pointer Movement**

```text
0 found → low++, mid++

1 found → mid++

2 found → high--

(do not move mid)
```

**Complexity**

```text
Time  : O(n)

mid or high moves
on every iteration

Space : O(1)

Uses only:
low, mid, high
```

**Remember**

```text
When 2 is found:

swap(mid, high)

DO NOT move mid

because swapped value
from high is unprocessed
and must be checked again
```

---

# 8) Reverse Words in a String

```text
trim leading spaces
trim trailing spaces

extract words into vector

i = 0
j = words.size() - 1

while(i < j)

    swap(words[i], words[j])

    i++
    j--

join words
using single space
```

**Example**

```text
"  hello   world  "

↓

"world hello"
```

**STL**

```cpp
stringstream ss(str)
```

- Extract words while ignoring multiple spaces.

```cpp
ss >> word
```

- Reads one word at a time.

```cpp
swap(a, b)
```

- Reverses word positions.

**Key**

```text
1. Trim extra spaces

2. Store words
   in a vector

3. Reverse vector
   using Two Pointers

4. Join words with
   single spaces
```

**Pointer Movement**

```text
left  → first word
right → last word

swap

left++
right--
```

**Complexity**

```text
Time  : O(n)

Split string  : O(n)
Reverse words : O(n)

Overall       : O(n)

Space : O(n)

Words vector
+
Result string
```

**Remember**

```text
stringstream

automatically handles

multiple spaces

Result should have:

✓ No leading spaces
✓ No trailing spaces
✓ Single space between words
```

---

# 9) Valid Word Abbreviation

```text
i = 0
j = 0

while(i < word.size()
   && j < abbr.size())

    digit found ?

        abbr[j] == '0' ?
        return false ❌

        num = 0

        while(isdigit(abbr[j]))

            num =
            num * 10
            + digit

            j++

        i += num

    else

        word[i] != abbr[j] ?
        return false ❌

        i++
        j++

return

i == word.size()
&&
j == abbr.size()
```

**Example**

```text
word = "substitution"

abbr = "s10n"

✅ true
```

```text
word = "abcdefg"

abbr = "a05g"

❌ false

Leading zero
is not allowed
```

**STL**

```cpp
isdigit(ch)
```

- Checks whether character is a digit.

**Key**

```text
Two Pointers

i → word

j → abbreviation

Letter:
match directly

Number:
parse complete number
and skip that many
characters in word
```

**Pointer Movement**

```text
Letter match
→ i++, j++

Number found
→ parse num

→ i += num

→ j moves past
  all digits
```

**Complexity**

```text
Time  : O(n + m)

n = word length
m = abbr length

Each pointer traverses
its string once

Space : O(1)

Only uses:
i, j, num
```

**Remember**

```text
Leading zero
is invalid

"01" ❌

"05" ❌

"0" ❌

After traversal:

Both pointers must
reach the end
```

---

# 10) Strobogrammatic Number

```text
dict = {
    '0' -> '0'
    '1' -> '1'
    '8' -> '8'
    '6' -> '9'
    '9' -> '6'
}

left  = 0
right = n - 1

while(left <= right)

    digit not in dict ?
    ❌ false

    dict[num[left]]
    != num[right] ?

    ❌ false

    left++
    right--

✅ true
```

**Example**

```text
"69" ✅

6 -> 9
9 -> 6
```

```text
"962" ❌
```

**STL**

```cpp
unordered_map<char,char>
```

- Stores valid strobogrammatic mappings.

**Key**

```text
Compare digits
from both ends

using valid
rotation mappings

0 ↔ 0
1 ↔ 1
8 ↔ 8
6 ↔ 9
9 ↔ 6
```

**Pointer Movement**

```text
Valid pair

→ left++
→ right--
```

**Complexity**

```text
Time  : O(n)

Compare pairs
from both ends

Space : O(1)

Fixed-size map
(5 mappings only)
```

**Remember**

```text
Invalid digits:

2, 3, 4, 5, 7

immediately fail

Middle digit
must map to itself

0, 1, 8
```

---

# 11) Minimum Number of Moves to Make Palindrome

```text
moves = 0

i = 0
j = n - 1

while(i < j)

    k = j

    while(k > i
       && s[k] != s[i])

        k--

    k == i ?

        moves +=
        (n / 2) - i

    else

        while(k < j)

            swap(s[k], s[k+1])

            moves++
            k++

        j--

    i++
```

**Example**

```text
"ccxx"

↓

"cxxc"

↓

"xcxc"

Moves = 2
```

**STL**

```cpp
swap(a, b)
```

- Used for adjacent swaps.

**Key**

```text
Match each left
character with its

rightmost matching
character

Move match to j
using adjacent swaps

No match found?

Character belongs
in palindrome center
```

**Pointer Movement**

```text
i → left side

j → right side

k searches from
right to left

for matching s[i]
```

**Complexity**

```text
Time  : O(n²)

Outer loop : O(n)

Inner search +
swaps       : O(n)

Space : O(1)
```

**Remember**

```text
Case 1:

Match found

→ bring it to j
  using swaps

→ j--

Case 2:

k == i

No matching char

→ center character
  of odd palindrome

moves +=
(n / 2) - i

No swaps needed
```
---

# 12) Next Palindrome Using Same Digits

```text
if (len == 1) return ""

left = first n/2 digits
if (!nextPermutation(left)) return ""

mid = (len is odd) ? numStr[n/2] : ""
return (left + mid + reverse(left) > numStr) ? result : ""
```

**Example**

```text
"123321" -> left = "123" -> nextPerm = "132" -> mirror -> "132231" ✅
```

**STL**

```cpp
reverse(begin, end)
```

- Reverses range after `i`; mirrors `left`.

```cpp
swap(a, b)
```

- Swaps digit at `i` with `j`.

**Key**

```text
Compute the next lexicographical permutation of the left half and mirror it (keeping the middle digit unchanged if odd length).
```

**Pointer Movement**

```text
Scan from end of left half with i to find digits[i] < digits[i + 1], then scan from end with j for digits[j] > digits[i], swap, and reverse suffix.
```

**Complexity**

```text
Time  : O(n)
n = length of the input string

Space : O(n)
For storing the left half and the resulting palindrome
```

**Remember**

```text
Return "" if length is 1, no larger permutation of left half exists, or the mirrored palindrome is not greater than numStr.
Keep the middle digit fixed for odd-length strings.
```

---

# 13) Lowest Common Ancestor of a Binary Tree III

```text
ptr1 = p
ptr2 = q

while (ptr1 != ptr2):
    ptr1 = (ptr1->parent != nullptr) ? ptr1->parent : q
    ptr2 = (ptr2->parent != nullptr) ? ptr2->parent : p

return ptr1
```

**Example**

```text
p = 25, q = 75 (both share parent 50) -> meet at 50 ✅
```

**Key**

```text
Switching starting points after reaching the top makes both pointers travel the same total distance to meet at the LCA.
```

**Pointer Movement**

```text
Move up via parent pointer; when reaching nullptr (no parent), jump to the other starting node.
```

**Complexity**

```text
Time  : O(h)
h = height of the tree (each pointer may traverse up to h steps in worst case)

Space : O(1)
Only two pointers are maintained in constant space
```

**Remember**

```text
Root is not given, so traverse upward using parent pointers.
Jump to the other starting node when parent is nullptr (not when the current pointer itself is nullptr).
```

---

# 14) Count Pairs Whose Sum is Less than Target

```text
sort nums ascending
count = 0, low = 0, high = n - 1

while low < high:
    if nums[low] + nums[high] < target:
        count += high - low
        low++
    else:
        high--

return count
```

**Example**

```text
Sorted nums with low < high and nums[low] + nums[high] < target -> adds (high - low) valid pairs for current low, then increments low.
```

**Key**

```text
In a sorted array, if nums[low] + nums[high] < target, every index from low + 1 to high paired with low also has sum < target.
```

**Pointer Movement**

```text
Start low at 0 and high at n - 1; increment low when sum < target, otherwise decrement high until low < high no longer holds.
```

**Complexity**

```text
Time  : O(n log n)
Sorting takes O(n log n) and single two-pointer traversal takes O(n)

Space : O(n)
Creates a new list to store sorted elements; two-pointer traversal uses constant extra space
```

**Remember**

```text
Count index pairs (i, j) with i < j, not distinct values; values and target may be negative.
Add (high - low) when sum < target before moving low forward so smaller high values are counted together.
```

---

# 15) Count Subarrays With Fixed Bounds

```text
min_pos = max_pos = left_bound = -1, count = 0

for i from 0 to n - 1:
    if nums[i] < minK or nums[i] > maxK:
        left_bound = i, min_pos = max_pos = -1
    if nums[i] == minK: min_pos = i
    if nums[i] == maxK: max_pos = i
    if min_pos != -1 and max_pos != -1:
        count += max(0, min(min_pos, max_pos) - left_bound)

return count
```

**Example**

```text
With min_pos and max_pos valid (not -1), earliest valid start is min(min_pos, max_pos) + 1 -> adds (earliest_start - (left_bound + 1)) valid subarrays ending at i.
```

**Key**

```text
Track the latest positions of minK, maxK, and any out-of-range element so valid starting indices ending at i can be counted in a single pass.
```

**Pointer Movement**

```text
Advance index i left-to-right across nums; update min_pos/max_pos on matches, or set left_bound = i and reset min_pos/max_pos to -1 outside [minK, maxK].
```

**Complexity**

```text
Time  : O(n)
n = length of nums (single traversal with constant-time operations per step)

Space : O(1)
Only a fixed number of extra variables are used
```

**Remember**

```text
Subarrays must be contiguous and have min equal to minK and max equal to maxK (no elements outside [minK, maxK]).
Out-of-range elements invalidate earlier subarrays by advancing left_bound to i and resetting min_pos and max_pos to -1.
```

---

# 16) Get the Maximum Score

```text
i = 0, j = 0, sum1 = 0, sum2 = 0

while i < n and j < m:
    if nums1[i] < nums2[j]: sum1 += nums1[i++]
    else if nums1[i] > nums2[j]: sum2 += nums2[j++]
    else:
        best = max(sum1, sum2) + nums1[i]
        sum1 = sum2 = best
        i++, j++

add remaining elements of nums1 to sum1 and nums2 to sum2
return max(sum1, sum2) % MOD
```

**Example**

```text
nums1 = [2, 4, 5, 8, 10], nums2 = [4, 6, 8, 9] -> 30 ✅
```

**STL**

```cpp
max(a, b)
```

- Picks larger running sum at each matching value and at final return.

**Key**

```text
Accumulate sums independently on both sorted arrays and merge at common values using max(sum1, sum2) + common value.
```

**Pointer Movement**

```text
Advance pointer with smaller value and add to its sum; when equal, add common value to max(sum1, sum2), sync both sums, and advance both i and j.
```

**Complexity**

```text
Time  : O(n + m)
n = length of nums1, m = length of nums2 (single pass through both arrays)

Space : O(1)
Only pointer indices and running sum variables are used
```

**Remember**

```text
Sorted arrays, distinct elements per array, switch only on equal values.
Modulo 10^9 + 7 on final answer, 64-bit sums before modulo to avoid overflow.
```

---

# 17) Find the Lexicographically Largest String From Box II

```text
if numFriends == 1: return word
i = 0, j = 1

while j < n:
    k = 0
    while j + k < n and word[i + k] == word[j + k]: k++
    if j + k < n and word[j + k] > word[i + k]:
        temp = i, i = j
        j = max(j + 1, temp + k + 1)
    else:
        j = j + k + 1

return substring starting at i of length (n - numFriends + 1)
```

**Example**

```text
word = "dbca", numFriends = 2 -> "dbc" ✅
```

**STL**

```cpp
max(a, b)
```

- Advances `j` past overlapping positions when switching best start `i` to `j`.

**Key**

```text
Track best start i and candidate start j using offset k to skip common prefixes and jump past compared regions in a single pass.
```

**Pointer Movement**

```text
Advance k while word[i + k] == word[j + k]; on mismatch, if word[j + k] > word[i + k] set i = j and jump j to max(j + 1, temp + k + 1), else set j = j + k + 1.
```

**Complexity**

```text
Time  : O(n)
n = length of word (each character compared at most a constant number of times; j skips redundant regions)

Space : O(1)
Constant space is used for pointer variables only
```

**Remember**

```text
numFriends == 1 returns full word; max segment length = len(word) - numFriends + 1.
Update i = j only when word[j + k] > word[i + k]; skip shared prefix via k.
```

---

# NEXT TO ADD

- [ ] Remove Duplicates
- [ ] Squares of Sorted Array
- [ ] Triplet Sum to Zero (3Sum)
- [ ] 3Sum Closest
- [ ] Dutch National Flag
- [ ] Triplet Smaller Sum
- [ ] Backspace String Compare