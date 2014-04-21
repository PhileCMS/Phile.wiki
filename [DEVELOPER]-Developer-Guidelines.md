### Coding Guidelines

coming soon...

### Patch / Pull Request Guidelines

Each pull request has to be reviewed by two other people. if the pull request is reviewed by at least two people (give +1 in the comments), one of the maintainer will accept the request and merge it into the core.
The maintainers also has a veto, in cases where the code structure is not ok or an other pull request will add the same feature.

To avoid inconsistencies, looking to the [wiki](https://github.com/PhileCMS/Phile/wiki/Feature-Requests) if someone else is already working on a feature, before you start by your self. lets talk to each other, to improve PhileCMS.

For each pull request please use one of the following prefix:

#### [FEATURE]

If you implement a new feature, please use this prefix in the title of the pull request.

#### [BUGFIX]

If you fix any bug, please use this prefix in the title of the pull request.

If you fix a already documented bug, pleaser refer to the issue in the issuetracker.

#### GIT Commit Message Template
please use the following GIT commit message template, for any pullrequest.

You can use a custom template for getting the commit message faster done.

All you need is the template below and the command

    git config --global commit.template .gitmessage.txt

we have added the .gitmessage.txt file to the root of the project.

    [BUGFIX|FEATURE|TASK] Short summary of changes introduced by this patch
    
    More detailed explanatory text, if necessary.
    
    Resolves: #12345 (refer to github issue number)
    Documentation: #12346 (refer to github issue number, where a documentation is available)
    Releases: 0.9.3 (this should be the next version number, please ask the core developer before you fill in this information or leave it blank
    Related: #1234, #1235 list here all related github issue numbers