# **12. Azure Test Plans – Complete Interview Notes**

Azure Test Plans is a testing management service in Azure DevOps used to plan, manage, execute, and track software testing activities.

It helps QA engineers, developers, and DevOps engineers validate application quality before releasing changes into production.

For a DevOps Engineer, understanding Azure Test Plans is important because testing is an essential part of the CI/CD process.

## **1. What is Azure Test Plans?**

Azure Test Plans is a service in Azure DevOps that provides tools for:

- Creating and managing test cases.
- Organizing test cases into test suites.
- Executing manual test cases.
- Performing exploratory testing.
- Integrating automated test execution.
- Tracking test results.
- Generating test reports.
- Identifying bugs and linking them to test cases.

**Example:**

Suppose we are developing an e-commerce application with the following features:

- User login
- Product search
- Add to cart
- Payment
- Order tracking

The QA team creates test cases for each feature, executes them, records the results, and raises bugs for failed test cases.

Azure Test Plans helps manage this entire testing process.

## **2. Manual Testing**

Manual testing is the process of testing an application manually without using automation scripts.

A tester executes predefined test steps, provides input, observes the application behavior, and compares the actual result with the expected result.

### **How manual testing works**

1. Create a test plan.
2. Create test suites.
3. Add test cases.
4. Assign test cases to testers.
5. Execute test cases.
6. Record actual results.
7. Mark test cases as Passed, Failed, or Blocked.
8. Create bugs for failed test cases.

### **Example: Login functionality**

| Test step            | Expected result                 |
| -------------------- | ------------------------------- |
| Open login page      | Login page should display       |
| Enter valid username | Username should be accepted     |
| Enter valid password | Password should be accepted     |
| Click Login          | User should successfully log in |

If login works correctly, mark the test case as **Passed**.

If login fails, mark it as **Failed** and create a bug.

### **Manual testing in Azure DevOps**

Navigate to:

`Azure DevOps → Test Plans → Test Plans → Select Test Plan`

From there, testers can create test suites, add test cases, and execute them.

### **Types of manual testing**

- Functional testing
- Regression testing
- Smoke testing
- Sanity testing
- Integration testing
- User acceptance testing (UAT)
- Exploratory testing

**Interview question: What is manual testing?**

Manual testing is a software testing process in which testers execute test cases manually without automation scripts. In Azure Test Plans, we can create test cases, execute test steps, record results, and report defects.

## **3. Test Cases**

A test case is a set of predefined steps used to verify whether a particular application functionality works as expected.

A test case generally contains:

- Test case ID
- Test case title
- Test steps
- Test input
- Expected result
- Actual result
- Assigned tester
- Execution status

### **Example: Login test case**

**Test Case: TC001 – Verify user login**

Test Case ID

**TC001**

Priority

**High**

Test Type

**Functional**

**Test steps**

1. Open the application.
2. Navigate to the login page.
3. Enter a valid username.
4. Enter a valid password.
5. Click the Login button.

**Expected result**

User should successfully log in and navigate to the dashboard.

Expected: Passed

### **How to create a test case**

1. Navigate to Azure DevOps.
2. Open the Test Plans section.
3. Select an existing test plan.
4. Create a test suite.
5. Select **New Test Case**.
6. Enter the test case title.
7. Add test steps and expected results.
8. Save the test case.

### **Test case fields**

| Field           | Description                      |
| --------------- | -------------------------------- |
| Title           | Name of the test case            |
| Steps           | Actions performed by the tester  |
| Expected Result | Expected application behavior    |
| Assigned To     | Tester responsible for execution |
| Priority        | Importance of the test           |
| State           | Current test case state          |
| Area Path       | Project or functional area       |
| Iteration Path  | Sprint or iteration              |

### **Test case execution status**

- Passed – Application behaves as expected.
- Failed – Actual result does not match expected result.
- Blocked – Testing cannot continue because of an issue.
- Not Applicable – Test does not apply to the current scenario.

**Interview question: What is a test case?**

