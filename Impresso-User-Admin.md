Install with pipenv following the readme.
Create a `.test.env` file in the same folder where .env.example is

Test all ini values using the 
`check_system_health` script:

ENV=test pipenv run ./manage.py checksystemhealth
