## Setting/Changing User's Password

* I followed the directions outlined on VYOS's support page, [VYOS Password Change](https://support.vyos.io/en/kb/articles/set-change-the-password-of-a-user)
* Enter configuration mode and run the following, 'set system login user [username] authentication plaintext-password [password]' where [username] is the user's username and [password] is the user's password.
* Once run commit and save. The user's password will be updated.