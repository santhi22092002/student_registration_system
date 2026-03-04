courses = ["Python", "Java", "HTML", "CSS", "Javascript", "SQL"] # Tuples
# categories={"Programming","Frontend","Backend"}       #set
print("----------------STUDENT REGISTRATION SYSTEM---------------------\n")
name = input("Enter name of the student: ")  # Inputs
age = int(input("Enter age of the student: "))
email = input("Enter email of the student: ")
address = input("Enter address of the student: ")
if age < 15:  # conditional
    print("\n your not eligible to register because too young.")
    exit()
else:
    print("\n your eligible to register.")
    print("\nAvailable Courses: ")
    for i, c in enumerate(courses, start=1):
    #print(i+1,courses)
      print(f"{i}. {courses}")
      selected_courses = []
    num = int(input("How many courses do you want to select? "))
    for i in range(num):
        choice = int(input("enter course number: "))
    if 1 <= choice <= len(courses):
        selected_courses.append(courses[choice - 1])
    else:
        print("Invalid course number! Skipped.\n")

    unique_courses = list(set(selected_courses))
    student_profile = {
                "name": name,
                "age": age,
                "email": email,
                "address": address,
                "courses_selected": unique_courses,
                "total_courses": len(unique_courses)
            }
    print("\n------------Registratiopn Sucessful-------------")
    """  # final result"""
# print("student_profile.\n")
for key, value in student_profile.items():
    print(f"{key}: {value}")
