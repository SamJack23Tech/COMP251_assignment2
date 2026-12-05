# Assignment 2 - Database Design Process from start to finish using MySQL Workbench
This assignment will meet the following objectives:

**Course Objectives:**
1. Organize data in ways to emphasize relationships 

2. Perform CRUD operations from both relational and NoSQL databases 

**Weekly Objectives:**

1.  Create advanced SQL queries that make use of the JOIN and HAVE clause
 

## Instructions
For this assignment, you will decide on a problem domain and create a database of your choosing.  This assignment will require you to document business rules and generate a database from the business rules




## Requirements
### Deliverable 1 - Introducing Problem Domain and Business Rules that Identify Relationships ( 10 Points)
For this deliverable, you will propose a problem domain and generate business rules that address the problem domain. The business rules you identify will consist of relationships, constraints, and data you will need to collect. Within the readme file for this repository, you will identify each of the entities along with a brief description describing the purpose of the entity and the data the entity will collect, You will also need to identify the relationships between entities and any assumptions or questions someone would have after reading the business description. You will ultimately decide the answer on behalf of the problem domain when you list your assumptions.
When creating the problem domain and ER Diagram, make sure your database contains a **minimum of 4 tables but no more than 9** with at least **one table serving as an associative entity**.

**Deliverable 1 should be documented within the README.md file of your issued repository - Consider drafting in a Word or Google document first and then translating into Markdown language.**

### Deliverable 2 - Creation of MySQL Workbench ER diagram (10 Points)
Using the documentation from Deliverable 1, you will use the business rules to create an ER Diagram within MySQL Workbench. When accomplishing this deliverable, make sure to adhere to the following items below.
1. Make sure all of the relationships are properly structured using bi-directional statements 
2. Make sure column names are marked as null vs. not null.
3. Make sure entities that are considered weak properly cascade when a record from the strong entity is deleted.


### Deliverable 3 - Database querying (10 Points)
For this Deliverable, you will insert data and query your database. You will need to demonstrate your ability to query from each table in your database. Create a file called **assignment2.sql** and add the following queries into the file.  You will need to take a screenshot of the rendered output for each command and place a screenshot of your output beneath each of the queries you identify.  Make sure to place a SQL comment above each command identifying the query.  Whether you create the database schema using the database modeling tool in MySQL workbench or by some other means, you will need to provide the commands used to create the database and related tables.  the images of your repository can be uploaded to the repository and referenced in your README.md file by using this Markdown syntax ```![alt text](URL_TO IMAGE_IN_REPOSITORY)```   In order to make changes to the data, you may need to change the SQL Editor settings.  You can do this by navigating to EDIT -> SQL Editor -> and unchecking Safe Updates.  It is advised to restart MySQL Workbench after changing this setting.

#### Listed below is a list of requirements for this deliverable
1. Each table should consist of 5 or more records.  Make sure to include the insert queries in your assignment2.sql file
2. Three different SELECT statements that query each table in your database.  
3. Demonstrate your ability to perform a JOIN statement
 

## Submission Guidelines

For this assignment, you will submit 2 items to the repository that has been assigned to you.  The two items that you will need to submit are listed below: 
1. The README.MD file that includes screenshots of the result grid window for each SQL query
   1. Include the image beneath each query.
   2. The **assignment2.sql** file.  The assignment2.sql file should be 
      uploaded to your repository

Once you have completed both items above, you will need to submit the link to your repository for assignment 2 prior to the due date and time listed.  Make sure you receive an email confirmation notifying you that the assignment has been submitted.

### Rubric
| Criteria           | Description                             | Points |
| -------------------| --------------------------------------- | ------ |
| `**PLO Component**: Organize data in ways to emphasize relationships` <br> Deliverable 1 - Introducing Problem Domain and Business Rules that identify Relationships    | Brief description of problem domain/database prompt.  What database are you creating and what purpose will it server (4pts) <br> Documentation of Business Rules that include: Entity description with possible attributes, Relationship amongst entities, anwsered assumptions that address the cardinality, and questions someone would have after reading the problem domain. (6pt)  |   10   |
| `**PLO Component**: Elicit Information from a database that allows data to be visualized` <br> Deliverable 2 - Creating MySQL Workbench ER diagram | All Entities identified in deliverable 1 are visually represented in Workbench ER diagram. * A minimum of 4 entities with at least 1 being an associative entity. (6pts) <br> Relationship strength is indicated by solid or dotted line (2pt) <br> Each column name indicates null vs not null (2pts)   |   10   |
| `**PLO Component**: Elicit Information from a database that allows data to be mined` <br> Deliverable 3 - Database Querying     |  Each table has 5 or more records (2pt)  <br> Three distinct queries for each table using the ```SELECT``` statement  (4pts) <br> Demonstration to perform a JOIN statement (2pts) <br> README.md file provides the SQL command and screenshot of output of each query.  (1pt)   |  10  |
|           |        |**Total Points:   30**   |

