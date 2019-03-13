## Conversion of template tables to RDF triples happens in different steps, that are described below
## Step1: Configure postgreSQL
After installing and starting the postgreSQL database service, please login to the server using the username and password "postgres", and create a new database called "thunder"
## Step2: create database schemas from template tables 
In this step we will convert the template tables into databases schemas, loading the table on the postgreSQL database you have just created.
For the conversion we will use the python library psycopg2 (http://initd.org/psycopg/), the most popular postgreSQL adapter for Python. Make sure you have installed this library. You can install it via 