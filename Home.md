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

## Show how many patients have a birth_date with 2010 as the birth year.
`SELECT COUNT(*) as num_patients`
`FROM patients`
`WHERE YEAR(birth_date) = 2010;`

## Show the first_name, last_name, and height of the patient with the greatest height.
`SELECT first_name, last_name, height`
`FROM patients`
`WHERE height = (SELECT MAX(height) FROM patients);`

## Show all columns for patients who have one of the following patient_ids:
1,45,534,879,1000
`SELECT *`
`FROM patients`
`WHERE patient_id IN (1, 45, 534, 879, 1000);`

## Show the total number of admissions
`SELECT COUNT(*) as total_admissions`
`FROM admissions;`

## Show all the columns from admissions where the patient was admitted and discharged on the same day.
`SELECT *`
`FROM admissions`
`WHERE DATE(admission_date) = DATE(discharge_date);`

## Show the patient id and the total number of admissions for patient_id 579.
`SELECT patient_id, COUNT(*) AS total_admissions`
`FROM admissions`
`WHERE patient_id = 579;`

## Based on the cities that our patients live in, show unique cities that are in province_id 'NS'?
`SELECT DISTINCT city`
`FROM patients`
`INNER JOIN province_names`
`ON patients.province_id = province_names.province_id`
`WHERE province_names.province_id = 'NS';`

## Write a query to find the first_name, last name and birth date of patients who has height greater than 160 and weight greater than 70
`SELECT first_name, last_name, birth_date`
`FROM patients`
`WHERE height > 160 AND weight > 70;`

## Write a query to find list of patients first_name, last_name, and allergies from Hamilton where allergies are not null
SELECT first_name, last_name, allergies
FROM patients
WHERE city = 'Hamilton' AND allergies IS NOT NULL;

## Based on cities where our patient lives in, write a query to display the list of unique city starting with a vowel (a, e, i, o, u). Show `the result order in ascending by city.`
`SELECT DISTINCT city`
`FROM patients`
`WHERE city LIKE 'A%' OR city LIKE 'E%' OR city LIKE 'I%' OR city LIKE 'O%' OR city LIKE 'U%'`
`ORDER BY city ASC;`


# MEDIUM QUESTIONS: 

## Show unique birth years from patients and order them by ascending.
`SELECT DISTINCT YEAR(birth_date) AS birth_year`
`FROM patients`
`ORDER BY birth_year ASC;`

## Show unique first names from the patients table which only occurs once in the list.

For example, if two or more people are named 'John' in the first_name column then don't include their name in the output list. If only 1 person is named 'Leo' then include them in the output.

```
SELECT first_name
FROM patients
GROUP BY first_name
HAVING COUNT(*) = 1
```

## Here's the SQL query to retrieve patient_id and first_name from patients where their first_name starts and ends with 's' and is at least 6 characters long:

`SELECT patient_id, first_name`
`FROM patients`
`WHERE first_name LIKE 's%s' AND LENGTH(first_name) >= 6;`

# HARD QUESTIONS: 

## We are looking for a specific patient. Pull all columns for the patient who matches the following criteria:
- First_name contains an 'r' after the first two letters.
- Identifies their gender as 'F'
- Born in February, May, or December
- Their weight would be between 60kg and 80kg
- Their patient_id is an odd number
- They are from the city 'Kingston'
```
SELECT *
FROM patients
WHERE first_name LIKE '__r%' 
    AND gender = 'F' 
    AND MONTH(birth_date) IN (2, 5, 12) 
    AND weight BETWEEN 60 AND 80 
    AND patient_id % 2 = 1 
    AND city = 'Kingston';
```

