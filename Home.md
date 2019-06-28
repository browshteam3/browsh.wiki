### Welcome to the project-p4-project-team-3 wiki!

# Browsh
The project presented in this wiki page is browsh.
<br/> <br/>
Browsh is a modern, text-based browser that can be run from a terminal client environments via SSH/Mosh or in-browser as HTML service in order to significantly reduce bandwidth and thus both increase browsing speeds and decrease bandwidth costs. It renders anything that a modern browser can: HTML5, CSS3, JS, video and even WebGL. [1]
<br/> <br/>
It was developed by Thomas Buckley-Houston, and he still is the main contributor and maintainer. The project had the first commit on 22-April-2016 and the first stable release on 6-November-2018 (v 1.5.0). [2] 

## Code base
Browsh's main implementation is done using Go programming language. For parsing the web pages is using a headless version of Firefox, which is a required dependency. The project is released as a single static binary and it is available on all major platforms.
<br/> <br/>
The project's source code is available as a Github repository. The total size of the code is around 3MB, without the required dependencies and libraries. The repository is public and anyone can contribute. Moreover, the project is open for donations.

### Commits
Based on the Github statistics [3], the code has currently 357 commits. The first commits were performed in April 2016, however in the period August 2016 and the end of 2017 the code source did not suffer any changes.

### Contributors
Most of the modifications are done by its creator Thomas Buckley-Houston, and currently are a few other contributors with low number of commits: 4 contributors having between 6-9 commits and 12 contributors with 1-2 commits.
<br/><br/>
The project can be considered young and the number of issues (97) highlights that the project needs more contribution.
<br/><br/>
The project has guidelines for environment set-up on Linux, Windows and Mac, for the people that want to contribute.

## Work-flow
Browsh does currently not have specific guidelines for the development process. Analyzing the GitHub repository information, it seems that the main developer is performing the changes on the main branches, and the rest of the contributors are using the merge-request functionality.

To improve the collaboration process, we propose using a system using different branches for testing. We do like to keep using Github for version control and as an issue tracker. First there is a `master` branch that is write protected for the stable releases. A `develop` branch is used for testing of new releases. A merge request has to be approved by another author for it to transition from `develop` to `master`. For all new features and bug fixes a separate branch is made with a name like `feature-24-improved-debugging`. The number is the reference to the github issue number.


### Continuous integration
The project is making use of Travis CI [3] to build and test the source code at every commit. Any remarks on pull requests will be posted on Github.

The following functions from the go standard library are used to check the code (documentation see [5]):
* `gofmt` is used to check the syntax and indentation of commits
* `doc` is used to automatically generate documentation
* `testing` is used to run tests
* `vet` is used to find suspicious constructs

`goreporter` [6] is used to manage the checks and the consequent reporting. Additional packages not in the standard library:
* `gounittest` for unit tests (part of `goreporter`)
* `staticcheck` to do static code checking [7]


### References
1. browsh - https://www.brow.sh/
2. browsh - Wikipedia. https://en.wikipedia.org/wiki/Browsh
3. browsh - Github. https://github.com/browsh-org/browsh
4. Travis - https://travis-ci.org/
5. Go - https://golang.org/
6. GoReporter - https://github.com/360EntSecGroup-Skylar/goreporter
7. staticcheck - https://github.com/dominikh/go-tools/tree/master/cmd/staticcheck