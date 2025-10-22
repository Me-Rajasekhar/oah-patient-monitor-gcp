## Will upload more detailed instructions soon to this README page

0. create gcp account and project inside GCP console
1. create patient_vitals_simulator.py
2. create .env file
3. enable API for following:
        - pub/sub
        - cloud storage
        - Dataflow
        - BigQuery
4. create pub/sub 'topic' (push) and 'subscription'(pull) 
5. create service account (or use default account) and ssign a role 'pub/sub admin', 'storage admin', 'dataflow admin', 'Editor', 'bigquery admin' to the IAM service principal
6. create 'dataflow\streaming_medallion_pipeline.py' and '.env' file
7. create bucket
8. create dataset, and table in bigquery
9. run commands in "commands.txt" file for installing dependencies etc.


