# bt
erDiagram
    STUDENT ||--o{ ENROLLMENT : registers
    CLASS_SECTION ||--o{ ENROLLMENT : has
    COURSE ||--o{ CLASS_SECTION : includes
    INSTRUCTOR ||--o{ CLASS_SECTION : teaches

    STUDENT {
        string StudentID PK
        string FullName
        date DateOfBirth
        string Gender
        string Email
        string Faculty
    }

    COURSE {
        string CourseID PK
        string CourseName
        int Credits
        string Faculty
    }

    INSTRUCTOR {
        string InstructorID PK
        string FullName
        string Degree
        string Email
        string Faculty
    }

    CLASS_SECTION {
        string SectionID PK
        string Semester
        int AcademicYear
        string Room
        string CourseID FK
        string InstructorID FK
    }

    ENROLLMENT {
        string StudentID PK, FK
        string SectionID PK, FK
        date EnrollmentDate
        string Status
    }
