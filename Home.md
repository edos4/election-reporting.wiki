## Environment setup
---
* On REMOTE,  

Install dependencies  
```
$sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev
```  

Install git
```
$sudo apt-get install software-properties-common  
$sudo add-apt-repository ppa:git-core/ppa  
$sudo apt-get update  
$sudo apt-get install git  
  
$git --version
```  

Install rbenv
```
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv  
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc  
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc  
  
  **reboot server PC so changes can take effect**  
  
$ type rbenv  
  **should return something like "rbenv is a function"**
```  

Install ruby-build for "rbenv install"
```
$git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```  

Install ruby
```
$ rbenv install 2.1.2  
$ rbenv global 2.1.2  
$ rbenv rehash  
$ rbenv -v  
$ echo "gem: --no-ri --no-rdoc" > ~/.gemrc
``` Install rails
```
$ gem install rails  
$ rbenv rehash  
$ rails -v
``` 

Install bundler
```
$ gem install bundler --no-ri --no-rdoc
$ rbenv rehash
``` 

Install postgresql
```
$ sudo sh -c "echo 'deb http://apt.postgresql.org/pub/repos/apt/ precise-pgdg main' > /etc/apt/sources.list.d/pgdg.list"  
$ wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -  
$ sudo apt-get update  
$ sudo apt-get install postgresql-common  
$ sudo apt-get install postgresql-9.3 libpq-dev  
$ sudo apt-get install postgresql-contrib-9.3
``` 

Create postgresql username and password. (here, username = "postgres", password = "election")  
```
$ sudo -u postgres createuser postgres -s
$ sudo -u postgres psql

  **postgres will load a console,  
\password postgres  
  **password will be prompted here,  
\q
``` 