Ref: https://jbrowse.org/docs/installation.html

```bash
sudo apt install build-essential zlib1g-dev
curl -L -O https://github.com/GMOD/jbrowse/releases/download/1.16.6-release/JBrowse-1.16.6.zip
unzip JBrowse-1.16.6.zip
sudo mv JBrowse-1.16.6 /var/www/html/jbrowse
cd /var/www/html
sudo chown `whoami` jbrowse
cd jbrowse
./setup.sh
```