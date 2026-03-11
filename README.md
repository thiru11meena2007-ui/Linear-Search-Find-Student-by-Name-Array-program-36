# Linear-Search-Find-Student-by-Name-Array-program-36

students = ["Alice", "Bob", "Charlie", "David", "Eva"]
target = "Charlie"

index = -1
for i, student in enumerate(students):
    if student == target:
        index = i
        break

if index != -1:
    print(f"Student {target} found at index {index}")
else:
    print(f"Student {target} not found")



    Student Charlie found at index 2
