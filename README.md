# Software Engineering
The purpose of this module was to generate a python code which will string multiple activity rows together into a single row showing the shifts start and end time. 

## Version 1.0
This version served as proof of concept.
[Download V1.0](ipynb_files/SeatingTransformation-V1.0.ipynb)


## Version 1.1
Added Comments and notes to the existing code explaining what each line does.
[Download V1.1](ipynb_files/SeatingTransformation-V1.1.ipynb)


## Version 1.2
The code was split from one solid block into separate sections making it easier to manager and change the order.
[Download V1.2](ipynb_files/SeatingTransformation-V1.2.ipynb)


## Version 1.3
Added row counts, column errors and altered the code to drop rows for offline activities like Annual Leave, Sickness, and other absences
We only wanted activates where the agent was working.
[Download V1.3](ipynb_files/SeatingTransformation-V1.3.ipynb)


## Version 1.4
Rewrote the code at the end to create more accurate results. We also dropped any rows that were less than 30 minutes to avoid any stand alone breaks.
If someone had annual leave it would still show their 30 minute lunch break but we cant drop lunches like we did in version 1.3 as it would create gaps in the shifts.
Dropping them after the data has been joined prevents errors.
[Download V1.4](ipynb_files/SeatingTransformation-V1.4.ipynb)


## Version 1.5
Added Import OS and Import System to the beginning of the code. Created an IF statement where if the CSV was not generated on the day the code is running it will fail.
Separated the Headers Creating code into the next block.
[Download V1.5](ipynb_files/SeatingTransformation-V1.5.ipynb)


## Version 1.6
Reordered code to drop activates before it started linking the rows together. Added additional error checks such as null counts and describe commands.
[Download V1.6](ipynb_files/SeatingTransformation-V1.6.ipynb)


## Version 1.7
This is the completed version of the code adding in unit test cases and final comments.
The IF statement that tested if the source data was created on the current date was replaced with assert unit testing.
Another unit test was added to make sure the rows before were higher than the rows after the activities were dropped. 
A third unit test was added to make sure the dataset contained data before it gave the final results.
[Download V1.7](ipynb_files/SeatingTransformation-V1.7.ipynb)


## Version 1.8 - Final Version
Updated key code elements to work as functions instead of normal code. Some further alteration to the code was needed to support the introduction of functions.
[Download V1.8](ipynb_files/SeatingTransformation-V1.8_Final.ipynb)
