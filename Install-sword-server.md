Steps to Install sword server

1. [Create a Linux virtual machine with the Azure portal](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal)
   * 4 cores, 16 GB RAM, OS: Ubuntu 16.04
   * Open port 80 and 443

2. [Create a new user for the application](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) called _appuser_ and ssh as that user

3. Install [node.js using the ppa](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04#how-to-install-using-a-ppa)
    This is needed for runtime of app

4. [Install Ruby on Rails with rbenv](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-16-04)
   * Installed Ruby 2.5.1 ```rbenv install 2.5.1```
   * Rails 5.0.1 (willow sword pinned to this of rails)
    ```gem install rails -v 5.0.1```

5. Install sqlite3 and redis
    ```
    sudo apt-get install sqlite3 libsqlite3-dev
    sudo apt-get install redis-server && sudo systemctl enable redis-server.service
    ```

6. Create new rails app
    ```
    rails _5.0.1_ new sword_server
    ```

7. Add the gem willow_sword to the Gemfile and bundle install
    ```
    cd sword_server/
    vim Gemfile
    # Add the gem to the file
    gem 'willow_sword', git: 'https://github.com/CottageLabs/willow_sword.git'
    # save and exit
    ```
    Install the gem
    ```
    bundle install
    ```
8. Initialize git repo, add remote origin and commit
   ```
    cd sword_server/
    git init
    git add .
    git status
    git commit -m "first commit"
    git remote add origin git@github.com:anusharanganathan/sword_server.git
    git push -u origin master
    ```

