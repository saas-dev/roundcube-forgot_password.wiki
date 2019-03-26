Welcome to the roundcube-forgot_password wiki!

# How about some instructions to help install this plugin?

I have a CWP Control WebPanel installed on a CentOS7 dedicated server.  
The version I am using now is CWPpro version: 0.9.8.787  
I come with roundcube integrated and installed at /usr/local/cwpsrv/var/services/roundcube  

Here is what I did:

I found https://github.com/saas-dev/roundcube-forgot_password  
so  
1. I logged with root on the dedicated server;
2. wget https://github.com/saas-dev/roundcube-forgot_password/archive/master.zip
3. unzip master.zip  
   {Which created the /root/roundcube-forgot_password-master directory}
4. cp -r roundcube-forgot_password-master  /usr/local/cwpsrv/var/services/roundcube/plugins/forgot_password
5. chown -R cwpsvc:cwpsvc  /usr/local/cwpsrv/var/services/roundcube/plugins/forgot_password

