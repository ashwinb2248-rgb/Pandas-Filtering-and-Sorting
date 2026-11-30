
import pandas as pd

n = int(input())

names = []
marks = []
attendance = []

for i in range(n):
    name, mark, attend = input().split()

    names.append(name)
    marks.append(int(mark))
    attendance.append(int(attend))

# Create DataFrame
df = pd.DataFrame({
    "Name": names,
    "Marks": marks,
    "Attendance": attendance
})

# Filter eligible students
eligible = df[
    (df["Marks"] >= 60) &
    (df["Attendance"] >= 75)
]

# Sort by marks descending and name ascending
eligible = eligible.sort_values(
    by=["Marks", "Name"],
    ascending=[False, True]
)

# Display result
if len(eligible) == 0:
    print("No Eligible Students")
else:
    print(eligible.to_string(index=False))

# Display total count
print("Total Eligible Students:", len(eligible))
