# elif-project
note calculator
print("STUDENT GRADE AVERAGE CALCULATOR")

number_of_courses = int(input("Enter the number of courses: "))

total = 0

for i in range(number_of_courses):
    grade = float(input(f"Enter grade for course {i + 1}: "))
    total += grade

average = total / number_of_courses

print("Average grade:", round(average, 2))

if average >= 85:
    print("Status: Excellent")
elif average >= 70:
    print("Status: Good")
elif average >= 50:
    print("Status: Pass")
else:
    print("Status: Fail")
