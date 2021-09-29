## Securing SSH

To secure SSH we want to take away the permission to login with root.

This is done quite simply. All you need to do is use a text editor (I use VI), and change the line '#PermitRootLogin yes' to 'PermitRootLogin no'. So what you are changing is the yes to a no, and you are removing the # to make it a part of the file (the # makes lines comments, so this change would be overlooked if the # was not removed.)

## How It works

Based on the logs(referring to 'cat /var/log/secure | grep "not met"'), the error encounter when trying to login with root is that the UID is not greater than or equal to 1000. This makes sense as roots UID is 0, and 0 is not greater than 1000. However, If you look at the rest of the UID’s the only ones greater than or equal to 1000 are users on the device. So you will be able to log into the rest of the user accounts.