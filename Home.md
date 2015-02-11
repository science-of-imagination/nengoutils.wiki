Welcome to the Nimage wiki!

Some general information is posted here.

Here is how to do stuff so that (a) you can basically work freely on your task and (b) you can keep everyone informed about it.

A. General Comments

1. Pick your task from the issues list or, if you have reason to, create a new issue describing your task. Your task should be something rather specific that can be incrementally added to the Nimage repo (like implementing some particular model, or tweaking something). You should associate your task with a corresponding milestone so people can tell what general topic area you are working in.
2. Assign yourself to said issue.
3. Create a branch with a title that clearly associates said branch with said issue (I like to use 'Addresses-Issue-\<*issue-num*\>').
4. Develop stuff!
5. When you are done, create a pull request. Be sure to close the issue with the pull request (https://help.github.com/articles/closing-issues-via-commit-messages/). (Note that pull requests will actually automatically inherit your last commit title, so if your last commit is something like 'closes #26', then the pull request will automatically close #26).

More than one person can work on the same issue, though conflicts are annoying to resolve. However you should use the issue as a forum to 
- announce or discuss design choices
- share information

When the pull request is submitted, people should go over the request, discuss and make sure everything is fine. Then the branch will be merged to master. Ta-dah! Seamless! 

Pull requests should never be merged if the code does not work. The one rule is that the master branch should always run.

B. Adding Stuff to `utils`

Chances are, we will end up developing code that can go into `utils`. For example, functions that turn out to have many use cases. (It may be that many people develop the same function, or there are recurring patterns in our code.) The general procedure is that you should write whatever code you need to complete your task. Then, we can come back and consider adding things to `utils` based on what people develop.

Please create issues to encapsulate these things and put them in good places in utils. You may also anticipate them if you like.