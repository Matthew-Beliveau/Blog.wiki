I am using an openstack vm that is running a newer version of CentOs
Using [this](https://www.freeipa.org/page/Web_App_Authentication/Example_setup) as reference
The first thing to do is:

`sudo yum install httpd perl-CGI -y`
retrieve the example application for testing using curl:

`curl -Lo /var/www/app.cgi 'http://fedorapeople.org/cgit/adelton/public_git/CGI-sessions.git/plain/app.cgi?id=start'`

***not finished***