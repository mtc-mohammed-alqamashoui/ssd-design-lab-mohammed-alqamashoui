# UML Validation and Consistency Checklist

## Syntax check

- [x] PlantUML sources render without syntax errors.
- [x] Use-case arrows correctly connect the Student actor to its use case.
- [x] Class associations use valid PlantUML notation.

## Naming consistency

- [x] `Student` appears in both the use-case and class diagrams.
- [x] `Course` appears in both the class diagram and the use-case narrative.
- [x] The association is named `registers`.
- [x] Multiplicity is documented: one Student may register for zero or more Courses.
- [x] “Check Prerequisite” is included by “Register Course” and has a traceable responsibility.

## Traceability mini-checklist

- [x] “Register Course” maps to `Student.registerCourse(course: Course)`.
- [x] The flow is implemented as responsibility on the `Student` class.
- [x] Each use case has at least one traceable class responsibility.
