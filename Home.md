Welcome to the neartools wiki!

# Development checklist

Before development at local:

* Use `git pull` or `git fetch` to get the latest updates from Github repo.


Before pushing to GitHub:

* If you eidted a function argument, use 'document()' to translate your roxygen comments to the documentation. 
* Use `check()` to examine the package.
* Update documentation in the "README.rmd", and knit it.
* If there are major updates, e.g., new arguments, new functions, etc. Please add it to the changelog "NEWS.md."
