# Some Exam Note Worthy Things about ELBs

HTTP/HTTPS is layer 7 and allows cookies + sticky sessions.  If you need to get your end user's IP address you'll need to use an X-Forwarded Header for that.

TCP uses SSL for encryption which works at level 4.  No sticker session aka cannot bind to a machine behind the LB.  Proxy Protocol can be used to obtain end user's IP.  

## Please note

To have End to End 100% secure connection from end user to EC2 you must have the following

A request sent using 443 to the LB which has a cert and listens on 443 and then the ec2 has a cert that listens and replies on 443 