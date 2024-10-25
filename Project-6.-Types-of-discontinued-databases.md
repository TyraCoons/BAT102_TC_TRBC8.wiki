## Research Aim :
Propose a classification of discontinued databases to better understand what happens to
discontinued resources.
## Research questions:
1. How many discontinued databases had a long life-span (more than 10 years), medium life span (10 to 5 years) or short life span (less than 5 years)?

**Hypothesis** : I hypothesize that since the journal has a requirement of a database being up and staying up for at least 5 years, the average lifespan of a database is probably around 6-9 years. 

**Methods** : To find out the average lifespan of a database you could observe the lifespans of various discontinued databases and then calculate the average life span of the databases you observed. 

**Potential visualizations**: Boxplot or histogram

2. What is the most common error messages for databases discontinued more than 10 years ago, more than 5 years ago, or in the past 5 years?

**Hypothesis** : I hypothesize that the most common error message from more than 10 years ago, more than 5 years ago, and in the past 5 years, are all different. This is because the internet is everchanging and so are the error messages. 

**Methods** : The way to do this is to gather databases from more than 10 years ago, more than 5 years ago, and the past 5 years and analyze the different error messages. You can then calculate the average message for each group and see if it varies at all. 

**Potential visualizations**: Column Chart

3. How many discontinued databases were very popular and had a high number of citations
(more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

**Hypothesis** : I hypothesize that there are more discontinued databases with a low citation number and they are less popular because I think that is a big reason why they become discontinued, lack of popularity. 

**Methods** : To find this out we can analyze different discontinued databases, and account for how much citations they had. 

**Potential visualizations**: Piechart or barchart

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- last_accessible_year : Date until which the database was available and archived in the wayback machine
- unavailable_message : Error message displayed when trying to access the database
- total_citations; Total number of citations for the database
- Lifespan: Difference between creation and discontinuation of the database