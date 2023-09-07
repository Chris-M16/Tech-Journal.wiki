## Lab Background
* In this lab we used the following PHP file:
```
<form id="logform" method="post">
<div>Search Term: <input type="text" name="search"><div>
</select>
<div class="full-width"></br>
  <button type="submit">Search</button>
</div>
</form>
<?php
if(isset($_POST['search'])) {
  $searchterm=$_POST['search'];
  echo "<div>";
  echo "<h1>Searchterm:" . $searchterm . "</h1>";
  echo "</div>";

  echo "<pre>";
  passthru("cat /usr/share/wordlists/rockyou.txt | grep " . $searchterm);
  echo "</pre>";
}
?>
```
* We were tasked with trying to run a Linux command and having it output on the webpage. 
* This PHP provides us with a search box that we can input into and it will search rockyou.txt.
### Actual Command Injection
* In order to have a successful command injection it was quite simple. Simply use a semicolon and it will break up the code so that the content after the semicolon is run as a command. 
* An example can be seen in the image below where I searched for my last name and then provide a semicolon and then the command you want to run:

![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/9956184e-5335-4467-93da-45c631987675)
