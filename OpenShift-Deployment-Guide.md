# Welcome to the CycleSafe OpenShift wiki!

### To edit the existing cyclesafe app, follow these instructions:   
**NOTE: You may not be able to test this version locally because some local files are missing (like local_settings.py). Have a separate working local copy.**  

1. Set up openshift in your development environment. https://developers.openshift.com/en/getting-started-overview.html  

1. Log in to OpenShift and clone the django repo locally.  

1. Make your changes or copy your changed files into the openshift django repo.  

1. Push the changes with the following:  
 ```git add .```  
 ```git commit -m "add your message text here"```  
 ```git push```  

1. a. After logging into Openshift. Go to applications --> Django and copy the Remote Access command at the bottom right. Paste that into your command line.  
OR   
b. Follow the instructions here: https://developers.openshift.com/en/managing-remote-connection.html#connecting-to-your-application

1. After SSH, `cd app-root/repo`  

1. `python manage.py collectstatic`

1. Exit SSH with `exit`  

1. Restart the cartridges and app (NOTE: Restarting the cartridges may not be needed but they're included here)
`rhc cartridge restart phpmyadmin-4 -a django`  
`rhc cartridge restart mysql-5.5 -a django`  
`rhc app restart  -a django`  


### To setup a new app, follow these instructions:   
Assuming that you have already setup openshift on your development environment
#### Add Python app 
`rhc app create django python-2.7`

#### add mysql catridge
`rhc cartridge add mysql-5.5 --app django`

#### add phpmyadmin catridge
`rhc cartridge add phpmyadmin-4 --app django`

#### setup django secret key
`rhc set-env SECRET_KEY="your key here" -a django`


#### change app directory
`cd django`

and download your code to this directory

#### download your code to this folder 
##### add/edit setup.py file
This file is executed when ever you push code to openshift

```python
import os
from setuptools import setup, find_packages
 
PROJECT_ROOT = os.path.dirname(os.path.abspath(__file__))
 
setup(name='cyclesafe',
    version='1.0',
    author='chakri',
    author_email='9chakri@gmail.com',
    url='https://yoururl',
    packages=find_packages(),
    include_package_data=True,
    description='description',
    install_requires=open('%s/requirements.txt' % os.environ.get('OPENSHIFT_REPO_DIR', PROJECT_ROOT)).readlines(),
)
```

##### Change settings.py to match openshift environment
`env_var = os.environ['OPENSHIFT_ENV_VAR']`

#####  To view openshift env variable use following commands
###### Get ssh urlecho  ${OPENSHIFT_APP_NAME}

`rhc apps`   
This will show openshift ssh URL
###### Login
`ssh yousshida@cyclesafe.rhcloud.com`
###### echo varaible values
`echo $OPENSHIFT_MYSQL_DB_PORT`
`echo $OPENSHIFT_MYSQL_DB_HOST`
`echo  ${OPENSHIFT_DATA_DIR}`
`echo  ${OPENSHIFT_PYTHON_IP}`
`echo  ${OPENSHIFT_PYTHON_HOST}`

###### To load static files
`python manage.py collectstatic` 

###### goto repo
` cd app-root/repo`

###### To run app using manage.py  (Make sure you stop app first so that port will be free

`python  manage.py runserver ${OPENSHIFT_PYTHON_IP}:${OPENSHIFT_PYTHON_PORT} --settings=cyclesafe.settings`


###### To sync database  (from repo folder)
`pythomanage.py syncdb --noinput`

Note:

##### To restart catridge / app

`rhc cartridge restart phpmyadmin-4 -a django`

`rhc cartridge restart mysql-5.5 -a django`

`rhc app restart  -a django`