A test case is a documented set of steps, input values, and expected results used to validate application functionality. In Azure Test Plans, we create test cases and organize them into suites for execution and tracking.

## **4. Test Suites**

A test suite is a collection of related test cases grouped together based on functionality, requirements, or testing objectives.

It helps organize test cases and execute them systematically.

### **Example**

Suppose we have an e-commerce application.

We can create the following test suites:

**E-commerce Application Test Plan**

**Login Test Suite**

TC001 – Valid login

TC002 – Invalid password

TC003 – Forgot password

**Payment Test Suite**

TC004 – Successful payment

TC005 – Payment failure

**Order Test Suite**

TC006 – Place an order

TC007 – Track an order

### **Types of test suites**

**1. Static Test Suite**

- Test cases are manually added.
- The tester decides which test cases belong to the suite.
- Useful for grouping test cases by functionality.

**2. Requirement-Based Test Suite**

- Test cases are associated with requirements or user stories.
- Helps verify whether business requirements are properly tested.
- Useful for requirement traceability.

**3. Query-Based Test Suite**

- Test cases are dynamically selected based on a query.
- The suite automatically includes test cases matching the query criteria.
- Useful for grouping test cases based on fields such as priority, area path, or state.

### **Interview question: What is the difference between a test plan and a test suite?**

| Test Plan                         | Test Suite                |
| --------------------------------- | ------------------------- |
| Defines the overall testing scope | Groups related test cases |
| Contains one or more test suites  | Contains test cases       |
| Manages testing activities        | Organizes test execution  |
| Example: E-commerce testing       | Example: Login testing    |

## **5. Test Runs**

A test run is an execution of test cases to verify application functionality.

Test runs help track which test cases passed, failed, or were blocked during a particular testing cycle.

### **Example**

Suppose the development team releases version 1.0 of an application.

The QA team executes 100 test cases.

| Result  | Count |
| ------- | ----- |
| Passed  | 85    |
| Failed  | 10    |
| Blocked | 5     |
| Total   | 100   |

The QA team can review the test run to identify failures and report bugs.

### **How to execute test cases**

1. Open Azure DevOps.
2. Navigate to Test Plans.
3. Select the required test plan.
4. Open the test suite.
5. Select the test cases.
6. Click Run.
7. Execute each test step.
8. Record actual results.
9. Mark the test case as Passed, Failed, or Blocked.
10. Save the test results.

### **Test run information**

A test run can contain:

- Test run ID
- Test case details
- Tester information
- Execution date
- Test environment
- Test status
- Attachments
- Error details
- Associated bugs

### **Why are test runs important?**

- Track testing progress.
- Identify failed test cases.
- Maintain execution history.
- Track application quality.
- Support release decisions.

**Interview question: What is a test run?**

A test run represents the execution of one or more test cases. It records the execution status, actual results, and failures, helping the QA team track application quality.

## **6. Exploratory Testing**

Exploratory testing is a testing approach where testers explore an application without strictly following predefined test cases.

The tester interacts with the application, tries different inputs, explores different workflows, and identifies unexpected behavior.

### **Example**

Suppose you are testing a banking application.

Instead of following only predefined test cases, you explore:

- Entering incorrect login credentials multiple times.
- Entering special characters in input fields.
- Refreshing the page during a transaction.
- Opening multiple browser tabs.
- Testing the application with an expired session.
- Trying unexpected navigation sequences.

The objective is to identify issues that predefined test cases might miss.

### **Exploratory testing in Azure DevOps**

Azure Test Plans provides exploratory testing capabilities through the Test & Feedback extension.

Typical workflow:

1. Install the Test & Feedback browser extension.
2. Connect it to the Azure DevOps organization and project.
3. Start an exploratory testing session.
4. Open the application.
5. Explore different features.
6. Capture screenshots and notes.
7. Record bugs.
8. Save and share session information.

### **Advantages**

- Finds unexpected application defects.
- Helps test new or frequently changing features.
- Reduces dependency on predefined test cases.
- Supports quick feedback.
- Helps identify usability issues.

