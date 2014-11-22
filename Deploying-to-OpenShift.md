Welcome to the CycleSafe deploy wiki!

Assuming that you have already setup openshift on your development environment

#### Add Python app 
`rhc app create django python-2.7`

#### change directory
`cd django`

#### add mysql catridge
`rhc cartridge add mysql-5.5 --app django`

#### add phpmyadmin catridge
`rhc cartridge add phpmyadmin-4 --app django`

#### setup django secret key
rhc set-env SECRET_KEY="your key here" -a django



Note:

##### To restart catridge / app
`rhc cartridge restart phpmyadmin-4 -a django`
`rhc cartridge restart mysql-5.5 -a django`
`rhc app restart  -a django`
