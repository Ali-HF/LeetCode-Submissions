# LeetCode Submissions

A collection of **29** LeetCode problems solved in **C** and **C++**.

## Solved Problems

| Problem | Language | File |
| --- | --- | --- |
| `141-linked-list-cycle` | C++ | [`141-linked-list-cycle/linked-list-cycle.cpp`](141-linked-list-cycle/linked-list-cycle.cpp) |
| `206-reverse-linked-list` | C++ | [`206-reverse-linked-list/reverse-linked-list.cpp`](206-reverse-linked-list/reverse-linked-list.cpp) |
| `908-middle-of-the-linked-list` | C++ | [`908-middle-of-the-linked-list/middle-of-the-linked-list.cpp`](908-middle-of-the-linked-list/middle-of-the-linked-list.cpp) |
| Add Binary | C | [`Add Binary`](Add%20Binary) |
| Add Digits | C | [`Add Digits`](Add%20Digits) |
| Count and Say | C | [`Count and Say`](Count%20and%20Say) |
| Count Operations to obtain zero | C | [`Count Operations to obtain zero`](Count%20Operations%20to%20obtain%20zero) |
| Find First and Last Position of Element in Sorted Array | C++ | [`Find First and Last Position of Element in Sorted Array`](Find%20First%20and%20Last%20Position%20of%20Element%20in%20Sorted%20Array) |
| jewels and stones | C | [`jewels and stones`](jewels%20and%20stones) |
| Length of Last Word | C | [`Length of Last Word`](Length%20of%20Last%20Word) |
| Longest Common Prefix | C | [`Longest Common Prefix`](Longest%20Common%20Prefix) |
| Number Compliment | C | [`Number Compliment`](Number%20Compliment) |
| Number of 1 bits | C | [`Number of 1 bits`](Number%20of%201%20bits) |
| Palindrome Number | C | [`Palindrome Number`](Palindrome%20Number) |
| Perfect Number | C | [`Perfect Number`](Perfect%20Number) |
| Plus One | C | [`Plus One`](Plus%20One) |
| Power of Two | C | [`Power of Two`](Power%20of%20Two) |
| Remove Duplicates from Sorted  Array | C | [`Remove Duplicates from Sorted  Array`](Remove%20Duplicates%20from%20Sorted%20%20Array) |
| Remove Element | C | [`Remove Element`](Remove%20Element) |
| Reverse Integer | C | [`Reverse Integer`](Reverse%20Integer) |
| Roman to Integer | C | [`Roman to Integer`](Roman%20to%20Integer) |
| Single Number | C | [`Single Number`](Single%20Number) |
| Sort an Array | C | [`Sort an Array`](Sort%20an%20Array) |
| Sqrt(x) | C | [`Sqrt(x)`](Sqrt(x)) |
| Sum Multiples | C | [`Sum Multiples`](Sum%20Multiples) |
| To Lower Case | C | [`To Lower Case`](To%20Lower%20Case) |
| Two Sum | C | [`Two Sum`](Two%20Sum) |
| Valid Parentheses | C | [`Valid Parentheses`](Valid%20Parentheses) |
| Valid Perfect Square | C | [`Valid Perfect Square`](Valid%20Perfect%20Square) |

## How to Run Locally

Most root-level files contain the LeetCode `Solution` / function implementation directly (designed to run inside LeetCode's test harness), while standalone programs with `main()` can be compiled locally:

```bash
# Clone the repository
git clone https://github.com/Ali-HF/LeetCode-Submissions.git
cd LeetCode-Submissions

# Example: compile a C++ file
g++ -std=c++17 -O2 141-linked-list-cycle/linked-list-cycle.cpp -o solution

# Note: root-level extensionless files can be compiled explicitly by language with -x:
gcc -x c "Two Sum" -c -o two_sum.o
```
