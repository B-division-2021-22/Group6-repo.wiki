# 1.Problem Definition
##  Need statement:
Home automation industry,is in need of automated cleaning machine which requires no human intervention and can sense the dirt accumulation (clean only when required).


## 1.1 Question and Answer
|Table 1: Questions and Answers|
|------------------------------------------------------------------------------------|

|*Sl.no|Questions|Answers|Objective/Function/Constraint*|
|-----|---------|-------|----------------------------|
|1.|Which type of machine do you want?|floor cleaning machine.|Objective|
|2.|Should the machine be automatic or manual?|The machine should be semiautomatic|Objective|
|3.|Machine should be fixed or portable?|The machine should be portable|Objective|
|4.|Should the machine be user-friendly?|Yes|Objective|
|5.|What kind of material can be used?|Acryllic  |Objective|
|6.|What is the cost of the machine?|within 3000Rs|Constraint|
|7.|How many hours machine should work?|4 hours|Constraint|
|8.|What is the size of the machine?|70 cm|Constraint|
|9.|How much area machine should cover in its first charge?|30sq feet| Constraint|
|10.|Is machine should detect the any obstacles?|yes| Function|
|11.|What other features are expected?|It should give indication to user after the completion of work|Function|

## 1.2 BASIC SURVEY AND REQUIREMENTS
|Table 2: Obesrvation from a literature survey|
|---------------------------------------------------------------------------------|

|*Sl.no|Oservation from Surveys|Requirements*|
|------|------------------------------|----------------------|
|1.|Base sheet of the machine |Acryllic|
|2.|Power backup|The machine should work for at least for 4 hour|
|3.|Do you require any signals/sound, to know that machine has completed its work?|Bluetooth|
|4.|Cost|within 3000Rs|

## 1.3 IDENTIFYING CLIENT'S OBJECTIVES

|Sl.no|Objectives|
|-----|----------|
|1|Machine should be semi-automatic|
|2|machine should be portable|
|3|Machine should be light weight|
|4|Machine should be user-friendly|

## Problem Definition Version 1.3.1:-
Design a semi-automatic floor cleaning machine which is able to do accurate and hygienic floor cleaning process,It should be light weight and user friendly.

## 1.4 Identify Constraints

|Sl.no|Constraints|
|-----|-----------|
|1|The machine should be less weighted|
|2|Cost of the machine should be within 3000RS|
|3|Size of the machine is 70cm|
|4|The machine should work for 4hrs|
|5|Colour of the machine is black colour|
|6|Machine should covers the area of 30sq feet in its first charge|

 ## Problem definition version 1.4.1

Design a semi-automatic floor cleaning machine,which is able to do accurate and hygienic floor cleaning process,it should be portable and user friendly. Machine must not exceed the size of 70 cm and the machine should be able to clean area of 30sq feet and give power backup upto 4hrs,within the budget of 3000Rs.




## 1.5 Establish Functions

|Sl.no|Functions| 
|-----|---------|
|1|Detect obstacles|
|2|Machine should indicates after completion of process|
|3|Machine should collects the dust and store it|

## Problem Definition Version 1.5.1:-
Design a semi-automatic floor cleaning machine,which is able to do accurate and hygienic floor cleaning process, which is able to detect and clean the dust,it should be light weight and user friendly. It should not exceed the cost 3000Rs,it should be able to move in a path and clean the area of 30sq feet and it should work upto 4hours.The device will give indication after completion of work.

## 2.Conceptual Design and Product Architecture

# 2.1 Establishing Functions
   
### Table 1:List of all identified functions
|SI.no|Functions|
|-----|---------|
|1|Machine movement|
|2|sweeping of the floor|
|3|dust storage|
|4|release of dust|
|5|stop the machine|
|6|indication of process completion|



##  2.2 Function tree


