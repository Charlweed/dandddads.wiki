Welcome to the dandddads wiki!


First, clone YOUR fork to a local folder:

`git clone https://github.com/SOMEDAD/dandddads.git`

Now, configure git to know that your local fork tracks a remote repository you are calling "upstream":

`git remote add upstream  https://github.com/SOMEDAD/dandddads.git`

Now, create your personal branch, for you to do all your work in. Never work in the "master" branch, that will cause merge conflicts, and introduce many other complexities. This creates a new branch 'someDad_refresher', and 'checks it out' to your filesystem:

`git branch SOMEDAD_refresher`

You can have as may branches as you want, or only the one. A common good practice is to have a branch for every new feature, or major change. For example charlweed_weapon_as_token.

Hack Away! And don't be afraid of small commits. You commit by adding your changes to the "index", and then commiting them. Using the dot '.' here adds everything in the current directory, and all sub directories, into the index.

`git add .`

They we commit, with a message explaining what you accomplished, or at least did, in this commit. You will need the quotes:

`git commit -m "I am remembering how to use git."`

When you are thoroughly satisfied with your latest commits, and you are ready to share, you will want to merge your personal branch into **your** upstream master. Remember we each have a fork on github, AND our local PCs. But First, you need to download to your local PC all the pull requests (from your buddies) that you have accepted into your upstream (aka github) repository, master branch. Accepting pull requests is a separate topic.

`git pull upstream master`

This will result in merge conflicts whenever you have changed a file in your personal branch, and git cannot shuffle the text together. Resolving merge conflicts is a separate topic, for now you can google it.

With the pull complete, and the conflicts resolved, you will **CERTAINLY** want to test to see that everything still works as desired and expected. So fire up MapTool, and whack some monsters.
At this point you are ready to merge your branch. So switch to the branch that will receive **FROM** your personal branch. For now we will stick to 'master'. YOU COULD skip this, and just request that we pull your branch into our branches, and that's what you should do when your branch will break stuff, or you don't think we will want to play with your branch.

`git checkout master`

Then, you merge your personal branch.

`git merge charlweed_refresher`

There should not be any conflicts, because you already merged master into your personal branch, now you are changing master to reflect you personal branch. 

Finally, you are ready to push whatever branches to upstream. For your master branch, type

`git push upstream master`

Four your personal branch:

`git push --force-with-lease upstream charlweed_refresher`
