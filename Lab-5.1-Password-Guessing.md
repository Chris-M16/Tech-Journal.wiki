## CEWL
* CEWL = "The Custom Wordlist Generator"
* This is included with Kali
* CEWL crawls through websites to gather information to create unique word lists
* Example Command below:
```
cewl -d 2 -m 5 -w words.txt https://example.com
```
* -d = The depth of the crawl (1 = the page linked) or in other words how many pages are examined
* -m = minimum length of words 

## rsmangler
* rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags.
* This is important as most peoples passwords have evolved from simple words.
* Command I USED:
```
cat words.txt | rsmangler -m 6 -x 8 --file - > mangled.txt
```
* Hint Given in Lab:
```
rsmangler --file words.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output mangled.txt
```
* -m = minimum length
* -x = maximum length
* mangled.txt = output for words
* NOTE: you do not want your words.txt file to have to many words or it will take a long time and a lot of resources to generate the mangled output.

## Hydra
* Hydra is a tool that allows for brute forcing or password guessing
* We used it for ssh and HTTP in this lab
* Example command for http:
```
hydra -l frodo -P mangled.txt 10.0.5.21 http-get "/admin"
```
* -l = login
* -P = password txt file
* "/admin" = page of the website
* Example command for SSH:
```
hydra -l frodo -P mangled.txt 10.0.5.21 -t 4 ssh
```
* -t 4 is needed so that SSH does not time out and crash the brute force attempt.

## Reflection
* This was a very engaging and fun activity.
* My biggest issue had to do with bruteforcing via SSH.
    * First off these bruteforce attempts could last up to an hour due to the length of the mangled password lists
    * Second, after waiting up to an hour for a scan to finish you may not get a positive password. I did not get a single password back that was correct for any user via SSH.
* For future improvement of my own passwords I should make them even longer and more complex. As of now, my passwords are quite strong.