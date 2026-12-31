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
<img width="1358" height="655" alt="image" src="https://github.com/user-attachments/assets/94777cb4-72d6-43a7-bbce-c52915bfde3d" />



https://public.tableau.com/app/profile/aaron.do2314/viz/Drugproblem1/DrugInteractionReview?publish=yes



Key Findings: 
-There are 5 patients with potential ddis
1. Jane Doe is currently on 2 opioids analgesics that can not only produce addictive effects and can cause respiratory depression if taken together
2. Megan Gold is taking an antiplatelet medication while warfarin is an anticoagulant, when taken together could cause gastrointestinal bleeding, hemorrhage, and more. Can we taken together if advised to do so by PCP.
3. John Smith has a DDI between ibuprofen and meloxicam since these are both duplicate NSAID medications and could result in gastroinestinal bleeding and kidney injury.
4. Daniel Brown is taking A SNRI antidepressant along with Diazepam which is an benzodiazepine these medications have their own risks of dizziness, drowsiness, impaired coordination, falls in older adults and when combined can make these side effects elavated
5. Megan Davis taking both meloxicam and trazodone though not a major concern this could lead to increased risk of gastrointestinal bleeding and more bruising
6. Samantha Garden: same as Megan Davis taking meloxicam and trazodone at the same time.



Analysis: 
-I used SQL to join prescription, appointment, patient and medication records, then self-joined the result to list every drug pair for six selected patients. This produced 18 pairs, which I reviewed for interactions and visualized in Tableau.
-Interactions should be reviewed by a pharmacist or prescriber especially more severe interactions and follow up appointments should be looked into especially for drugs like warfarin. Moderate interactions if prescribed by PCP at the same time need some monitoring but and possible questions to pharmacists.
-Limitations: prescriptions does not list if active at the same time which could change what interactions are happening at the same time or if there is any concern for the patient. 

# 2. Medication Safety(Specialty)
  -Find any data to see what doctors are presribing outside their specialty

  ```
  create table flagged_speciality_medication (
    speciality_id int,
    medication_id int);

 insert into flagged_speciality_medication (speciality_id, medication_id)
values (1, 28),  
       (1, 45),  
       (1, 35),  
       (1, 50),  
       (6, 39),  
       (6, 42), 
       (6, 16);  
       
select pr.prescription_id, d.doctor_id, d.name as doctor,
       s.name as speciality, m.medication_id, m.name as drug
from prescription pr
join appointment a on a.appointment_id = pr.appointment_id
join doctor d      on d.doctor_id = a.doctor_id
join speciality s  on s.speciality_id = d.speciality_id
join medication m  on m.medication_id = pr.medication_id
join flagged_speciality_medication f
  on f.speciality_id = s.speciality_id
 and f.medication_id = m.medication_id;
    
   ```

   <img width="1206" height="963" alt="image" src="https://github.com/user-attachments/assets/7ea5532a-3909-4ee4-aba7-9ffc6392b7e0" />
https://public.tableau.com/app/profile/aaron.do2314/viz/healthcare2_17986780607330/Dashboard1?publish=yes

Key Findings: 
1.Cardiology specialty prescribing outside scope of practice, Dr. John Doe prescribed hydrocodone and tramadol both pain medications that should be with a separate specialist. Dr. Robert Chen prescribed venlafaxine which is a depression medication along with that diazepam which is usually used for anxiety, seizures and so on.
2.Ophthalmology specialty prescribing outside scope of practice as well, Dr. David Smith prescribed escitalopram a drug mainly used for depression. Dr. Emily Chen prescribed Lorazepam a medication anxiety along with seizures in some cases and warfarin a blood thinner. 


Analysis:
-I've used sql to create a table along with inserting specific values into to display the flagged medications and then join the tables together to display those flagged medications. I also used tableau to make a dashboard.
-In a hospital setting prescribing outside the scope of practice can be detrimental since the hospital as a whole has to take liability, patient harm, along with the doctor involved as well. With that this could lead to missed monitoring for patient medications and potential interactions with other drugs. Pharmacists do tend to check for this to see if doctors are prescribing outside of their specialty but its something that constantly happens then that could waste time and resources of the hospital as well.
-Limitations: in terms of limitations it does not list prescriber DEA for Dr. John Doe a valid dea is needed and having authority to prescribe pain medications. 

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

