## Absolute Beginner’s Guide to BONNIE Development on a Mac

### Setting up Your BONNIE Environment

1. Download and install xcode and xcode developer tools – without them, nothing works
  * Install xcode from the Mac App Store: https://itunes.apple.com/us/app/xcode/id497799835?mt=12
  * `xcode-select --install`
  * `[sudo] xcodebuild -license accept`

2. If needed, setup http_proxies in your bash profile (~/.profile)
  * `export http_proxy="[proxy]"`
  * `export https_proxy="[proxy]"`
  * `export HTTP_PROXY="[proxy]"`
  * `export HTTPS_PROXY="[proxy]"`
  * `export no_proxy="localhost,127.0.0.1"`
  * `export NO_PROXY="localhost,127.0.0.1"`

3. Install homebrew: http://brew.sh/
  * `brew link openssl --force`

4. Install mongodb using homebrew
  * `brew install mongodb@3.4`
  or
  * `brew install mongo` (note there might be problems with mongo 3.5 and higher)


5. If mongodb 3.4.4 or newer is installed. Configure mongodb to allow more depth in BSON documents.
  * Add the following to `/usr/local/etc/mongod.conf`
```
setParameter:
  maxBSONDepth: 500
```

6. Follow instructions for starting mongo db on launch and immediately. Should look something like:
  * For starting on reboot: `ln -sfv /usr/local/opt/mongodb/*.plist ~/Library/LaunchAgents/`
  * For starting immediately: `launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist`
  * Note that you may also have the option to use `brew services mongodb start`

7. Install gpg: https://gpgtools.org

8. Install RVM: https://rvm.io/
  * Make sure you install so ruby is included: `\curl -sSL https://get.rvm.io | bash -s stable --ruby`
  * Then install our latest ruby 2.4.5:
```
rvm install 2.4.5
rvm use 2.4.5
rvm --default 2.4.5
```
  * If installation is failing due to an error message similar to "bash: /root/.rvm/scripts/rvm: No such file or directory" try following the top solution in this [Stack Overflow page](https://stackoverflow.com/questions/22747258/install-rvm-bash-root-rvm-scripts-rvm-no-such-file-or-directory).  

9. Restart terminal

10. (Optional) install git bash-completion tools
  * `brew install git bash-completion`
  * Add the following to ~/.bash_profile
  ```(bash)
    if [ -f `brew --prefix`/etc/bash_completion ]; then
        . `brew --prefix`/etc/bash_completion
    fi
  ```

11. Install bonnie  
  * `mkdir git`
  * `cd git`
  * `git clone https://github.com/projecttacoma/bonnie.git`
  * `cd bonnie`
  * `gem install eventmachine -v '1.0.7'`
  * `bundle install`
  * (If this doesn’t work, do `gem install bundler`)
  * (Also sometimes `gem install eventmachine –v '1.0.7' -- --with-cppflags=-I/usr/local/opt/openssl/include`)

12. Set up the bonnie_development database
  * `bundle exec rake db:setup`
  * (If this doesn't work, run mongo and try again)

13. Make a temp directory in ~/git/bonnie
  * `mkdir tmp`

14. Turn on the BONNIE demo database
  * `bundle exec rake bonnie:db:reset DEMO=true`

15. Open the mongo shell and switch to the bonnie_development database: 
  * `mongo`
  * `show dbs` 
  * Should get back: 
  ```
       bonnie_development  0.078GB
       local               0.078GB
  ```
  * If you don’t see this result, try in various orders starting the mongo db and calling the `bundle exec rake` commands
  * `use bonnie_development`

16. Open the rails shell:
  * `bundle exec rails console`
  * `User.last` 
  * Should not be `nil`.
  * If you get nil, try in various orders starting the mongo db and calling the bundle exec rake commands

17. Start the web server:
  * `bundle exec rails server`
  * BONNIE should be available at `http://localhost:3000`

18. Log in
  * The package comes with one user account:
    * User: bonnie@example.com
    * Pass: b0nn13
  * To make any user an admin, open the rails console (bundle exec rails console) and use the following:
    * `User.first.update_attributes approved: true, admin: true`
    * Replace User.first with any user you would like to make admin, e.g. User.where(email:/\w/).first
    * NOTE that bonnie@example.com will be set up as an admin by default.

### Set up the rest of your Coding Environment
1. Pull down a few more dependencies

  ```(bash)
  cd ~/git
  git clone https://github.com/cqframework/cql-execution
  git clone https://github.com/projecttacoma/cqm-models
  git clone https://github.com/projecttacoma/cqm-execution
  git clone https://github.com/projecttacoma/cqm-execution-service
  git clone https://github.com/projecttacoma/cqm-parsers
  git clone https://github.com/projecttacoma/cqm-reports
  ```

### Troubleshooting and Debugging in BONNIE

1. If working with local copies of libraries
  * In /Gemfile, set up BONNIE to pull hqmf2js and health-data-standards from your local environment rather than git
    * Comment out:
    ```
    gem 'cqm-models', :git => 'https://github.com/projecttacoma/cqm-models.git', :branch => 'master'
    ```

    * Uncomment:

    ```
    # gem 'cqm-models', :path => '../cqm-models'
    ```
  * In package.json,
    * replace
    ```
        "cqm-execution": "https://github.com/projecttacoma/cqm-execution#2019-standards-update"
    ```
    * with 
    ```
        "cqm-execution": "../cqm-execution"
    ```
  * Then re-run `bundle install` (which also calls `yarn install`)

2. Helpful web browser console commands
  * `bonnie.mainView.getView().model.attributes` – this gets the attributes of the model of the current view, which should be super helpful for discovering data inconsistencies
  * In the chrome developer console (option + command + I)
  * Sources tab > assets has all of the rendered items for this page (helpful to figure out how everything fits together)
  * Using the Development db is great, because stuff is not minified like it is for the production db

### git/GitHub Basics
* Get the original repository
  * `git clone %%github address%%`
* Check out a new branch (mostly for creating bugfixes or new features)
  * `git checkout -b %%some new branch name%%` 
* Check out an existing branch
  * `git checkout %%some existing branch name%%` 
* Figure out the status of your local repository
  * `git status`
* Commit a change to your local repo
  * `git commit -a –m “%%some commit message%%”` 
* Push the change to github
  * `git push origin %%some existing branch name%%` 
* Go back to master
  * `git checkout master`