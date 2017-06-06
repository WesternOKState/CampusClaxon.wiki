# Installation Information

## Requirements
- Python 3.4+
- Python Modules - see [requirements.txt](CampusClaxon/requirements.txt)
- Webserver (Apache/Nginx)
- mySQL

## Instructions
- Install Apache/Nginx, mySQL, Python 3.4+, git in way required by your operating system.
- Install virtual enviromnent (recommended)
> #>virtualenv /path/CampusClaxon
> #>git clone https://github.com/WesternOKState/CampusClaxon.git
- Install Python Requirements to your virtual environment(from program directory):
> #>pip install -r requirements.txt
- Sign up for AWS account and get your AWS Key and and AWS Secret
- create database campusclaxon and assign all privileges to CCUser@localhost, assign password.
> #>grant all on campusclaxon.* to 'CCUser'@'localhost' identified by 'xxxxxxxxxxxxx';

> #>flush privileges;

> #>exit;

- cp /programpath/CampusClaxon/settings-ex.py to /programpath/CampusClaxon/settings.py and edit.
- If using LTI uncomment and complete LTI section
- ./manage.py makemigrations
- ./manage.py migrate
- ./manage.py createsuperuser
- Run server according to OS instructions.
- Click on settings
- Paste AWSKey and AWS Secret into boxes.