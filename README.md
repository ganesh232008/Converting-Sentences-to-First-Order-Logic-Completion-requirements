# Workshop 2: Converting Sentences to First-Order Logic (FOL)

**Developer:** L Ganesh Kanna  
**Register Number:** 212225230072

## Aim
To write and execute a Python program that converts the given English statements into First-Order Logic (FOL) expressions and verifies them against a student knowledge base.

## Requirements
* **Hardware:** Personal Computer / Laptop with minimum 4 GB RAM
* **Software:** Windows / Linux / macOS, Python 3.x (Jupyter Notebook / Google Colab / VS Code)

## Algorithm
1. **Start** the program.
2. **Define the Domain:** Create sets for `Students` and `Subjects` (`English`, `Math`, `Science`).
3. **Define the Knowledge Base (Predicates):** Store student performance records representing the predicates `Passed(x, y)` and `Failed(x, y)`.
4. **Formulate FOL Rules:**
   * **Statement 1:** Check if there exist at least 2 distinct students `x` such that `Failed(x, English)`.
   * **Statement 2:** Check if there exist at least 5 distinct students `x` such that `∀y (Subject(y) → Passed(x, y))`.
   * **Statement 3:** Check if there exist at least 15 distinct students `x` such that `Passed(x, Math)`.
   * **Statement 4:** Check if there exist at least 20 distinct students `x` such that `∀y (Subject(y) → Failed(x, y))`.
5. **Evaluate & Display:** Print each English sentence, its corresponding First-Order Logic representation, and its verification status.
6. **Stop** the program.

## Procedure
1. Open Jupyter Notebook, Google Colab, or VS Code.
2. Create a new file named `fol_conversion.py` (or `.ipynb`).
3. Copy and paste the Python source code into the editor.
4. Execute the program and verify the converted FOL expressions and boolean verification results.

## Program Code 

```python
# Workshop 2: Converting Sentences to First Order Logic (FOL)

# 1. Domain Definition
subjects = ["English", "Math", "Science"]

# Knowledge Base: {Student_ID: {Subject: Status}}
# S1-S20: Failed all subjects | S21-S25: Passed all subjects | S26-S35: Passed Math & Science
knowledge_base = {}

for i in range(1, 21):
    knowledge_base[f"S{i}"] = {"English": "Failed", "Math": "Failed", "Science": "Failed"}

for i in range(21, 26):
    knowledge_base[f"S{i}"] = {"English": "Passed", "Math": "Passed", "Science": "Passed"}

for i in range(26, 36):
    knowledge_base[f"S{i}"] = {"English": "Failed", "Math": "Passed", "Science": "Passed"}


# 2. Predicate Functions
def passed(student, subject):
    return knowledge_base[student][subject] == "Passed"

def failed(student, subject):
    return knowledge_base[student][subject] == "Failed"


# 3. FOL Verification Functions
# Statement 1: Two students failed in English
def fol_statement_1():
    matching = [s for s in knowledge_base if failed(s, "English")]
    return len(matching) >= 2

# Statement 2: Five students passed in all subjects
def fol_statement_2():
    matching = [s for s in knowledge_base if all(passed(s, sub) for sub in subjects)]
    return len(matching) >= 5

# Statement 3: Fifteen students passed in Math
def fol_statement_3():
    matching = [s for s in knowledge_base if passed(s, "Math")]
    return len(matching) >= 15

# Statement 4: Twenty students failed in all subjects
def fol_statement_4():
    matching = [s for s in knowledge_base if all(failed(s, sub) for sub in subjects)]
    return len(matching) >= 20


# 4. Display Input Sentences, FOL Expressions, and Verification
statements = [
    (
        "1. Two students failed in English.",
        "∃x1 ∃x2 (Student(x1) ∧ Student(x2) ∧ Failed(x1, English) ∧ Failed(x2, English) ∧ x1 ≠ x2)",
        fol_statement_1()
    ),
    (
        "2. Five students passed in all subjects.",
        "∃x1...∃x5 (∧_{i=1..5} (Student(xi) ∧ ∀y (Subject(y) → Passed(xi, y))) ∧ distinct(x1..x5))",
        fol_statement_2()
    ),
    (
        "3. Fifteen students passed in Math.",
        "∃x1...∃x15 (∧_{i=1..15} (Student(xi) ∧ Passed(xi, Math)) ∧ distinct(x1..x15))",
        fol_statement_3()
    ),
    (
        "4. Twenty students failed in all subjects.",
        "∃x1...∃x20 (∧_{i=1..20} (Student(xi) ∧ ∀y (Subject(y) → Failed(xi, y))) ∧ distinct(x1..x20))",
        fol_statement_4()
    )
]

print("=== FIRST-ORDER LOGIC CONVERSION & VERIFICATION ===\n")
for sentence, fol, status in statements:
    print(f"Sentence : {sentence}")
    print(f"FOL      : {fol}")
    print(f"Verified : {status}\n")
```



## Output
<img width="1242" height="352" alt="image" src="https://github.com/user-attachments/assets/adf170d8-524a-429b-97e5-041ca4eecb91" />


## Result
Thus, the given English sentences were successfully converted into First-Order Logic (FOL) expressions and verified using Python.