![Screenshot_20220605-151154_Office (1)](https://user-images.githubusercontent.com/105428085/172044675-fd4e2e45-9076-45d1-ad09-43b239ae5872.jpg)



## 2.3 Functional clustering
![image](https://user-images.githubusercontent.com/105428085/173411900-c49be392-622e-48f5-bae8-bd22bb18e3a0.png)


## 2.4 Sub Systems Identified
### 1.Movement
### 2.Cleaning
### 3.Storing unit
### 4.Indicator

## 2.5 Establishing Means-Morphological Chart
| |subfunctions|Means-1|Means-2|
|-|------------|-------|-------|
|1|MOVEMENT|WHEELS![image](https://user-images.githubusercontent.com/105428085/172207010-07913894-c639-4806-910c-f7b743646089.png)|CONVEYOR![image](https://user-images.githubusercontent.com/105428085/172208090-afd9b170-0b3e-4dce-9838-0ede44735f41.png)|
|2|BROOM|CIRCULAR![image](https://user-images.githubusercontent.com/105428085/172208853-aff31f05-7561-4f5e-9672-5a713c496482.png)|CYLINDRICAL![image](https://user-images.githubusercontent.com/105428085/172209261-920499d2-ce3d-4ac2-b6ff-13bd99efe165.png)|
|3|MOTOR|DC MOTOR ![image](https://user-images.githubusercontent.com/105428085/172209644-a41efe79-8c6f-49fc-bfa8-e4f617928d1a.png)|SERVO MOTOR![image](https://user-images.githubusercontent.com/105428085/172210212-471800a1-d323-4478-ad9d-af8ae4be8b15.png)|
|4|BASE SHEET|WOODSHEET![image](https://user-images.githubusercontent.com/105428085/172211090-caaf6135-190b-45d9-83f4-6cc7de31e474.png)|STEEL SHEET![image](https://user-images.githubusercontent.com/105428085/172210789-7b99e0bf-9e03-4a6b-98de-c3ca3b7c6b9e.png)|
|5|ENERGY PROVIDER|BATTERY![image](https://user-images.githubusercontent.com/105428085/172211392-dd5c0465-ea78-4cbf-9130-d0413ad26f65.png)|PLUG IN WALL![image](https://user-images.githubusercontent.com/105428085/172211568-602a3735-f9c2-41ee-9086-ad9891d151ef.png)|
|6|INDICATION|LED![image](https://user-images.githubusercontent.com/105428085/172212091-52de0950-16ed-4ef9-aa23-db30d67526eb.png)|BUZEER![image](https://user-images.githubusercontent.com/105428085/172212465-09ee4ca9-a346-4795-b768-73650be55821.png)|
## 2.6 Concept Generation
## 2.6.1
![WhatsApp Image 2022-06-06 at 10 18 19 PM](https://user-images.githubusercontent.com/105428306/172207454-0c11eeae-7fce-4102-9e44-43cad592abf4.jpeg)
## 2.6.2
![WhatsApp Image 2022-06-05 at 9 11 14 PM (1)](https://user-images.githubusercontent.com/105428306/172058847-17a2d820-b93a-4d6c-bcaf-eee60ca062b4.jpeg)
## 2.6.3
![WhatsApp Image 2022-06-06 at 10 18 19 PM (1)](https://user-images.githubusercontent.com/105428306/172207512-c898c84a-eed3-4d30-9991-e0a584b9977a.jpeg)




## 3.1:ASIGNS WEIGHTS TO THE OBJECTIVES                                                                                                                                                    
|OBJECTIVES|WEIGHTS|                                                                                                                                                                                                                                                       
|----------|-------|                                                                                                                                      
|SAFETY|9|
|EASE OF USE|8|
|PORTABILTY|6|
|USE OF STANDARD PARTS|5|
|COST|7|


## 3.2:PUGH CHART 
|DESIGN OBJECTIVES|WEIGHTS|DESIGN1|DESIGN2|DESIGN3|
|-----------------|-------|-------|-------|-------|
|SAFETY|9|+|++|DATUM|
|EASE OF USE|8|-|+|DATUM|
|PORTABILITY|6|-|+|DATUM|
|USE OF STANDARD PARTS|5|-|--|DATUM|
|COST|7|+|+|DATUM|
|SCORE(+)||16|39||
|SCORE(-)||-19|-10||
|TOTAL||-3|29||


## 3.3:JUSTIFICATION FOR THE SCORE GIVEN
|DESIGN NO|OBJECTIVES|SCORE ALLOCATED|JUSTIFICATION FOR THE SCORE|
|---------|----------|---------------|---------------------------|
|1|SAFETY|+|IT IS NOT SAFER DUE TO ITS ARMS|
||EASE OF USE|-|HANDLING IS TOUGH|
||PORTABILITY|-|HEAVY|
||USE OF STANDARD PARTS|-|STANDARD PARTS ARE REQUIRED|
||COST|+|COST EFFICIENT|
|2|SAFETY|++|IT IS SAFER BECAUSE CONSTRUCTION OF THE MACHINE|
||EASE OF USE|+|SIMPLE TO OPERATE
||PORTABILITY|+|LIGHT IN WEIGHT|
||USE OF STANDARD PARTS|--|MORE STANDARD PARTS ARE NOT USED|
||COST|+|COST EFFICIENT|
|3|SAFETY|0|IT IS NOT SAFE THAN DESIGN 1 AND 2|
||EASE OF USE|0|NOT MUCH EASY TO USE
||PORTABILITY|0|IT IS NOT EASY  TO TRANSPORT|
||USE OF STANDARD PARTS|0|STANDARD PARTS ARE USED
||COST|0|COSTS MORE|

## Final Design

![WhatsApp Image 2022-06-05 at 9 11 14 PM (1)](https://user-images.githubusercontent.com/105428306/172058847-17a2d820-b93a-4d6c-bcaf-eee60ca062b4.jpeg)
















