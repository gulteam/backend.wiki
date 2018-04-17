**(!) All labels should be in upper case!**

* `USER` basic node, representated every user. (Divided by roles: lecturer/department/deanery/etc.)
    * Fields:
        * `FIRST_NAME` 
        * `SECOND_NAME` 
        * `LOGIN` - any identifier mail or smth. else
        * `PASSWORD` - password or hash 
    * Relationships:
        * `HAS_TOKEN` to `TOKEN`
        * `IS_A` to `ROLE` - relation to user's role.
***
* `FACULTY` label for faculty.
    * Fields:
        * `NAME`
    * Relationships:
        * `DIVIDES_TO` to `DEPARTMENT`
        * `CONTAINS` to `USER`
***
* `DEPARTMENT` label for departmnt.
    * Fields:
        * `NAME`
    * Relationships:
        * `CONTAINS` to `USER`
***
* `TOKEN` label for authorization token.
    * Fields:
        * `DATA`
    * Relationships:
***
* `ROLE` role label for department member. Department members select the people that responsible for the courses.
    * Fields:
        * `NAME` - [LECTURER | DEAN_MEMBER | DEPARTMENT_MEMBER | USER | ADMINISTRATOR]
    * Relationships:
        * `HAS_AUTHORITY` to `AUTHORITY` - relation to role's special authorities.
***
* `AUTHORITY` authorites like "Edit course" or "Change roles".
    * Fields:
        * `NAME`
    * Relationships:
***
* `BASIC_EDUCATION_PROGRAM` label for basic education program.
    * Fields:
        * `NAME`
    * Relationships:
        * `CONTAINS` to `COURSE`, `TEMPLATE_COURSE` - relation to parts of education program.
        * `CREATED_BY` to `USER` - 1:1 to user who create this education program in DB.
        * `BELONGS_TO` to `FACULTY` - 1:1 to faculty for which this education program creates.
***
* `TEMPLATE_COURSE` label for template for courses, that will be used by departments, to create new courses.
    * Fields:
        * `AMOUNT` - amount in hours.
        * `SEMESTER` - semester in which course will be read.
        * `ATTESTATION_FORM` - [EXAM | CREDIT | DIFFERENTEATED_CREDIT | OTHER]
    * Relationships:
***
* `COURSE` label for course
    * Fields:
        * `NAME` - name of course.
        * `AMOUNT` - amount in hours.
        * `SEMESTER` - semester in which course will be read.
        * `ATTESTATION_FORM` - [EXAM | CREDIT | DIFFERENTEATED_CREDIT | OTHER]
        * `APPROVED` - flag that means if course approved, or it need to be checked.
    * Relationships:
        * `CREATED_BY` to `USER` - 1:1 to user who create this course in DB.
        * `BASED_ON` to `COURSE` - relationship to previous course.
        * `IMPLEMENTS` to `TEMPLATE_COURSE` - it means that this course based on selected template.
        * `READS_BY` to `LECTURER`
        * `BELONGS` to `DEPARTMENT` - for every course there is a department, which chose lecturer to read course.
        * `DEVELOPS` to `COMPETENCE`, `SKILLS`, `KNOWLEDGE`
***
* `SKILLS` label for skills - ability to apply knowledge to specific situations. Skills are developed through practice.
    * Fields:
        * `DESCRIPTION` - text, that represent skill.
    * Relationships:
***
* `KNOWLEDGE` label for knowledge - any theoretical information.
    * Fields:
        * `DESCRIPTION` - text, that represent knowledge.
    * Relationships:
***
* `LABOR_FUNCTION` label for labor function.
    * Fields:
        * `NAME` - name of labor function.
        * `CODE` - identifier of labor function.
        * `QUALIFICATION_LEVEL` - integer value, that describes the requiments for education.
    * Relationships:
        * `REQUIRE` to `SKILLS`, `KNOWLEDGE`.
***
* `GENERALIZED_LABOR_FUNCTION` label for generalized labor function.
    * Fields:
        * `NAME` - name of generalized labor function.
        * `CODE` - identifier of generalized labor function.
        * `QUALIFICATION_LEVEL` - integer value, that describes the requiments for education.
    * Relationships:
        * `INCLUDES` to `LABOR_FUNCTION`.
***
* `PROFESSIONAL_STANDART` label for professional standart.
    * Fields:
        * `NAME` - name of professional standart.
        * `CODE` - identifier of professional standart.
    * Relationships:
        * `INCLUDES` to `GENERALIZED_LABOR_FUNCTION`
***
* `COMPETENCE` label for competence
    * Fields:
        * `NAME` - name of competention.
        * `CODE` - identifier of competention.
    * Relationships:
