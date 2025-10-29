# SQLMurderSolution
Just to show up the process I've used to find the murder.

URL for the mistery if you want to play: https://mystery.knightlab.com/

- You vaguely remember that the crime was a ​murder​ that occurred sometime on ​Jan.15, 2018​ and that it took place in ​SQL City​.

1st Query (All we have is the crime type, the city where it happened and the date...)
SELECT * FROM CRIME_SCENE_REPORT
WHERE type = 'murder' 
AND city = 'SQL City' 
AND date = '20180115';

- Security footage shows that there were 2 witnesses. The first witness lives at the last house on "Northwestern Dr". The second witness, named Annabel, lives somewhere on "Franklin Ave".

2nd Query (Now we query for the first witness...)
SELECT * FROM PERSON
WHERE ADDRESS_STREET_NAME = 'Northwestern Dr'
ORDER BY ADDRESS_NUMBER DESC
LIMIT 1;

- Witness 1 = Last House on Northwestern Dr
  name: Morty Shapiro, ID 14887, license 118009, ssn 111564949

3rd Query (Now we query for the second witness...)
SELECT * FROM PERSON
WHERE NAME LIKE 'Annabel%' 
AND ADDRESS_STREET_NAME = 'Franklin Ave';

- Witness 2 = Annabel, lives on Franklin Ave 
  name: Annabel Miller, ID 16371, license 490173, ssn 318771143

4th Query (Here we grab both's interviews and testimonials)
SELECT * FROM INTERVIEW WHERE PERSON_ID IN ('14887','16371')

- Morty's testimonial: I heard a gunshot and then saw a man run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with "48Z". Only gold members have those bags. The man got into a car with a plate that included "H42W".
- Annabel's testimonial: I saw the murder happen, and I recognized the killer from my gym when I was working out last week on January the 9th.

5th Query (From the informations we got from Morty, we can match all the information)
SELECT PERSON_ID, PR.NAME, PLATE_NUMBER, GF.ID AS gym_id, GF.MEMBERSHIP_STATUS
FROM GET_FIT_NOW_MEMBER GF
INNER JOIN PERSON PR
ON GF.PERSON_ID = PR.ID
INNER JOIN DRIVERS_LICENSE DL
ON PR.LICENSE_ID = DL.ID
WHERE GF.ID LIKE '48Z%' 
AND GF.MEMBERSHIP_STATUS = 'gold';

- 67318	Jeremy Bowers	0H42W2	48Z55	gold

6th Query (From the information from Annabel's testimonial, we can find who made checkin at that day with that membership number.)
SELECT * FROM GET_FIT_NOW_CHECK_IN 
WHERE CHECK_IN_DATE LIKE '%0109' 
AND MEMBERSHIP_ID LIKE '48Z%'

- 48Z7A	20180109	1600	1730 --Joe Germuska
- 48Z55	20180109	1530	1700 --Jeremy Bowers

7th Query (We assume it's Jeremy Bowers since everything matches, and we remove Joe Germuska from the suspects because his license plate does not match Morty's testimonial.)
SELECT * FROM INTERVIEW WHERE PERSON_ID = '67318'; --Jeremy Bowers

- Jeremy Bowers' testimonial: I was hired by a woman with a lot of money. I don't know her name but I know she's around 5'5" (65") or 5'7" (67"). She has red hair and she drives a Tesla Model S. I know that she attended the SQL Symphony Concert 3 times in December 2017.

8th Query (Based on Jeremy's testimonial, we can search within the drivers_license registers for a match)
SELECT P.ID, P.NAME, D.* FROM DRIVERS_LICENSE D
INNER JOIN PERSON P
ON P.LICENSE_ID = D.ID
WHERE GENDER = 'female'
AND HAIR_COLOR = 'red'
AND HEIGHT >= 65 
AND HEIGHT <= 67
AND CAR_MAKE = 'Tesla'
AND CAR_MODEL = 'Model S'

- 78881	Red Korb	918773	48	65	black	red	female	917UU3	Tesla	Model S
- 90700	Regina George	291182	65	66	blue	red	female	08CM64	Tesla	Model S
- 99716	Miranda Priestly	202298	68	66	green	red	female	500123	Tesla	Model S

9th Query (Because we had three matches, we can use the event to filter out.)
SELECT PERSON_ID, COUNT(PERSON_ID) AS CHECKIN_COUNT
FROM FACEBOOK_EVENT_CHECKIN
WHERE EVENT_NAME = 'SQL Symphony Concert' 
AND DATE LIKE '201712%' 
GROUP BY PERSON_ID
HAVING COUNT(PERSON_ID) >= 3
ORDER BY PERSON_ID DESC;

- 99716	3
- 24556	3

10th Query (We can already tell its person_id 99716, Miranda Priestly, but we can make sure by matching the ids found in the event checkin to the license_ids found based on suspect's characteristics)
SELECT * FROM PERSON
WHERE ID IN ('99716','24556')
AND LICENSE_ID IN ('202298','291182','918773')

- 99716	Miranda Priestly	202298	1883	Golden Ave	987756388

11th Query (Finally we can insert the solution and verify if we got it right!)
INSERT INTO solution VALUES (1, 'Miranda Priestly');
SELECT value FROM solution;

- Congrats, you found the brains behind the murder! Everyone in SQL City hails you as the greatest SQL detective of all time. Time to break out the champagne!
