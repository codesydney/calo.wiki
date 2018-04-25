1. I installed MySQL and Workbench on mac. <br/>
2. /usr/local/mysql/bin/mysql -u root -p(or /usr/local/mysql/bin/mysql -h localhost -P 3306 -u root -p) to login to mysql. <br/>
3. reinstalled MySQL using brew (brew install mysql). <br/>
4. to stop/start: brew services start mysql/brew services stop mysql. <br/>
5. to check any running mysql instance 'sudo lsof -i tcp:3306'. <br/>