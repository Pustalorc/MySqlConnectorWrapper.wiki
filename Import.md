To effectively import the library into your GitHub project you'll want to run the standard `git clone` procedure.

Once you have done so, you will want to run the following commands from within the cloned repository:

```
git submodule add https://github.com/Pustalorc/MySqlConnectorWrapper
git submodule init
git submodule update
```

For any future updates when using this method, simply run:

`git submodule update --remote`

To retrieve the latest commit from this repository.

When you commit and later push your project to github, you will see a reference folder to this repository and the specific commit in which you added it at.

For more information on `git submodule`s, see the [documentation](https://git-scm.com/book/en/v2/Git-Tools-Submodules).