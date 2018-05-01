Steps to Install sword server

1. [Create a Linux virtual machine with the Azure portal](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal)
   * 4 cores, 16 GB RAM, OS: Ubuntu 16.04
   * Open port 80 and 443

2. [Create a new user for the application](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) called _appuser_ and ssh as that user

3. Install [node.js using the ppa](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04#how-to-install-using-a-ppa)
    This is needed for runtime of app

4. [Install Ruby on Rails with rbenv](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-16-04)
   * Installed Ruby 2.5.1 ```rbenv install 2.5.1```
   * Rails 5.2.0

