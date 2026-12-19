# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

Add code here
```
import pandas as pd

student_data1 = pd.DataFrame({
    'Name': ['Arun', 'Bala'],
    'Age': [20, 21]
})

student_data2 = pd.DataFrame({
    'Name': ['Kumar', 'Ravi'],
    'Age': [22, 23]
})

result = pd.concat([student_data1, student_data2], axis=0)

print(result)
```

## Output
```
    Name  Age
0   Arun   20
1   Bala   21
0  Kumar   22
1   Ravi   23
```
## Result
Thus, the Python program to join two DataFrames row-wise using the Pandas concat() function was executed successfully.
