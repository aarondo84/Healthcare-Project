# Healthcare-Project

# Overview
Analysis of medication safety, data quality, and prescribing patterns. All of which are very common for healthcare management in inpatient setting along with outpatient. 

# Questions
1. **Medication Safety**: Are any patients that are on medications that could have potential DDIs( Drug-Drug Interactions)
   -Do any of the high alert medication need follow up appointments and to be monitored?
2. **Medication Safety**: Are doctors prescribing outside their specialty?
3. **Prescribing Patterns**: Which medications and drug types are prescribed most often?
4. **Data Quality**: Are there any duplicates of patient data or other related files?
5. **Medication Information**: Are Identical drug sets being given to different patient?
6. **Medication Categorization**: Can each prescription get a risk level?

# Analysis 

# 1. Medication Safety(DDI)
  -Find major DDIs and see if any need a follow up appointment with PCP.

  ```
  with rx as (select p.patient_id, p.name, a.appointment_date, m.medication_id,  m.name as drug
from prescription pr
join appointment a on a.appointment_id = pr.appointment_id
join patient p     on p.patient_id = a.patient_id
join medication m  on m.medication_id = pr.medication_id
)
select x.patient_id, x.name, x.drug as drug_1, y.drug as drug_2
from rx x
join rx y on x.patient_id = y.patient_id
         and x.medication_id < y.medication_id
where x.patient_id in (2,16,1,9,10,20)

  ```
<img width="459" height="375" alt="image" src="https://github.com/user-attachments/assets/488900e8-a0f0-41f2-8923-5c8123209de4" />

Key Findings: 

Analysis: 

# 2. Medication Safety(Specialty)
  -Find any data to see what doctors are presribing outside their specialty

  ```

  ```

Key Findings: 

Analysis:


# 3. Prescribing Pattern
  -Examine which are the most commonly prescribed medications

  ```

  ```

Key Findings:

Analysis:

# 4. Data Quality

  ```

  ```

Key Findings: 

Analysis:


# 5. Medication Information 
  -Are there common prescription regimens being prescribed?

  ```

  ```
Key Findings: 

Analysis:

# 6. Medication Categorization 
  -can each prescription be assigned a risk level?

  ```

  ```

Key Findings: 

Analysis:



# Summary/Final Analysis



# Resources: PostgreSQL, Dbeaver, Lexicomp, Lexidrug, Claude

