## Logging AuthPriv from the client

* In the clients conf file we need to add a line for authpriv.
* In the case of our lab the client's conf file was created in lab 1.1, the path is,'/etc/rsyslog.d/sec350-client.conf'
* In this file there was one line of text, 'user.notice @172.16.50.5'
* Edit this file and go to a new line. Enter the following on that line, 'authpriv.* @172.16.50.5'
* After this restart the rsyslog service.

## Testing

* To make sure it worked fail a login via SSH either by using a username that does not exist or mistyping a password.
* If you do this you should be able to see 'Failed password' or 'Incorrect Username' when you cat the sshd file.