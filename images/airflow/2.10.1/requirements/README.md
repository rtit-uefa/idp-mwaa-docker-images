# Important Note 1
Local instance should **always be similar to our deployment target** : MWAA 2.10.1.

MWAA Infrastructure maintenance is done by BI tam (reach out to German.ArtigotCortizo@uefa.ch for any questions or issues). 

[./images/airflow/2.10.1/requirements/requirements.txt](/images/airflow/2.10.1/requirements/requirements.txt) is a copy of the requirements for [MWAA Prod 2.10.1](https://eu-central-1.console.aws.amazon.com/mwaa/home?region=eu-central-1#environments/aws-mwaa-prd), located in [s3://uefa-mwaa-source-bucket-prd/requirements/requirements_20250925.txt](https://uefa-mwaa-source-bucket-prd.s3.eu-central-1.amazonaws.com/requirements/requirements_20250925.txt)  

# Important Note 2
IDP Team is still working fully in MWAA 2.10.1.

UEFA have now successfully prepared Airflow version 3.0.6, for both [MWAA Dev](https://eu-central-1.console.aws.amazon.com/mwaa/home?region=eu-central-1#environments/aws-mwaa-uefa-dev) and [MWAA Prod](https://eu-central-1.console.aws.amazon.com/mwaa/home?region=eu-central-1#environments/aws-mwaa-uefa-prd).

We will use the same repository to migrate from 2.10.1 to 3.0.6. 

See the disclaimer in the root README.md that explicits the 2 options we have to do the migration (not decided yet).