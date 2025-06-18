The FoodFinds - frontend application is tested in two segments: Jasmine Test Suite and SonarCloud Analysis.

### Jasmine Test Suite
To run tests within this project, use the command `ng test` on the project's terminal to run all the tests. The Jasmine library will start up and display the test cases that have passed or failed.

To run code coverage within this project, use the command `ng test --no-watch --code-coverage` on the project's terminal. This will provide you information on the test code coverage.

### SonarCloud Analysis
SonarCloud has been enabled on this git repo. Each pull request will automatically run a SonarCloud analysis report which will identify any bugs, code smells, vulnerabilities, etc. To access the SonarCloud report, go to this link: https://sonarcloud.io/projects and search for the FoodFind application.