### **Manual testing vs exploratory testing**

| Manual Testing                      | Exploratory Testing                      |
| ----------------------------------- | ---------------------------------------- |
| Often follows predefined test cases | Tester explores freely                   |
| Steps are documented in advance     | Steps evolve during testing              |
| Focuses on planned scenarios        | Focuses on discovering unexpected issues |
| Expected results are predefined     | Tester investigates application behavior |

**Interview question: What is exploratory testing?**

Exploratory testing is an approach where testers simultaneously learn, explore, and test an application without relying entirely on predefined test cases. In Azure DevOps, the Test & Feedback extension helps capture screenshots, notes, and bugs during exploratory sessions.

## **7. Automated Testing Integration**

Automated testing means executing test cases using scripts and testing frameworks instead of manually performing every testing step.

Azure DevOps supports automated testing through Azure Pipelines.

Common testing frameworks include:

- JUnit – Java applications.
- TestNG – Java applications.
- NUnit – .NET applications.
- xUnit – .NET and other supported environments.
- pytest – Python applications.
- Selenium – Browser automation.
- Playwright – Browser automation.
- Cypress – Frontend testing.

### **How automated testing works in Azure DevOps**

**Developer pushes code**

Git / Azure Repos

**Azure Pipeline starts**

Build and compile application

**Automated test execution**

JUnit / TestNG / Selenium / pytest

**Publish test results**

PublishTestResults task

**Review results**

Pipeline summary and test reports

### **Example: Azure Pipeline with Maven and JUnit**

For a Java application, Maven can execute JUnit tests and generate test result XML files.

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: Maven@4
    displayName: Build and run unit tests
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean test package'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      javaHomeOption: 'JDKVersion'
      jdkVersionOption: '1.17'
```

**Explanation:**

- `trigger`: Starts the pipeline when code is pushed to main.
- `pool`: Uses an Ubuntu Microsoft-hosted agent.
- `Maven@4`: Executes Maven commands.
- `clean test package`: Cleans, executes tests, and packages the application.
- `publishJUnitResults`: Publishes JUnit test results.
- `testResultsFiles`: Specifies the JUnit XML result files.

### **Example: Publish test results separately**

If the testing framework generates JUnit XML files, you can publish them using:

```
- task: PublishTestResults@2
  displayName: Publish JUnit Test Results
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    failTaskOnFailedTests: true
    testRunTitle: 'Java Unit Test Results'
