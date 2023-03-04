Welcome to the www.sql-practice.com wiki!
All below answers are solved by ChatGPT

----
# EASY QUESTIONS: 

## Show first name, last name, and gender of patients who's gender is 'M'
`SELECT first_name, last_name, gender`
`FROM patients`
`WHERE gender = 'M';`

## Show first name and last name of patients who does not have allergies. (null)
`SELECT first_name, last_name`
`FROM patients`
`WHERE allergies IS NULL;`

## Update the patients table for the allergies column. If the patient's allergies is null then replace it with 'NKA'
`UPDATE patients`
`SET allergies = 'NKA'`
`WHERE allergies IS NULL;`

## Show first name and last name concatinated into one column to show their full name.
`SELECT CONCAT(first_name, ' ', last_name) AS full_name`
`FROM patients;`

## Show first name, last name, and the full province name of each patient.
`SELECT p.first_name, p.last_name, pr.province_name`
`FROM patients p`
`JOIN province_names pr`
`ON p.province_id = pr.province_id;`


# MEDIUM QUESTIONS: 

# HARD QUESTIONS: 