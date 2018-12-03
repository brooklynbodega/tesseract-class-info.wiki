`git clone` - Copy a repository down from Github to your computer

`git status` - tells you if there are files have been staged for commit or any modified files that are not staged

`git add . or git add -A` - add all files in the current directory to my staging area

`git commit -m "Some commit message"` - Commit any files we have staged

`git log` - show you all the commits that you've made

`git push origin master` - Push commits from my computer to my forked repository in Github

## Hiding API keys from github using **.gitignore**

There will be files in your projects that you don't want to save into your Github repository. A `.gitignore` file in your project's root directory will tell git to ignore specific files or directories, with paths on separate lines. For example:

1. If you have already pushed commits with sensitive data, follow this guide to remove the sensitive info while 
retaining your commits: https://help.github.com/articles/remove-sensitive-data/

2. In the terminal, create a `config.js` file and open it up:

touch config.js - Sublime Text
atom config.js - GitHub Atom
code config.js - VS Code

3. In the config file, enter your API keys in an object like so (naming them whatever you like, and putting the keys in as strings). You don't need any other code in this file:

const config = {
  MY_KEY : '123456',
  SECRET_KEY : '56789',
  KEY_2 : '101010'
}

4. In your HTML file, add a script link to this file **BELOW your jQuery** script but **ABOVE your own script file** links:

<script type='text/javascript' src='config.js'></script>
<script type='text/javascript' src='script.js></script>

5. In your javascript/jquery file (probably script.js), declare variables that point to your API keys in the config file like so. Note that the 'config' here refers to the object called 'config', NOT to the file config.js:

const mykey = config.MY_KEY;
const secretkey = config.SECRET_KEY;

6. Be sure to replace every instance of the API keys with these new variables. 
E.g. if you had:
url: 'https//www.whatever.com/?query&sig=12345'
Now you will have:
url: 'https://www.whatever.com/?query&sig=' + mykey

7. In the terminal create a .gitignore file and open in atom. Note the period at the start of the file name: 

touch .gitignore
atom .gitignore

8. In the .gitignore file, enter any file names that you want git NOT to track/commit/push. No other code is necessary. 
In this case you would enter:

config.js

9. Type git status. You should see the .gitignore file ready to be tracked. You should NOT see the config.js file.

10. `git add .` and `git status` again. Make sure the config.js file didn't get added. If everything looks good, you're ready to commit and push.