Index
---
A) 129. Why TestNG and Its Advantages <br>
B) 130. Running testcases in TestNG with out Java compiler <br>
C) 131. Importance of xml file in Testng configuration <br>
D) 132. Prioritizing the Testcases with TestNG <br>
E) 133. Include and Exclude Mechanism to control testcases <br>
F) 134. Executing the Testcases at Package level with regex <br> 
G) 135. TestNg Annotations part - 1 <br> 
H) 136. TestNG Annotations part - 2 <br>
I) 137. Usage of Groups functionality in TestNG <br>
J) 138. Annotations helper attributes with examples <br>
K) 139. Parameterising from TestNG xml file <br>
L) 140. DataProvider Annotation -Parameterizing Testcases - 1 <br>
M) 141. DataProvider Annotation -Parameterizing Testcases-2 <br>
N) 142. Listeners Interface in TestNG framework <br>
O) 143. Running Tests in parallel and generating Reports <br>
P) 144. TestNg code download <br>

----

# 129. Why TestNG and Its Advantages
---

<html><head></head><body>
<h2>What is TestNG?</h2>
<p><strong>TestNG</strong> (Test Next Generation) is a <strong>testing framework</strong> inspired by JUnit and NUnit but with enhanced features that support:</p>
<ul>
<li>
<p>Flexible test configuration</p>
</li>
<li>
<p>Powerful annotations</p>
</li>
<li>
<p>Grouping and prioritization of test cases</p>
</li>
<li>
<p>Data-driven testing (parameterization)</p>
</li>
<li>
<p>Parallel test execution</p>
</li>
</ul>
<p>It is a <strong>core component</strong> in building robust, scalable test automation frameworks in Java-based projects.</p>
<hr>
<h2>Why Use TestNG?</h2>
<h3>Control Over Test Execution</h3>
<p>You can easily define:</p>
<ul>
<li>
<p><strong>Pre-requisite</strong> test cases (e.g., login before dashboard access)</p>
</li>
<li>
<p><strong>Post-conditions</strong> (e.g., logout after all tests)</p>
</li>
<li>
<p><strong>Execution order and dependencies</strong></p>
</li>
</ul>
<h4>Real-time Example:</h4>
<p>Let’s say you want to test the flow of an online store checkout:</p>
<pre><code class="language-java">@Test
public void loginTest() { ... }

@Test(dependsOnMethods = {"loginTest"})
public void addToCartTest() { ... }

@Test(dependsOnMethods = {"addToCartTest"})
public void checkoutTest() { ... }
</code></pre>
<p>This ensures that <code inline="">checkoutTest()</code> will only run if <code inline="">addToCartTest()</code> passes, which in turn depends on <code inline="">loginTest()</code>.</p>
<h3>Selective Execution (e.g., Smoke/Regression)</h3>
<p>Out of 500 test cases, you might only need to run 40 smoke tests. With TestNG, this is easy using <strong>groups</strong>.</p>
<h4>Real-time Example:</h4>
<pre><code class="language-java">@Test(groups = {"smoke"})
public void loginTest() { ... }

@Test(groups = {"smoke", "regression"})
public void homepageTest() { ... }
</code></pre>
<p>In your <code inline="">testng.xml</code>, you can specify:</p>
<pre><code class="language-xml">&lt;groups&gt;
    &lt;run&gt;
        &lt;include name="smoke"/&gt;
    &lt;/run&gt;
&lt;/groups&gt;
</code></pre>
<h3>Data-driven Testing</h3>
<p>Using <code inline="">@DataProvider</code>, you can run a test with multiple sets of data.</p>
<h4>Real-time Example:</h4>
<pre><code class="language-java">@DataProvider(name = "loginData")
public Object[][] dataProviderMethod() {
    return new Object[][] { {"user1", "pass1"}, {"user2", "pass2"} };
}

@Test(dataProvider = "loginData")
public void testLogin(String username, String password) {
    // test logic here
}
</code></pre>
<hr>
<h2>Installing TestNG in Eclipse</h2>
<h3>Step-by-Step Installation:</h3>
<ol>
<li>
<p>Go to <strong>Eclipse</strong> → <code inline="">Help</code> → <code inline="">Eclipse Marketplace</code></p>
<br /> 
<img width="200" height="350" alt="image" src="https://github.com/user-attachments/assets/08d66a31-0156-48aa-93ae-510db157e453" />
</li>
<li>
<p>Search: <code inline="">TestNG</code></p> <br /> 
<img width="300" height="450" alt="image" src="https://github.com/user-attachments/assets/3e2a614b-c5d3-4cd7-a6d1-50f984b799ea" />
</li>
<li>
<p>Click <strong>Install</strong> on <code inline="">TestNG for Eclipse</code></p>
</li>
<li>
<p>Accept license → Next → Finish</p>
</li>
<li>
<p>Restart Eclipse</p>
</li>
</ol>
<h3>Verify Installation:</h3>
<ul>
<li> 
<p>Go to <code inline="">Window</code> → <code inline="">Preferences</code></p> <br /> 
<img width="226" height="362" alt="image" src="https://github.com/user-attachments/assets/9966ca99-99d8-4bf9-be62-85169b11ef9d" />
</li>
<li>
<p>Type <code inline="">TestNG</code> in the search box</p> <br /> 
<img width="562" height="390" alt="image" src="https://github.com/user-attachments/assets/98fde67c-588b-4307-a8af-41fe615b5c5a" />
</li>
<li>
<p>If visible, TestNG is successfully installed</p>
</li>
</ul>
<hr>
<h2>Summary</h2>

Feature | Benefit
-- | --
Control test dependencies | Define clear flow of test execution
Grouping | Run only relevant tests (e.g., smoke, regression)
Data-driven testing | Minimize code duplication with @DataProvider
Easily configurable | XML and annotation-based execution


<hr>
<h2>Next Step:</h2>
<p>Start creating your TestNG project (e.g., <code inline="">TestNGTutorial</code>) and implement above concepts with real examples.</p>
<p>Stay tuned for detailed tutorials on annotations, suite/test configurations, listeners, assertions, and more!</p></body></html>

---

# 130. Running testcases in TestNG with out Java compiler
---
<html><head></head><body>
<h2>Setting Up a TestNG Project</h2>
<h3>Step-by-Step:</h3>
<ol>
<li>
<p><strong>Create a new Java project</strong> in Eclipse:</p>
<ul>
<li>
<p>Name it <code inline="">TestNGTutorial</code> (or any meaningful name).</p>
</li>
</ul>
</li>
<li>
<p><strong>Right-click on <code inline="">src</code> → New → Package</strong></p>
<ul>
<li>
<p>You can name it something like <code inline="">testPackage</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Right-click the package → New → Class</strong></p>
<ul>
<li>
<p>Name it <code inline="">Day1BasicTest</code> (or anything else you prefer).</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Java vs TestNG: Key Difference</h2>
<p>In Java, every executable program requires the following:</p>
<pre><code class="language-java">public static void main(String[] args) {
    // code here
}
</code></pre>
<p>However, with <strong>TestNG</strong>, we no longer need a <code inline="">main()</code> method. Instead, we use annotations like <code inline="">@Test</code> to mark methods as test cases.</p>
<hr>
<h2>Writing a Basic TestNG Test</h2>
<h3>Java Style (Traditional)</h3>
<pre><code class="language-java">public class JavaTest {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
</code></pre>
<h3>TestNG Style</h3><a href='https://github.com/rohitkrbhardwaj09/Selenium_ByRahulShetty/blob/main/src/test/java/section_016/Day1.java'>Find Code</a>
<pre><code class="language-java">import org.testng.annotations.Test;

public class Day1BasicTest {

    @Test
    public void demo() {
        System.out.println("Hello from TestNG");
    }
}
</code></pre>
<h3>Key Notes:</h3>
<ul>
<li>
<p>The <code inline="">@Test</code> annotation identifies this method as a <strong>test case</strong>.</p>
</li>
<li>
<p>No need for <code inline="">public static void main(...)</code>.</p>
</li>
<li>
<p>When you <strong>right-click → Run As</strong>, you'll see an option: <strong>TestNG Test</strong> instead of Java Application.</p>
</li>
</ul>
<hr>
<h2>Understanding Output</h2>
<p>When you run the above TestNG test:</p>
<pre><code>PASSED: demo

===============================================
    Default test
    Tests run: 1, Failures: 0, Skips: 0
===============================================
</code></pre>
<p>This structured output makes it easier to:</p>
<ul>
<li>
<p>Track pass/fail status</p>
</li>
<li>
<p>Identify which test method ran</p>
</li>
<li>
<p>Summarize all results in a formatted report</p>
</li>
</ul>
<hr>
<h2>Common Errors</h2>
<ul>
<li>
<p>If you forget to add <code inline="">@Test</code>, the method won't be recognized as a test case.</p>
</li>
<li>
<p>If TestNG is not installed, <code inline="">@Test</code> will not be imported.</p>
</li>
</ul>
<h3>Fix:</h3>
<ul>
<li>
<p>Hover over <code inline="">@Test</code> → Click <code inline="">Add TestNG Library</code></p>
</li>
<li>
<p>Then import the annotation: <code inline="">import org.testng.annotations.Test;</code></p>
</li>
</ul>
<hr>
<h2>Summary</h2>

Concept | Details
-- | --
TestNG vs Java | No need for main() in TestNG
@Test annotation | Marks a method as a test case
Output | Clean and structured results with pass/fail info
Execution | Run test using TestNG Test option


<hr>
<h2>Next Up</h2>
<p>In the next lesson, you’ll learn to <strong>run TestNG tests using XML configuration</strong>, enabling you to manage multiple test classes and groups from a single file—a critical step for building real-time automation frameworks.</p></body></html>

--- 

# 131. Importance of xml file in Testng configuration
---

<html><head></head><body>
<h2>Writing Multiple Tests in a Single Class</h2>
<p>Unlike Java, where each test typically resides in its own <code inline="">main()</code> method or separate class, <strong>TestNG allows you to define multiple test cases within a single class file</strong> using the <code inline="">@Test</code> annotation.</p>
<h3>Example:</h3>
<pre><code class="language-java">import org.testng.annotations.Test;

public class Day1 {

    @Test
    public void demoTest() {
        System.out.println("Hello");
    }

    @Test
    public void secondTest() {
        System.out.println("Bye");
    }
}
</code></pre>
<p>Each method annotated with <code inline="">@Test</code> is treated as an independent test case. When you run this class, TestNG generates structured output showing both test cases:</p>
<pre><code>PASSED: demoTest
PASSED: secondTest

===============================================
    Default test
    Tests run: 2, Failures: 0, Skips: 0
===============================================
</code></pre>
<p>You also get a <strong>graphical result summary</strong> and <strong>method-level breakdown</strong> in the Eclipse IDE.</p>
<hr>
<h2>TestNG XML File - Heart of Framework Execution</h2>
<p>Instead of running tests individually via right-click, you can use a <strong>TestNG XML file</strong> to organize and execute tests in bulk.</p>
<h3>Creating XML File in Eclipse:</h3>
<ol>
<li>
<p>Right-click on your project → <code inline="">TestNG</code> → <code inline="">Convert to TestNG</code></p>
</li>
<li>
<p>Click <strong>Next</strong> → Finish</p>
</li>
<li>
<p>A file <code inline="">testng.xml</code> is generated in your project root</p>
</li>
</ol>
<hr>
<h2>XML Hierarchy Explained</h2>
<pre><code class="language-xml">&lt;suite name="LoanDepartment"&gt;
    &lt;test name="PersonalLoanModule"&gt;
        &lt;classes&gt;
            &lt;class name="test.Day1"/&gt;
            &lt;class name="test.Day2"/&gt;
        &lt;/classes&gt;
    &lt;/test&gt;
&lt;/suite&gt;
</code></pre>
<h3>Breakdown:</h3>

Tag | Meaning
-- | --
<suite> | High-level grouping (e.g., Loan Department)
<test> | Logical module (e.g., Personal Loan)
<classes> | Group of test classes under that module
<class> | Full class path to your test file (e.g., packageName.ClassName)


<hr>

### Program Links in Repo
1. <a href="https://github.com/rohitkrbhardwaj09/Selenium_ByRahulShetty/blob/main/src/test/java/section_016/Day1.java">Day 1</a>
2. <a href="https://github.com/rohitkrbhardwaj09/Selenium_ByRahulShetty/blob/main/src/test/java/section_016/Day2.java">Day 2</a>
3. <a href="https://github.com/rohitkrbhardwaj09/Selenium_ByRahulShetty/blob/main/testng.xml">testng.xml</a>

---

# 132. Prioritizing the Testcases with TestNG

### Objective

Learn how to segregate test cases by modules (e.g., Car Loan, Home Loan) and control their execution using TestNG XML.

---

### Concept Covered

* Creating multiple test cases
* Organizing tests by modules
* Using TestNG XML to control execution
* Switching modules on/off using XML

---

### Sample Scenario

Imagine you're working in a **Loan Department**:

* **Modules**:

  * Car Loan
  * Home Loan
  * Personal Loan

#### Step 1: Create Sample Test Methods (Without Real Code)

**[Day3.java](https://github.com/rohitkrbhardwaj09/Selenium_ByRahulShetty/blob/main/src/test/java/section_016/Day3.java)**
```java
@Test
public void webLoginCarLoan() {
    System.out.println("Web Login Car Loan");
}

@Test
public void mobileLoginCarLoan() {
    System.out.println("Mobile Login Car Loan");
}

@Test
public void apiLoginCarLoan() {
    System.out.println("API Login Car Loan");
}
```

Similarly, for **Home Loan** in a different class:

**[Day4.java](https://github.com/rohitkrbhardwaj09/Selenium_ByRahulShetty/blob/main/src/test/java/section_016/Day4.java)**
```java
@Test
public void webLoginHomeLoan() {
    System.out.println("Web Login Home Loan");
}

@Test
public void mobileLoginHomeLoan() {
    System.out.println("Mobile Login Home Loan");
}

@Test
public void apiLoginHomeLoan() {
    System.out.println("API Login Home Loan");
}
```

---

### Step 2: Organize Tests in XML ([testng.xml](https://github.com/rohitkrbhardwaj09/Selenium_ByRahulShetty/blob/main/testng.xml))

```xml
<suite name="AllLoanTests">
  <test name="CarLoan">
    <classes>
      <class name="test.Day3"/>
    </classes>
  </test>

  <test name="HomeLoan">
    <classes>
      <class name="test.Day4"/>
    </classes>
  </test>
</suite>
```

### Execution Control

* **To run only Car Loan tests:** Remove or comment out Home Loan `<test>` tag.
* **To run everything:** Include all module `<test>` tags.
* **To isolate modules in real-time:** Helps in real-world scenarios where clients want to run only affected modules.

---

### Why Use XML for Segregation?

* Easier to manage large-scale projects with hundreds of test cases
* Turn modules ON/OFF like a switch
* Prevent accidental execution of unnecessary tests

---

### Important Notes

* Always use full qualified class names in `<class name="...">`
* Grouping by `<test>` lets you manage logical modules
* Avoid hardcoding test logic in one file for better maintainability

---

### Coming Next

* How to **skip selected test methods** within a class while executing others.
* Method-level control using attributes or annotations in TestNG XML.

---

> **Tip:** Learn to modularize first. Automation frameworks are best when flexible and scalable. XML-based configuration is the first step toward that.

