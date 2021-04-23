# Project Management Reporting Tool



## Project Definition
***
  
### Software intended to extract, process, transform, store and display data, received from Breeze API and TCRS data.

First step - extracting data from Breeze. The Python script is used to connect to Breeze API, process data from JSON to few tables, that can be stored in Excel tables. Parser can be run manually, but as well the infinite, automation or scheduled run can be added. For infinite run: Python Script with infinite cycle can be added, that will run file. In this case data will be updated approximately every hour. For automated run: Should be added button on UI, which will start running the Script. For scheduled run: Python Script should be added, which will check the time and run the Script every mentioned period. As well here should be added solution to extract TCRS data (depends on how it stored, can be used Python code or SQL query directly on front-end).

Second step - storing the data. Tables are stored locally (in Excel tables) and in PostgreSQL database on server. The relational model is implemented for tables (cards, todos, tags, deliverables).Tables can be joined by corresponding IDs and displayed. There are two groups of tables (both in Excel and PostgreSQL) - latest and previous: data from latest extraction and snapshot from previous one, which can be used to monitor progress. The weakest place - uploading data to database. Full re-writing takes about hour and 15 minutes. It can be accelerated by copying latest tables to previous directly in PostgreSQL database. Other way - creating stored procedures to check existing observations and write only new ones (flag should be added to separate data by date).

Third step - displaying data. Local data from Excel tables can be displayed in BI tools like Tableau Public (implemented). Data from database can be displayed both in BI tools and in custom UI tool (should be implemented). Custom UI can use data directly from database. We do not need business logic to create visualization, so we don't need to implement back-end methods, just realize simple SQL joined queries in corresponding buttons (selecting project, or task, or tag etc.). GraphQL and JavaScript or PHP libraries can be used to develop such solution. As well on UI we can have Refresh/Download button to run Python Script from step 1.

***

* [GitHub repository](https://github.com/EBRD-Collaborator/Project-Management-Reporting-Tool)
