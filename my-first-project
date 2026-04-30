def main(): 
    print("=== Student Grade Management System Of Bozorgmehr University ===")
    
    while True:
        try:
            num_students = int(input("Enter number of students: "))
            if num_students > 0:
                break
            else:
                print("Number must be greater than zero!")
        except ValueError:
            print("Please enter an integer!")
    
    student_names = []
    num_courses_list = []
    grades = []  
    
    for i in range(num_students):
        print(f"\n=== Student {i + 1} Information ===")
        
        name = input("Student name: ").strip()
        while not name:
            print("Name cannot be empty!")
            name = input("Student name: ").strip()
        student_names.append(name)
        
        while True:
            try:
                num_courses = int(input("Number of courses: "))
                if num_courses > 0:
                    num_courses_list.append(num_courses)
                    break
                else:
                    print("Number of courses must be greater than zero!")
            except ValueError:
                print("Please enter an integer!")
        
        student_grades = []
        print("Enter grades (between 0 and 20):")
        for j in range(num_courses):
            while True:
                try:
                    grade = float(input(f"Grade for course {j + 1}: "))
                    if 0 <= grade <= 20:
                        student_grades.append(grade)
                        break
                    else:
                        print("Grade must be between 0 and 20!")
                except ValueError:
                    print("Please enter a number!")
        
        grades.append(student_grades)
    
    while True:
        print("\n" + "="*40)
        print("=== Main Menu ===")
        print("1. Show specific student information")
        print("2. Show overall highest and lowest grades")
        print("3. Show overall statistics for all students")
        print("4. Show list of all students with averages")
        print("5. Exit")
        print("="*40)
        
        choice = input("Your choice (1-5): ").strip()
        
        if choice == "1":
            show_student_info(student_names, num_courses_list, grades)
        elif choice == "2":
            show_min_max_all(grades)
        elif choice == "3":
            show_overall_stats(grades)
        elif choice == "4":
            show_all_students(student_names, num_courses_list, grades)
        elif choice == "5":
            print("\nThank you! Exiting program...")
            break
        else:
            print("  Invalid option! Please enter a number between 1 and 5.")


def show_student_info(names, courses, grades):
    """Show specific student information"""
    if not names:
        print("  No students registered!")
        return
    
    print("\nList of students:")
    for i, name in enumerate(names, 1):
        print(f"{i}. {name}")
    
    while True:
        try:
            student_num = int(input("\nSelect student number: "))
            if 1 <= student_num <= len(names):
                student_index = student_num - 1
                break
            else:
                print(f"  Number must be between 1 and {len(names)}!")
        except ValueError:
            print("  Please enter a number!")
    
    student_grades = grades[student_index]
    
    if not student_grades:
        print("  This student has no grades!")
        return
    
    average = sum(student_grades) / len(student_grades)
    min_grade = min(student_grades)
    max_grade = max(student_grades)
    
    print("\n" + "="*50)
    print(f" Statistics for student: {names[student_index]}")
    print("="*50)
    print(f"Number of courses: {courses[student_index]}")
    print(f"Grade average: {average:.2f}")
    print(f"Highest grade: {max_grade:.2f}")
    print(f"Lowest grade: {min_grade:.2f}")
    
    print("\n Grade list:")
    for i, grade in enumerate(student_grades, 1):
        print(f"  Course {i}: {grade:.2f}")
    
    print(f"\n Status: ", end="")
    if average >= 17:
        print("Excellent ")
    elif average >= 15:
        print("Good ")
    elif average >= 12:
        print("Acceptable ")
    elif average >= 10:
        print("Needs improvement ")
    else:
        print("Conditional ")


def show_min_max_all(grades):
    """Show highest and lowest grades among all students"""
    if not grades or all(len(student_grades) == 0 for student_grades in grades):
        print("  No grades registered!")
        return
    
    all_grades = []
    for student_grades in grades:
        all_grades.extend(student_grades)
    
    if not all_grades:
        print("  No grades registered!")
        return
    
    min_grade = min(all_grades)
    max_grade = max(all_grades)
    
    print("\n" + "="*50)
    print(" Highest and lowest grades of all students")
    print("="*50)
    print(f" Total number of grades: {len(all_grades)}")
    print(f" Highest grade: {max_grade:.2f}")
    print(f" Lowest grade: {min_grade:.2f}")
    print("="*50)


def show_overall_stats(grades):
    """Show overall statistics for all students"""
    if not grades or all(len(student_grades) == 0 for student_grades in grades):
        print("  No grades registered!")
        return
    
    all_grades = []
    for student_grades in grades:
        all_grades.extend(student_grades)
    
    if not all_grades:
        print("  No grades registered!")
        return
    
    total_grades = len(all_grades)
    average_all = sum(all_grades) / total_grades
    min_grade = min(all_grades)
    max_grade = max(all_grades)
    
    sorted_grades = sorted(all_grades)
    mid = total_grades // 2
    if total_grades % 2 == 0:
        median = (sorted_grades[mid - 1] + sorted_grades[mid]) / 2
    else:
        median = sorted_grades[mid]
    
    print("\n" + "="*50)
    print(" Overall statistics for all students")
    print("="*50)
    print(f" Total number of grades: {total_grades}")
    print(f" Overall average: {average_all:.2f}")
    print(f" Grade median: {median:.2f}")
    print(f" Highest grade: {max_grade:.2f}")
    print(f" Lowest grade: {min_grade:.2f}")
    print("="*50)


def show_all_students(names, courses, grades):
    """Show list of all students with averages"""
    if not names:
        print("  No students registered!")
        return
    
    print("\n" + "="*60)
    print(f"{'No.':<8} {'Student Name':<20} {'Courses':<12} {'Average':<10} {'Status':<10}")
    print("="*60)
    
    for i in range(len(names)):
        student_grades = grades[i]
        if student_grades:
            average = sum(student_grades) / len(student_grades)
            status = get_status(average)
            print(f"{i+1:<8} {names[i]:<20} {courses[i]:<12} {average:<10.2f} {status:<10}")
        else:
            print(f"{i+1:<8} {names[i]:<20} {courses[i]:<12} {'None':<10} {'---':<10}")
    
    print("="*60)


def get_status(average):
    """Determine student status based on average"""
    if average >= 17:
        return "Excellent"
    elif average >= 15:
        return "Good"
    elif average >= 12:
        return "Acceptable"
    elif average >= 10:
        return "Needs improvement"
    else:
        return "Conditional"


if __name__ == "__main__":
    main()
    
# this is my first project
