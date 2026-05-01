# Count Sentence Algorithm

## Description
This program reads a sentence character by character until it reaches a full stop (`.`).  
It then calculates:
- The **length** of the sentence (number of characters)
- The **number of words**
- The **number of vowels**

---

## Input
- A sentence ending with a period `.`  
- Characters are read one by one

---

## Output
- Total number of characters (excluding `.`)
- Total number of words
- Total number of vowels

---

## Algorithm

1. Initialize:
   - `length = 0`
   - `word = 1`
   - `vowel = 0`

2. Read first character `ch`

3. While `ch != '.'`:
   - Increment `length`
   - If `ch == ' '` → increment `word`
   - If `ch` is a vowel (a, e, i, o, u, y in upper/lower case) → increment `vowel`
   - Read next character

4. End loop when `.` is reached

5. Display results:
   - length
   - words
   - vowels

---

## Vowel Set
Vowels considered:
