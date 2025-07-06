# TestNG

- Importance of TestNG

- Installation and Configuration in Eclipse

- TestNG XML File Importance

- Controlling Test case executions from TestNG XML File

- Include Exclude Mechanism

- Understanding TestNG Annotations

- Groups

- Data Provider Annotation

- Annotation helper attribute


***

# TestNG - Introduction and Installation

## Why TestNG?

TestNG (Test Next Generation) is a powerful testing framework inspired by JUnit and NUnit but introduces new functionalities to make test automation more efficient and flexible.

### Importance in Framework Development:

* TestNG is a key component when building a framework from scratch.
* It provides **complete control over test case execution**.
* Helps in **grouping**, **prioritizing**, and **managing** test cases efficiently.
* Enables **parameterization**, **data-driven testing**, and **dependent test execution**.
* It is often referred to as a **testing framework** because of its wide range of features.

### Key Features:

* Define pre-requisite test cases using dependencies.
* Selectively run specific test groups (e.g., only smoke tests out of 500 total).
* Organize and group test cases easily.
* Execute tests in desired order and configure pre/post conditions.
* Run a test with multiple sets of data via parameterization.
* Integration with external data sources for test inputs.

---

## Installation and Configuration in Eclipse

### Step-by-Step Guide to Install TestNG Plugin:

1. **Open Eclipse**.
2. Navigate to: `Help` > `Eclipse Marketplace`.
3. In the **Find** search box, type `TestNG` and press Enter.
4. Locate **"TestNG for Eclipse"** from the results.
5. Click **Install**.
6. Follow the on-screen instructions: Click **Next** > Accept the agreement > Click **Finish**.
7. Installation will begin (progress will be shown).
8. If prompted with a warning, click **Install Anyway**.
9. Once done, Eclipse will prompt to **restart**. Click **Restart Now**.

### Verifying Installation:

1. Go to: `Window` > `Preferences`.
2. In the **Type Filter Text** box, type `TestNG`.
3. If TestNG appears in the list, the plugin is installed successfully.

> If TestNG is not visible after restarting, the installation may have failed. Repeat the steps to reinstall.

---

Once TestNG is successfully installed, you can start creating a TestNG project and explore its features in depth. In the upcoming lessons, real-time examples will be used to demonstrate all the important features of TestNG.

---

**Next Step:** Create a project (e.g., `TestNGTutorial`) and begin hands-on learning with real-time implementation.

Stay tuned for the next lecture!
