# Testing and Continuous Integration
## Continuous Integration
To automatically check whether the project compiles correctly without having to carry out the CMake build generation step at every push to or pull from Git, the team decided to set up continuous integration (CI) for the project. This ensures correct operations and improves fault detection: by continuously and automatically testing every small change made on the program it is quicker and easier to discover faults, resulting in reduced flaw search and mend times, smaller feature backlog and better overall reliability.
<br>
The team chose TravisCI, a popular CI tool. It integrates with Github smoothly, and has a wide variety of settings available, allowing us to configure the run environment to match that of our specific Raspberry Pi. This ensures that if the project passes the TravisCI checks it will run properly on the actual hardware we use too, even if the hardware itself is not available for development temporarily. This also aids future contributions from users outside the maintaining team, as they can verify the correctness of their code without access to our specific device. It can be run for specific branches, and build options such as compilers, necessary packages, processing instructions can be set individually.
<br>
The project can be found here: [![build](https://travis-ci.com/itsBelinda/ENG5220-2020-Team13.svg?token=kxeDEXY2kiCv968c3pfm&branch=master)](https://travis-ci.com/itsBelinda/ENG5220-2020-Team13)

### Setting up TravisCI
To enable TravisCI to work with a project, the following steps need to be taken:
* Go to https://travis-ci.com/signin
* Choose "Sign in with Github"
* Allow everything and enter your password until you're redirected to your Github profile
* There click "Activate" under the Github Apps Integration
* There you'll be presented with a list of repositories you can allow TravisCI to be installed for - it's set to all repos by default, so select "Only select repositories", and select the project repository, then click approve and install
* Once it's done you'll see a list of Github repos on your TravisCI profile
* After this you only need to add a travis configuration file to the repository, and it is set.
* To enable TravisCI to be run at every push and/or pull, click "More Options" and "Settings" and choose the appropriate settings

### The TravisCI configuration file
For TravisCI to detect a project (and branch) a file needs to be added to the root folder. The `.travis.yml` file needs to specify the language, the operating system, the operating system distribution, the compiler, any required packages that need to be installed, and any build commands. In case of using it with a code coverage tool, such as Codecov, the instructions to upload the code to Codecov’s servers need to be specified, too.
<br>
The `.travis.yml` file for this project is the following:
```yaml
language: cpp
dist: bionic
sudo: false

compiler:
# with CLang everything works fine, but gcov throws and out of memory error and doesn't upload to Codecov - might fix later if there's time
#  - clang
  - gcc

os: linux

addons:
  apt:
    packages: lcov

install:
  - sudo apt-get update
  - sudo apt-get install libcpprest-dev

before_script:
  - cd software/BeeSafePI/build
  - cmake ..

script:
  - make
  - cd src/
  - ./BeeSafePI
  - cd ..
  - ctest

after_success:
# Create lcov report
- lcov --capture --directory . --output-file coverage.info
- lcov --remove coverage.info '/usr/*' --output-file coverage.info # filter system-files
- lcov --list coverage.info # debug info
# Uploading report to CodeCov
- bash <(curl -s https://codecov.io/bash) -f coverage.info || echo "Codecov did not collect coverage reports"
```
In our case, it is important that the distribution is set to `bionic`, as otherwise the `libcpprest-dev` package is not detected. The `lcov` package also must be added as an addon, and the `libcpprest-dev` package must be installed before any of the build commands are run.
<br>
To match the build structure of the project, the cmake command must be called in the section `before_script`, while the make and ctest commands can be called in `script`.
<br>
If using a code coverages service, such as Codecov, any and all commands related to that must be called in `after_success`, as it requires a fully functional build before it can have a code coverage report created and uploaded to the service.
<br>
**Note** : An error encountered in this project was that when using CLang as the compiler, `gcov`, the parent package of `lcov`, a tool that helps create a code coverage report for the use of Codecov, throws an out of memory error, which causes the Travis build to run perfectly, however it does not upload to Codecov. When using gcc, the error is non-existent. 

## Unit testing
Due to the sensitive nature of transmitting the child’s location live, and being able to promptly respond when the child leaves their intended safe zones, it is of key importance that the program running on the Pi is tested thoroughly for any flaws and has the maximum possible uptime.
<br>
As the project is an embedded project with limited memory available - with even less if the planned future iterations are to go ahead with a Pi Zero - , it was important to consider what non-necessary packages and software were downloaded. Due to this, the testing was decided to be done in a low-level, traditional manner, without any testing frameworks such as Boost or GTest. CTest is CMake’s own test tool, and it only requires for the checks of specific pass or fail values to be returned from a test, making it fast and reliable for an embedded project. By default these values are 0 for pass and 1 for fail, however this was changed to specific strings in this project for better readability.
<br>
First, the CMake configuration needed to be edited to allow for the inclusion of CTest, by adding 
```
enable_testing()
add_subdirectory(tests)
```
to the top level CMakeLists.txt file, as it allows the detection of test files and they can then be built with the project. In the tests directory, which is on the same level as the source file directory, a CMakeLists.txt file needed to be created to encapsulate the tests commands separately. As with unit tests code components need to be tested individually and to the lowest level, separate test files were created for each source class, making debugging easier. This, however resulted in over a dozen files that needed to be created. To avoid needing to edit the CMakeLists.txt file with every file added or removed, a generic script was added to it that parses every file with a specific name (all test files follow the naming convention of “test_” and name of the source class it tests), following this guide from Skand Hurkat: https://skandhurkat.com/post/intro-to-ctest/ .
```cmake
set(EXECUTABLE_OUTPUT_PATH ${PROJECT_BINARY_DIR}/tests)
set(CTEST_BINARY_DIRECTORY ${PROJECT_BINARY_DIR}/tests)

file(GLOB files "test_*.cpp")

foreach(file ${files})
	string(REGEX REPLACE "(^.*/|\\.[^.]*$)" "" file_without_ext ${file})
	add_executable(${file_without_ext} ${file})
	target_link_libraries(${file_without_ext} ${PROJECT_LIBS} PRIVATE cpprestsdk::cpprest)
	add_test(${file_without_ext} ${file_without_ext})
	set_tests_properties(${file_without_ext}
		PROPERTIES
		PASS_REGULAR_EXPRESSION "Test passed")
	set_tests_properties(${file_without_ext}
		PROPERTIES
		FAIL_REGULAR_EXPRESSION "(Exception|Test failed)")
	set_tests_properties(${file_without_ext}
		PROPERTIES
		TIMEOUT 120)
endforeach()
```
Due to unknown configuration errors, regardless of how certain classes were instantiated in the tests and regardless of how imports were done (.h or .cpp files were imported, whether test classes implementing the tested target classes were added to the beginning of the test file), some classes never compiled in the unit tests. The functionality is in the test files, however after two team members tried and failed to fix it, the team decided it was best to leave it as is. Some parts that would not pass the make or ctest phases have been commented out, so that TravisCI can build the project and without erroring out the project can be uploaded to Codecov.
<br>
The errors experienced were likely regarding the instantiation of certain classes, as the errors repeatedly mentioned the non-implementation of destructors, constructors and other methods in the target class, even if said method was already in use in the test class. The test files can be found in the software/tests folder.

## Testing improvements
To verify the thoroughness of the tests, it is important to ensure as much of the software is covered by the tests as possible. A metric of this is using code coverage tools which run the tests and note what parts of the code are covered by checking what methods are called and what conditionals are chosen during the running of tests. Therefore, the project was released on one of the most popular code coverage services, which integrates with Github and TravisCI conveniently: Codecov.io. 
<br>
The Codecov page for the project can be found here: [![codecov](https://codecov.io/gh/itsBelinda/ENG5220-2020-Team13/branch/master/graph/badge.svg?)](https://codecov.io/gh/itsBelinda/ENG5220-2020-Team13)

