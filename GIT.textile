Before all, you have to change data about user and password:
$nano ~/.gitconfig
[user]
        name = [your name in GitHub]
        email = [your email in GitHUb]

The repo is in /home/alumno/subastAW
//Before working, check if files had been modified
git pull
//After work, update changes
//We see which we have changed
git status 
git add [modifiedFile.* || directory/*]
git commit -m [Descripcion de los cambios]
git push 
//Write user and password
