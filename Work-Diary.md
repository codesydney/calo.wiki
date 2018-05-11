1. installed MySQL using dmg. <br/>
2. export PATH=${PATH}:/usr/local/mysql/bin. <br/>
3. Go to Settings updated to use legacy password and start the server. <br/>
4. Asked Carlos to export Structure and Data as I do not have access. <br/>
5. Run SET GLOBAL log_bin_trust_function_creators = 1; <br/>
6. Commented sql_mode = NO_AUTO_CREATE_USER <br/>
7. Encountered INSTALLMENT_AMOUNT_PENDING definition issue <br/>

Working in PythonAnywhere <br/>
1. I put the database and the code to PA. <br/>
2. Encountered exceptions around missing components like no module name mysql and sshclient. All resolved by pip installs. <br/>