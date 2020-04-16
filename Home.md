# The app template: ideas and status

## Directory structure
* `doc/` the api documentation and tutorials
* `include/` header files (.hpp)
* `lib/` external libraries (seqan3, gtest)
* `src/` source files (.cpp) and main
* `test/*` different tests
* files `CMakeLists.txt` `.gitignore` `INSTALL.md` `LICENSE.md` `README.md` `.travis.yml`

## Tests
* `api` unit tests, class tests
* `cli` tests that run program from command-line (as black box), compare output
* `data` input/output files mainly for cli tests (fetch large files on demand from data base)
* `benchmark` evaluate run time, disk usage and memory consumption
* `coverage` (for api tests)

## CLI test
* ideas: **C++ in the style of Googletest** (preferred because already known) or Bash or Python

```cpp
TEST(cli_test, cout_and_cerr_unformatted)
{
  expected_stdout = ...
  expected_stderr = ...
  testing::internal::CaptureStdout();
  testing::internal::CaptureStderr();
  EXPECT_EQ(std::system("./app in.fastq"), 0);
  EXPECT_STREQ(testing::internal::GetCapturedStdout(), expected_stdout);
  EXPECT_STREQ(testing::internal::GetCapturedStderr(), expected_stderr);
}

TEST(cli_test, cout_with_regex)
{
  expected_regex_out = ... // contains regular expressions for float numbers etc.
  testing::internal::CaptureStdout();
  EXPECT_EQ(std::system("./app in.fastq"), 0);
  EXPECT_TRUE(validate_regex(testing::internal::GetCapturedStdout(), expected_regex_out, 2.2f, 9);
              // validate_regex: to be implemented, accepts a parameter pack of validation values
              // which correspond to the extracted regex values and can be verified through 
              // EXPECT_FLOAT_EQ etc., needs also a syntax to ignore verification of certain values.
}

TEST(cli_test, formatted_file)
{
  expected_sequence_records = ...
  EXPECT_EQ(std::system("./app in.fastq -o "DATADIR"out.fasta"), 0); 
              // DATADIR is a macro containing the path to the data directory (set by CMake)
  EXPECT_TRUE(compare_fasta(DATADIR"out.fasta", expected_sequence_records));
              // compare_fasta: to be implemented for std::filesystem::path
}

TEST(cli_test, formatted_stdout)
{
  expected_sequence_records = ...
  EXPECT_EQ(std::system("./app in.fastq"), 0);
  std:string stdout = testing::internal::GetCapturedStdout();
  EXPECT_TRUE(compare_fasta(stdout, expected_sequence_records));
              // compare_fasta: to be implemented for std::string
}
```

use `std::ranges::equal(seqan3::sequence_file_input{"file1.fa"}, seqan3::sequence_file_input{"file2.fa"});` in test class

~Alternative: We can omit the `testing::internal::` functions of test and instead pipe the output into temporary files (e.g. through appending `1>tmp/stdout.txt 2>tmp/stderr.txt` to the command) and then compare.~

**Issue:** Version check must be set off automatically for CLI tests.
```
/Users/jwinkler/repo/app-template/test/cli/cli_test.cpp:40: Failure
Expected equality of these values:
  err_str
    Which is: "[SEQAN3 INFO] :: Thank you for using SeqAn!\n[SEQAN3 INFO] :: Do you wish to register your app for update notifications?\n[SEQAN3 INFO] :: Just send an email to support@seqan.de with your app name and version number.\n[SEQAN3 INFO] :: If you don't wish to receive further notifications, set --version-check OFF.\n\n"
  std::string{}
    Which is: ""
With diff:
```

* fetch test files from databases into a `build/data` directory: [Marcel's CMake prototype](https://gist.github.com/marehr/d34f6d7e92a7ca58c37ab251a0e8e3b8)
    - RNA: [https://rfam.org](https://rfam.org)
    - Protein: [https://www.rcsb.org](https://www.rcsb.org)
    - DNA: [https://www.ncbi.nlm.nih.gov/genome/](https://www.ncbi.nlm.nih.gov/genome/)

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
- [x] set up example header and source (fastq conversion) and main
- [x] create a CMake file to build the project with seqan3
- [x] api test
- [x] Travis CI
- [x] put a small example FastQ file into `test/data/`
- [x] Create a design for CLI test.
- [x] Implement a test class for CLI tests that captures stdout and stderr.
- [ ] record-wise comparison of formatted files (i.e. fasta, fastq etc.)
- [ ] cli test class – problem: random/float/timestamps – idea: regex option to compare output
- [ ] coverage test
- [ ] benchmarks
- [ ] doxygen script and example tutorial

Nice to have
- [ ] User provides a directory via CMake or ENV variable where test files already exist.
- [ ] Allow permutation of entries in Fasta files during comparison (e.g. result of multithreading).
- [ ] clang-tidy
- [ ] CD: create msi/tar package automatically
- [ ] benchmarks should produce graphs for papers :)
- [ ] corporate app website. github.io? https://readthedocs.org/? jekyll? https://www.sphinx-doc.org/en/stable/?

Decisions
- [x] happy with naming? yes :)
- [x] divide the CMake into multiple ones to separate test and build? divide
- [x] add actual cookiecutter skript? maybe, but only one system

## Open/current tasks
- [ ] Test names should not have underscores: [read this](https://github.com/google/googletest/blob/master/googletest/docs/faq.md#why-should-test-suite-names-and-test-names-not-contain-underscore)
- [ ] move cli test class into a header file
- [ ] Remove gtest as submodule. Instead fetch it during CMake execution like in SeqAn3.
- [ ] Set up a coverage test in `test/coverage/` over `src/*.cpp` based on the api tests.
- [ ] Create a doxygen config file and add the doxygen generation to CMake as a target.
- [ ] Write a tutorial how to use the app and explain the options (e.g. their combinability), constraints on input files etc.
