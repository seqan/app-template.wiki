# The app template: ideas and status

## Directory structure
* `doc/` the api documentation and tutorials
* `include/` header files (.hpp)
* `lib/` external libraries (seqan3, gtest)
* `src/` source files (.cpp) and main
* `test/*` different tests
* files `CMakeLists.txt` `.gitignore` `INSTALL.md` `LICENSE.md` `README.md` `.travis.yml`

## Tests
* `api` whitebox tests (e.g. unit)
* `cli` blackbox tests (run program from command-line, compare output)
* `data` input/output files mainly for blackbox tests (fetch large files on demand from data base)
* `benchmark` evaluate run time, disk usage and memory consumption
* `coverage` (for whitebox tests?)

***

## How to deploy this?

### Cookiecutter script
User needs to install cookiecutter (via `pip`). There can be questions for license, app-name, supported systems and so on. This is only for an initial set-up, there is no update for an app possible (do we need this?).

### Github repository
User has to clone this repository (`git clone`). The repository content is fixed – user has to set app name etc by editing files. Updates here can be possibly pulled to existing apps. The checkout is already a git repository, but usually users want to create their own – does it lead to confusion? How about forking? Documentation needed!

Have a look at: https://help.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-template-repository

### tar-file
User downloads and extracts a tar file and can start his/her own git project. The repository content is fixed – user has to set app name etc by editing files. Updates not possible.

***

## Status
- [x] set up directory structure
- [x] create README files everywhere
- [x] include SeqAn3 as submodule
- [x] set up example header and source and main
- [x] create a CMake file to build the project with seqan3
- [x] api test
- [x] Travis CI
- [ ] put example (fasta) files into `data/`
- [ ] cli test – problem: random/float/timestamps – idea: regex to compare output
- [ ] coverage test
- [ ] benchmarks
- [ ] doxygen script and example tutorial

Nice to have
- [ ] clang-tidy
- [ ] CD: create msi/tar package automatically
- [ ] benchmarks should produce graphs for papers :)
- [ ] corporate app website. github.io? https://readthedocs.org/? jekyll? https://www.sphinx-doc.org/en/stable/?

Decisions
- [x] happy with naming? yes :)
- [x] divide the CMake into multiple ones to separate test and build? divide
- [x] add actual cookiecutter skript? maybe, but only one system
- [x] gtest not as submodule but fetched during CMake? fetch it or make it optional
