# University ERD

An Entity Relationship Diagram for a university system, designed from a set of written requirements before writing any code.

Drawn using ERDPlus.

## Requirements

![Requirements](requirements.png)

1. A student enrolls in courses. A student can enroll in more than one course, and each course can have more than one student.
2. Each student has only one mentor (a professor). A professor can mentor more than one student.
3. Each professor can teach only one course.
4. Each course can have only one professor.
5. A course can have an unassigned professor.
6. A professor can teach no courses.

## ERD

![ERD](erd.png)

## Entities and Attributes

**Student**
- ID (primary key)
- Name (composite: First Name, Mid Name, Last Name)
- Birth Date
- Age (derived from Birth Date)
- Phone (multivalued)

**Course**
- ID (primary key)
- Name
- Credit Hours

**Professor**
- ID (primary key)
- Name
- Salary

## Relationships

**Registers (Student - Course)**
Many to many. A student can register in many courses, and a course can have many students. The relationship has its own attribute: Registers Date.

**Mentor (Student - Professor)**
Many to one. Each student has exactly one mentor, and a professor can mentor many students (or none).

**Teaches (Course - Professor)**
One to one, optional on both sides. A professor teaches at most one course, and a course has at most one professor. This covers "a course can have no professor" and "a professor can teach no courses".

## Note About the Multivalued Attribute

The attribute **Phone** is drawn as a multivalued attribute, because a student can have more than one phone number.

Using multivalued attributes is not preferred in database design. A single column cannot properly hold several values.

In the upcoming lessons, this will be handled when the ERD is converted to tables, by separating the multivalued attribute into its own table, for example:

    Phone (StudentID, Phone)

where each row holds one phone number for one student. This ERD will be updated then.

## Next Steps

- Convert the ERD to relational tables.
- Write the SQL script to create the database.