## Lab Resources
- [W3 Schools SQL tutorial](https://www.w3schools.com/sql/)
- [Make a ReadMe file Web-based Editor](https://www.makeareadme.com/)

***DELIVERABLE1***

The purpose of this database is to organize and manage a personal sneaker collection. The database allows users to keep track of different shoe brands, names, sizes, types, and purposes. It also allows users to associate a single shoe with multiple purposes without duplicating shoe records.
***# ASSUMPTIONS***

A ***BRAND*** can have <ins>zero or more<\ins>   ***SHOES***

A ***SHOE*** must <ins>have one<\ins> ***BRAND***

Each ***SHOEPURPOSE*** must be associated with <ins>exactly one<\ins>  ***SHOE***

A ***SHOE*** can have <ins>one or more<\ins> ***SHOEPURPOSES***.

A ***PURPOSE*** can have <ins>zero or more<\ins>  ****SHOEPURPOSE**** records. 

Each ***SHOEPURPOSE *** <ins>has exactly one<\ins> ***PURPOSE***.

***# Entity and Attribute Description***

***#BRAND***

The Brand entity stores information about different shoe brands. For example, Nike, Puma, Jordan.

Attribute Description:

Brand ID: A unique identifier for each shoe brand

Brand Name: The name of the shoe brand. 

***# SHOE***

ShoeID: A unique identifier for each shoe. 

The shoe entity will store the shoe type, size, and name.

ShoeName: The name of the shoe, for example, Jordan5s, Jordan3, Stacey Adams, Cole Hann, etc.

Shoesize: The size of each shoe

ShoeType: The style of the shoe, for example, boot (B), dress shoe (DS), gym shoe(GS), lifestyle shoe (LS)

BrandID: A foreign key that identifies the brand associated with shoes. 


***# PURPOSE***

Change your entity description because the purpose represents how the shoe is used, not necessarily what it was designed for.

PurposeID: A unique identifier for each purpose.

PurposeName: The name of the use, for example, social, work, workout, hiking, etc

***# SHOEPURPOSE***

The purpose of the shoe purpose entity is to bridge the Gap between shoe and purpose.



ShoeID: A foreign key that ID identifies the shoe.

PurposeID: A foreign key that identifies the purpose.


***DELIVERABLE2***


<img width="905" height="751" alt="image" src="https://github.com/user-attachments/assets/67c357e3-5327-47a7-9b23-ed345dbf7d57" />

<img width="1281" height="490" alt="image" src="https://github.com/user-attachments/assets/098ffc53-6acd-4251-af20-ce3996e16232" />

<img width="1289" height="493" alt="image" src="https://github.com/user-attachments/assets/4e0740a6-f0e5-4ded-bf9b-f544ca94b9b3" />


QUIERIES 
1.All Information
   <img width="975" height="419" alt="image" src="https://github.com/user-attachments/assets/9b712813-976e-4f05-b83b-7f135ae7c090" />

<img width="641" height="645" alt="image" src="https://github.com/user-attachments/assets/d23691bc-23b3-436e-adfd-1c986d600d57" />

2. Correct the brand name 
THEN: Changing all Jordans from Nike to Jordan
 <img width="975" height="272" alt="image" src="https://github.com/user-attachments/assets/a2e831fd-2959-46ab-854b-941726297f7d" />


NOW
 <img width="877" height="331" alt="image" src="https://github.com/user-attachments/assets/118db283-7fbd-4f90-8c93-c355b85ef40c" />


THEN: DRESS SHOES TO COLE HAAN
 
<img width="975" height="214" alt="image" src="https://github.com/user-attachments/assets/38d531e6-ff9d-44ca-919f-cddc033d2e18" />

NOW
 
<img width="964" height="253" alt="image" src="https://github.com/user-attachments/assets/02dea9e6-4d55-4a85-bded-4a4b4d74940f" />

3.All 12’s and 13’s
12s
 <img width="920" height="392" alt="image" src="https://github.com/user-attachments/assets/8dc6e256-1128-46a9-acff-68637e6324b0" />


13s
 <img width="924" height="378" alt="image" src="https://github.com/user-attachments/assets/83b363a1-7fd8-45cb-b8f7-6d219e9744fe" />


4. All basketball (BS) shoes 
 <img width="889" height="342" alt="image" src="https://github.com/user-attachments/assets/63fbd518-d05b-4523-802e-25970d37a882" />


5. Sort/ OrderBy ShoeID
 <img width="716" height="641" alt="image" src="https://github.com/user-attachments/assets/322d6794-57af-4777-99f9-531e02a13475" />


6 Timberlands

 <img width="444" height="245" alt="image" src="https://github.com/user-attachments/assets/1a9f14c7-98b1-4709-86ef-8e60ed7ac0c3" />


7. All BrandIDs of 4 ascending by ShoeID
 <img width="934" height="244" alt="image" src="https://github.com/user-attachments/assets/f315e069-633f-4461-a449-84e612d48500" />


8. All Jordan brand shoes
 <img width="605" height="428" alt="image" src="https://github.com/user-attachments/assets/7bdf94c6-6544-45b4-a832-c3810a1082e9" />

9. Average Brand ID
 <img width="280" height="186" alt="image" src="https://github.com/user-attachments/assets/92e55c8f-b7d2-485f-827c-47ec25256d24" />

10. ASC Brand Name
 
<img width="398" height="267" alt="image" src="https://github.com/user-attachments/assets/8f28cb93-9ae5-4ff7-8522-04e5e740fde2" />


11. Purpose_PurposeID of 2

<img width="819" height="383" alt="image" src="https://github.com/user-attachments/assets/900a5962-4109-4dab-a9f1-88a2d6a508b1" />



