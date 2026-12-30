# Use Case: Register

Actor: Vistor

Pre-Condition: Vistor is not logged in; Main
page display.


Main Flow (Happy Path):
    1. Vistor opens the registration page.
    2. Vistor enters the required information.
    3. System validates the entered information.
    4. System checks whether the email is already registered.
    4. System redirects vistor to the main page.


Alternative Flow: users enter invalid data -> system display an error message.



# Use Case: Manage Skills

Actor: Job Seeker

Pre-Condition: Job Seeker is logged in; Main
page display.


Main Flow (Happy Path):
    1. Job Seeker opens Manage Skills page.
    2. Job Seeker enters skills.
    3. System validates entered skills.
    4. System adds the entered skills to the database.
    5. Ststem dispalys a success message.


Alternative Flow: Job Seeker entered an invalid skill -> System display an error message.



# Use Case: Get Career Recommendations


Pre-Condition: Job Seeker is logged in; Get Career Recommendations
page display.

Actor: Job Seeker


Main Flow (Happy Path):
    1. Job Seeker selects get career recommendation page.
    2. system matchs job seeker skills with other careers.
    3. system displays the top three recoomended occupations based on skills.
    4. system displays skills required for each career.


Alternative Flow: System did not find a match -> system displays a message.


# Use Case: Explor Occupation


Pre-Condition: Job Seeker is logged in; Get Explor Occupation
page display.

Actor: Job Seeker


Main Flow (Happy Path):
    1. Job Seeker selects explor occupation
    2. Job Seeker selects a career
    3. system matchs the job seeker selected career and match its skills.
    4. system displays gap skills.