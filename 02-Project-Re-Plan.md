# Content

## Always thinking
1. what is the value in your project
> what if i try to analyse a company's development scale and speed by analyse their advertisements for employees.
> Questions: what other factors could be used to achieve this goal that much precise and cost-efficient. Some the job advertisement is the final method for company to seek for employee ? 

## About Chanings
Today (20 Jan), when I participate the MS Reactor's workshop, I shared my idea with the Lecturer Ron and another student named James. They shared some experience to me.
- Find a existing frequency dictionary (including those words). And then use regex index.
- Using Azure's Custom entity extraction with text analytics / Text Analytics API
- Train the model to detect the Skills from a description. (Build my own  text corpus)
- James also reminds me don't forget the business side of the project. (The time invest vs. the results)
>  commercial acumen
- Start from the small step.
- When you come up with a new idea/function about a company's products, think first, why this function doesn't been added on the product.
> the structured data(could be used as filters for users) about the company's basic information is provided.
> but the unstructured text which includes many possible results

So based on the reason above, I decided to doing following works:  

_Stage 1_  
- Get the company's information , since those information have fixed format. 
By understand those, users could get a basic idea about which companies are looking for the data analyst.
- Store the information into a csv/database. Those information won't change frequently.  

_Stage 2_
- Find existing text corpus related to data-science, data analysis, machine learning.
> Don't forget each words/phrase has a unique id. (Key-value)
