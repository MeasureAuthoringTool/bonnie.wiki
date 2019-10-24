**Prerequisite**: You have completed [Mac installation Instructions](https://github.com/projecttacoma/bonnie/wiki/Mac-Installation-Instructions)
and IntelliJ Idea ultimate edition installed

### Install Ruby plugin from marketplace
* Go to plugins dialog: From the Menu- `IntelliJ IDEA->Preferences->Plugins` (or use shortcut `⌘,`)
* Type `ruby by jetbrains` in pugin's searchbox
* Click on Install button(if it is already installed, it will show `Installed` button grayed out)  
* Once the installation is complete, click on okay and restart the IntelliJ IDEA
* For more informations follow [official guide by IntelliJ](https://www.jetbrains.com/help/idea/ruby-plugin.html)

### Open project in IntelliJ
* From menu `File-> Open-> select your project`

### Configure project SDK & Rails framework 
* `File-> Project Structure-> Project (or use short key ⌘;)` select ruby-2.4.5 from Project SDK dropdown(or create new one and your ruby if not present in dropdown). 
* Provide path to **Project compiler output** e.g. PATH_TO_BONNIE_PROJECT/bonnie/out
* Click on **Apply** and then **OK** buttons from right bottom corner of window 
* Make sure that you have `frameworks detection` enabled by default: `File-> Project Structure-> Facets-> Detection` Check **Enable framework detection** checkbox 
* Click on _**Event log**_ from bottom right most corner of IntelliJ. It will open a window where you can see
   ```
     Frameworks Detected
     JRuby on Rails, JRuby frameworks are detected.
     Configure 
   ```
* Click on **configure** and select all the checkboxes and click on **Ok** button 
     
### Add rails server configuration and Run Bonnie
* Click on **Add configuration** button from toolbar menu. **_Run/Debug Configuration_** will appear 
* Click on `+` and click on `Rails` from left pane.
* From right pane change _Unnamed_ to _startbonnie_. Select _Environment_ as **development** 
* Check _Run browser_ checkbox
* Choose Ruby SDK: Check **Other SDK** radio button and select _Ruby-2.4.5_ 
* Click on **Apply** and **OK**
* Click on startbonnie green triangle icon. Bonnie rails server will start on `localhost:3000` 

* For more information like running rake tasks or screenshots please refer: https://www.jetbrains.com/help/idea/opening-a-rails-project-in-intellij-idea.html