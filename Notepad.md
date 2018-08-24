## Cloning new repo
* `git clone <url>`
* go to created folder
* `git remote -v` to verify repo url

## Add new binding/project to repo
* copy to the correct place in the folder structure
* open eclipse
* right click on the  project/binding
* select import and then Git, projects from git
* select existing local repo and then go to the...
### have to check the rest, my memory fails me :-(

## Debug mode
* Set breakpoints where needed
* Run->Debug Configurations
* choose Plugins
* search for the binding and mark.
* press debug

## Build binding
* open git bash
* go to the binding
* type `mvn clean compile package`
* Wait and then look in target folder

## Upload to github
* type `git add` for updated files if you have worked on several bindings, do this+commit for each binding so you get correct comments 
* type `git commit -m "<comments>`
* finally type `git push` to send to github

