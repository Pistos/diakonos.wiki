1. Install [RVM](https://rvm.beginrescueend.com/):

    `bash < <(curl -s https://rvm.beginrescueend.com/install/rvm)`  
    Follow RVM post-install instructions (particularly the "add to .bashrc" stuff).  Open a new shell (as RVM said to do).

2. Install and use Ruby 1.9: 

        rvm install 1.9.2  
        rvm use 1.9.2

3. Fetch and install the latest Diakonos release:

        wget http://diakonos.pist0s.ca/archives/diakonos-0.9.0.tar.bz2   # or whatever version you want
        tar xjf diakonos-0.9.0.tar.bz2
        cd diakonos-0.9.0
        ruby install.rb

To install the absolute latest code, instead of `wget`ing the tarball, clone the git repo:

        git clone git://github.com/Pistos/diakonos.git
        cd diakonos
        ruby install.rb
