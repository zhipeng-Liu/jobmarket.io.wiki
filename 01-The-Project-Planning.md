# Content
[Background](#Background)

# Background
The project aims to analyse the current data analysis job market. When i tried to look for a job in the industry. I came up with the following questions.  
**1. About the Industry.**
* what are the differences between industry(companies) when it comes to their tech stack
> e.g. The required skills of a consultant company and a finance company.
* Horizontal and Vertical comparisions
> e.g. same industry different companies. different industries.

**2. About the Skill**
* what kind of skills a graduate need to get his/her job ?
* what are the top ranked skills needed in the industry ?
* how the different skills influence the salary of the position ?

By answering those question, I hope this project will help graduates improve their knowledge about 
the data analyst's role in other industries' needs.


# Problem
1. What should i learn to help me to get a job
2. Do different
 
# Hypothesis
**1. Frequency of occurrence might reflects**
* High > basic skills (for entry level position, for senior level, they assume have it)
* Low > hard skills > good remueration.

**2. There are some common skills needed despite which industry it is**
> e.g. python, SQL, Excel  

**3.the required skills of different industry are influenced by the following factors**
* data (company's P&S)
Company's P&S determine what kind of data they need and will get.  
> e.g. 3V volumn, variety, velocity
* company size will influence 3V  

**4. Tradtional industry vs. Startup**
* the startup are more likely to choose new


# Data
1. What is type of data needed.
2. how to get those data.
3. how to store/access those data.
4. how to visualize the results.

# Methodology
## Working Flow
**1. Get the data from the selected website** 
* Define the columns you want to analyse (how many columns)
* build the scaper

**2. Data cleaning**  
* Extract skills from the job description
* Or might extract the correct skills at the first stage, but it's hard
> Clg : how you know it is skill ? especially the posts from companies are not in the same format/structure.

**3. Data storage**
* maybe only a table
* or a database depends on the situation.

**4. Statistical analysis**
* try to explore the dataset
* try to answer some questions from hypothesis 

**5. Data visualization**
* do i need to build a interactive inferface for the user
* just generate a report
> the format questions lists 

## Tech Stack
*Some thoughts*   
when I try to illustrate the tech stack, there are two ways.

**1. Based on final product**

**2. Based on the building phases**  
2.1 Get data  
This part related to the previous DATA part.

2.2 Store data  
* Do i need data base or not (excel vs. database)
> which is more faster 
> which is easier
> what kind of tools/software are needed to build it

2.3 Process data   
2.4 Visualize data  
  
# Cool to have Functions
* Enter key words will return job position related to the key word 
> e.g. "Python" & "SQL"
* Filter the results based on industry, company's size
> think about how many tables are needed.
* Make it automaticlly update 
> * set a clock on scraper to re-scrapping the target website in a fixed time period.  
> * maintain the table when new records are scapped.  
> * avoid redundancy (previous records)
* Comparision between two companies

# Reference