```

**Important parameters:**

| Parameter             | Purpose                                                |
| --------------------- | ------------------------------------------------------ |
| testResultsFormat     | Specifies JUnit, NUnit, VSTest, etc.                   |
| testResultsFiles      | Location of test result files                          |
| failTaskOnFailedTests | Fails the task if tests fail                           |
| testRunTitle          | Name displayed for the test run                        |
| condition             | Allows publishing results even when earlier steps fail |

### **How Azure Test Plans and Azure Pipelines work together**

- Azure Test Plans manages manual test cases and testing activities.
- Azure Pipelines executes automated tests.
- Test results are published to Azure DevOps.
- The team reviews results to identify failures.
- Bugs can be created and linked to work items.
- Release approvals and pipeline conditions can use test outcomes as quality gates.

**Interview question: How do you integrate automated testing with Azure DevOps?**

I integrate automated testing with Azure Pipelines using frameworks such as JUnit, TestNG, Selenium, or pytest. The pipeline builds the application, executes automated test scripts, generates test result files, and publishes them using the PublishTestResults task. The team can review the results in the pipeline summary and use test failures as a quality gate before deployment.

## **8. Test Results**

Test results represent the outcome of executing test cases, either manually or through automation.

They help teams understand whether application functionality is working correctly.

### **Common test result statuses**

| Status         | Meaning                                    |
| -------------- | ------------------------------------------ |
| Passed         | Test executed successfully                 |
| Failed         | Actual result differs from expected result |
| Blocked        | Test cannot be executed                    |
| Not Applicable | Test is not relevant                       |
| Not Executed   | Test has not been executed                 |

### **Example**

After executing 200 test cases:

- 180 passed.
- 10 failed.
- 5 blocked.
- 5 not executed.

The QA team can investigate the 10 failures and create bugs for the defects.

### **Where can you view test results?**

In Azure DevOps, automated test results can be viewed in the pipeline's test results summary and test run details.

Manual execution results can be reviewed through Test Plans and the associated test runs.

### **What information do test results contain?**

- Test case name.
- Execution status.
- Test duration.
- Error messages.
- Failure details.
- Screenshots and attachments.
- Associated bugs.
- Execution history.

### **Why are test results important?**

- Help identify defects.
- Validate application functionality.
- Support release decisions.
- Track testing progress.
- Provide evidence of testing.
- Help developers troubleshoot failures.

## **9. Test Reporting**

Test reporting is the process of collecting, analyzing, and presenting testing information.

It helps project managers, developers, QA engineers, and DevOps engineers understand application quality and testing progress.

### **Important test metrics**

**1. Test Execution Percentage**

Measures how many test cases have been executed.

\\[ \text{Execution \\%} = \frac{\text{Executed Tests}}{\text{Total Tests}}\times100 \\]

**2. Pass Percentage**

Measures the percentage of executed tests that passed.

\\[ \text{Pass \\%} = \frac{\text{Passed Tests}}{\text{Executed Tests}}\times100 \\]

**3. Failure Percentage**

\\[ \text{Failure \\%} = \frac{\text{Failed Tests}}{\text{Executed Tests}}\times100 \\]

### **Example test report**

Suppose the QA team executes 100 test cases.

**Application Testing Summary**

# **85**

Passed

# **10**

Failed

# **5**

Blocked

# **100**

Total Tests

**Test distribution**

85% Passed

10% Failed

5% Blocked

**Execution percentage**\
**100%**

**Pass percentage**\
**85%**

**Failure percentage**\
**10%**

### **Test reporting in Azure DevOps**

Azure DevOps provides different ways to review test information:

- Test Plans – Test case execution and manual test results.
- Pipeline Test Results – Automated test execution results.
- Test Runs – Detailed execution history.
- Dashboards – Testing progress and quality metrics.
- Analytics and reporting – Historical trends and project-level insights, depending on available configuration and permissions.

### **Why is test reporting important?**

- Provides visibility into application quality.
- Helps identify high-defect areas.
- Tracks testing progress.
- Supports release readiness decisions.
- Helps management understand testing status.
- Provides historical testing information.

**Interview question: What is test reporting?**

Test reporting is the process of collecting and presenting test execution results, pass/fail percentages, defects, and testing progress. In Azure DevOps, we can review manual test results in Test Plans and automated test results in pipeline summaries and dashboards.

# **10. Real-Time Project Scenario – Azure Test Plans**

Consider a Java-based banking application deployed on Azure Kubernetes Service (AKS).

The application contains:

- Login service
- Account service
- Fund transfer service
- Transaction history service

The team uses Azure DevOps for project management, source control, CI/CD, and testing.

### **Project workflow**

**Step 1: Development**

Developers write Java code and push it to Azure Repos.

**Step 2: Build**

Azure Pipelines triggers automatically and builds the application using Maven.

**Step 3: Automated Testing**

JUnit and TestNG execute unit and integration tests.

**Step 4: Publish Test Results**

The pipeline publishes JUnit XML test results using `PublishTestResults@2`.

**Step 5: Manual Testing**

The QA team uses Azure Test Plans to create test cases for login, account balance, fund transfers, and transaction history.

**Step 6: Exploratory Testing**

Testers explore application functionality and identify unexpected issues.

**Step 7: Bug Tracking**

If a test fails, the QA team creates a bug in Azure Boards and links it to the test case.

**Step 8: Deployment Decision**

The team reviews test results and applies release quality gates before deploying the application to AKS.

### **Architecture**

**Azure Repos**

Source code management

**Azure Pipelines**

Build and CI/CD

**Testing**

**Automated Testing**

JUnit / TestNG

**Manual Testing**

Azure Test Plans

**Test Results and Bug Tracking**

Azure Test Plans + Azure Boards

**Deployment to AKS**

After required quality checks

# **11. Important Interview Questions and Answers**

**Q1. What is Azure Test Plans?**

Azure Test Plans is a testing management service in Azure DevOps used to create test plans, manage test cases, organize test suites, execute manual tests, perform exploratory testing, and track test results.

**Q2. What is the difference between manual and automated testing?**

Manual testing is performed by testers without automation scripts. Automated testing uses scripts and frameworks such as Selenium, JUnit, and TestNG to execute tests automatically.

**Q3. What is a test case?**

A test case is a set of predefined steps, input values, and expected results used to verify a particular application functionality.

**Q4. What is a test suite?**

A test suite is a collection of related test cases organized based on functionality, requirements, or testing objectives.

**Q5. What is a test plan?**

A test plan defines the overall testing scope and organizes testing activities. It can contain multiple test suites and associated test cases.

**Q6. What is a test run?**

A test run represents the execution of one or more test cases. It records their execution status and results.

**Q7. What is exploratory testing?**

Exploratory testing is an approach where testers explore application functionality without strictly following predefined test cases to identify unexpected defects.

**Q8. How do you integrate JUnit with Azure Pipelines?**

I configure Maven to execute JUnit tests during the build process. Maven generates XML test reports, and I publish those reports using the Maven task or `PublishTestResults@2` task.

**Q9. What happens when automated tests fail in Azure Pipelines?**

The pipeline can be configured to fail when tests fail. The test results are published, developers investigate the failures, fix the issues, and rerun the pipeline.

**Q10. What is the purpose of PublishTestResults task?**

`PublishTestResults@2` publishes automated test results to Azure DevOps so developers and QA engineers can review test execution status, failures, and reports.

**Q11. What is the difference between Azure Test Plans and Azure Pipelines?**

Azure Test Plans is mainly used to manage testing activities, test cases, and manual test execution. Azure Pipelines automates build, testing, and deployment workflows, including automated test execution.

**Q12. Can we integrate Selenium with Azure DevOps?**

Yes. Selenium tests can be executed through Azure Pipelines using the required browser drivers, test framework, and build configuration. Test results can then be published to Azure DevOps.

**Q13. How do you decide whether an application is ready for production?**

I review automated test results, manual test execution status, critical defects, security and quality checks, and release approvals. Deployment should proceed only when the required release criteria are satisfied.

**Q14. What is regression testing?**

Regression testing verifies that recent code changes have not affected existing application functionality.

**Q15. What is the difference between a test result and a test report?**

A test result represents the outcome of an individual test execution. A test report summarizes multiple results and provides metrics such as pass percentage, failure percentage, and testing progress.

# **12. Important Points to Remember for Interviews**

| Topic                 | Key point                          |
| --------------------- | ---------------------------------- |
| Azure Test Plans      | Testing management                 |
| Manual Testing        | Human-executed testing             |
| Test Cases            | Individual testing scenarios       |
| Test Suites           | Collection of test cases           |
| Test Runs             | Execution of test cases            |
| Exploratory Testing   | Unscripted application exploration |
| Automated Testing     | Script-based testing               |
| JUnit                 | Java testing framework             |
| Selenium              | Browser automation                 |
| PublishTestResults\@2 | Publishes automated test results   |
| Azure Boards          | Bug and work-item tracking         |
| Test Reporting        | Testing metrics and progress       |

**Most important for a DevOps Engineer with 3 years of experience:**

Focus particularly on automated testing integration, Maven/JUnit, `PublishTestResults@2`, pipeline failure handling, test result publishing, and quality gates. You should understand manual test plans and test suites as well, but you are more likely to work directly with automated testing and CI/CD integration in a DevOps role.

Next, you can study **13. Azure DevOps Security and Best Practices**.
