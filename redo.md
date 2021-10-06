# Commands for Setting up HTTP website and creating a CA
cd /etc/pki/CA
touch index.txt   (CA uses to keep track of certs)
echo 1000 > serial  (used to assign serial #’s to certs)