## Ubuntu

* To standardize the time you need to comment out the rsyslog traditional file format in the /etc/rsyslog.conf file.
* The line goes as follows, '$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat'. Add a '#' to comment the line out.
* Save these changes to the file and restart the rsyslog service.

## Rocky

* To standardize the time you need to comment out the rsyslog traditional file format in the /etc/rsyslog.conf file.
* The line goes as follows, 'module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat") '. Add a '#' to comment the line out.
* Save these changes to the file and restart the rsyslog service.

## Testing

* After these changes have been made you should see that the time slot has changed and contains more information now. 
* The below image shows an example of the default template (the first command and output) and after removing traditional file format you can see the new format in the output (command two output two)
![image](https://user-images.githubusercontent.com/71295173/214110780-2725d2f8-0d6a-4f80-9826-0258988b29f8.png)
