## Welcome to the VeriJira wiki!

Design and implement a software tool for keeping track of issues in a VERILAB software company.

### data structure

**_employee_**

  id_employee -          long

  first_name  -          string

  last_name   -          string

  role        -          string (DEVELOPER, TESTER, PROJECT_LEADER, ADMIN)

**_project_**

  id_project   -         long

  project_name -         string

  description  -         string

**_issue_**

  id_issue     -         long 

  issue_key    -         string

  fk_project   -         long (id of a project that this issue belongs to) 

  type         -         string (BUG, FEATURE, TEST)

  priority     -         string (HIGH, MEDIUM, LOW)

  status       -         string (OPEN, IN_PROGRESS, CLOSED)

  fk_assignee  -         long (id of a user that this issue is assign to)

  title        -         string

  description  -         string

**_bug_**

  id_bug       -         long

  found_in     -         string

  fixed_in     -         string

  severity     -         string (CRITICAL, MAJOR, MODERATE, MINOR)

  fk_test      -         long (id of a issue with type test that tests this bug, can be null)

**_test_**

  id_test      -         long 

  test_type    -         string (MANUAL, AUTOMATIC)

  test_description -     string

**_feature_**

  id_feature   -         long 

  implementation_steps - string

  fk_test      -         long (id of a issue with type test that tests this feature, can be null)


### Functionalities
- add/edit/delete employees
- add/edit/delete projects
- add/edit/delete issues

### Data
- data stored in csv files
- data stored in database

### User interface implementation
- console commands
- swing desktop application
- web application
