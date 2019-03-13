## Conversion of template tables to RDF triples happens in different steps, that are described below
## Step1: Configure postgreSQL
After installing and starting the postgreSQL database service, please login to the server using the username and password "postgres", and create a new database called "radiomics"
## Step2: create database schemas from template tables 
In this step we will convert the template tables into databases schemas, loading the table on the postgreSQL database you have just created.
1) For the conversion we will use the python library psycopg2 (http://initd.org/psycopg/), the most popular postgreSQL adapter for Python. Make sure you have installed this library. You can install it via pip (pip install psycopg2) or via Anaconda (conda install -c anaconda psycopg2).
2) Download the SQL Python scripts from here. 
3) Execute the script "createTables_RO.py" with your python environment (so python createTables_RO.py). 
4) This script has now created all the template tables as database schemas in your postgreSQL server. You can check this connecting to your server and find them under the database called "radiomics". However, these table are empty. In the next step, we will fill them in with the corresponding contents from the .csv files
5) Download all the example template tables from this [folder] (https://github.com/albytrav/RadiomicsOntologyIBSI/tree/master/SCRIPTS/INPUT_Tables/PatientTest/Lung-Multidelineation-005_CT(autoAB).CTscan) and save them in your local in a folder. Please do not alter the name or format of the tables. To copy the content of the tables on the corresponding schemas, use the script "processSQL_RO.py" 