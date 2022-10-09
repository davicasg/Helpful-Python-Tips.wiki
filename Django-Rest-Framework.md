## Previous Steps

Create a virtual environment with `virtualenv` python library

`virtualenv virtualenv_name -p python3.x`

Go to virtualenv project and activate

`> cd name_virtualenv/Scripts`

`> activate`

Install DRF with the command:

`(name_virtualenv)> pip install djangorestframework`

## Create a Django Rest Project

Like in Django Framework, you should create apps, like that: 

`django-admin startapp project_name`

Don’t forget to add DRF to `settings.py`:

```
INSTALLED_APPS = (
          ...  
     'rest_framework',
)
```