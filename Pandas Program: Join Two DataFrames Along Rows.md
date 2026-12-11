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
```
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['Alice', 'Bob', 'Charlie', 'David'],
    'marks': [85, 90, 78, 92]
}

student_data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['Emma', 'Frank', 'Grace', 'Henry'],
    'marks': [88, 76, 95, 82]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0, ignore_index=True)

print("Combined DataFrame:")
print(result)

```

## Output

Combined DataFrame:
  student_id     name  marks
0         S1    Alice     85
1         S2      Bob     90
2         S3  Charlie     78
3         S4    David     92
4         S5     Emma     88
5         S6    Frank     76
6         S7    Grace     95
7         S8    Henry     82

## Result
Thus, the Python program to join two Pandas DataFrames row-wise using the pd.concat() function with axis=0 was successfully executed.  
