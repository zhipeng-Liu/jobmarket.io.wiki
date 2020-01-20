# Content

## About Chanings
Today (20 Jan), when I participate the MS Reactor's workshop, I shared my idea with the Lecturer Ron and another student named James. They shared some experience to me.
- Find a existing frequency dictionary (including those words). And then use regex index.
- Using Azure's Custom entity extraction with text analytics / Text Analytics API
- Train the model to detect the Skills from a description. (Build my own  text corpus)
- James also reminds me don't forget the business side of the project. (The time invest vs. the results)
>  commercial acumen
- Start from the small step.

So based on the reason above, I decided to doing following works:  

_Stage 1_  
- Get the company's information , since those information have fixed format. 
By understand those, users could get a basic idea about which companies are looking for the data analyst.
- Store the information into a csv/database. Those information won't change frequently.  

_Stage 2_
- Find existing text corpus related to data-science, data analysis, machine learning.
> Don't forget each words/phrase has a unique id. (Key-value)
