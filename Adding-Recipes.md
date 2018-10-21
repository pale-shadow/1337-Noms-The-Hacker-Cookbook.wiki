### Create a fork of the main repo. 

- A fork is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project.
- Click the "fork" button on the upper left of the main page of the repository. 

![fork](https://github-images.s3.amazonaws.com/help/bootcamp/Bootcamp-Fork.png)

### Clone a Copy of Your Fork

- Next you need to clone your fork so you have a place to make your changes. 
- [how to clone](https://help.github.com/articles/cloning-a-repository/)

### Create a Branch in Your Repo Clone

- Make a new branch
- Checkout that branch

```
git branch my_awesome_recipe
git checkout my_awesome_recipe
```

### Save Your Changes

```
git add my_new_file.md
git add my_sweet_image.png
git commit -m "saving my changes to my branch"
git push origin my_awesome_recipe
```

## Create a Pull Request
- Now when you navigate to the github page for the repository you will see a new button to create your pull request. 
- Click the green "Compare and pull request" button
- Once your PR is created: 
   - The PR is scanned for errors
   - An admin will review it and either recommend changes or merge it. 

![create PR](https://github-images.s3.amazonaws.com/help/pull_requests/recently_pushed_branch.png)

