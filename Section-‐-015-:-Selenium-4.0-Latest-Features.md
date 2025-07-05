# (122 + 123) Selenium 4 Relative Locators — Detailed Notes & Enhanced Code Example

---

## Instructor Explanation Summary

### Introduction to Relative Locators
- Introduced in Selenium 4 to simplify locating elements relative to others.
- Supported only for locating by **tag name**.
- Useful for scenarios where elements don't have unique attributes but have spatial relationships with uniquely identifiable elements.

### Key Relative Locator Methods
- `.above(WebElement referenceElement)`
- `.below(WebElement referenceElement)`
- `.toLeftOf(WebElement referenceElement)`
- `.toRightOf(WebElement referenceElement)`
- `.near(WebElement referenceElement)` (not shown here but also supported)

---

### Practical Examples Explained

#### 1. Find Label Above an Input Box
- Locate a unique input box (e.g., name input).
- Use relative locator to find the label **above** it.
- Retrieve and print the label text.

#### 2. Click Input Below a Label
- Locate a label element (e.g., "Date of Birth").
- Use `.below()` to find the input element below this label.
- Note: If the target element is inside a flex container, `.below()` may skip it due to Selenium's limitation with flex elements and instead interact with the next matching element below.

#### 3. Select Checkbox to the Left of Label
- Locate a label by XPath with text "Check me out if you Love IceCreams!".
- Use `.toLeftOf()` to find and click the checkbox input to the left of this label.

#### 4. Get Label Text to the Right of Radio Button
- Locate radio button by unique ID.
- Use `.toRightOf()` to find the label on its right.
- Print the label text.

---

## Important Notes
- Always import relative locator package:  
  `import static org.openqa.selenium.support.locators.RelativeLocator.*;`
- First capture a unique reference element, then find relative element using tag name.
- Relative locators work best with normal HTML; flex layouts may cause unexpected behavior.
- These locators improve readability and maintainability over complex XPath traversals.

---

# Enhanced Code with Scenarios, Test Cases & Objectives

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

import static org.openqa.selenium.support.locators.RelativeLocator.*;

public class RelativeLocatorsDemo {

    public static void main(String[] args) {

        // Objective:
        // Demonstrate usage of Selenium 4 relative locators to:
        // - Retrieve label text above an input field
        // - Click input field below a label
        // - Select checkbox left of a label
        // - Retrieve label text right of a radio button

        // Setup Chrome driver (update path as needed)
        System.setProperty("webdriver.chrome.driver", "/Users/rahulshetty/Documents/chromedriver");

        WebDriver driver = new ChromeDriver();

        try {
            driver.get("https://rahulshettyacademy.com/angularpractice/");

            // 1. Find label above 'name' input box and print text
            WebElement nameInputBox = driver.findElement(By.cssSelector("[name='name']"));
            String nameLabel = driver.findElement(with(By.tagName("label")).above(nameInputBox)).getText();
            System.out.println("Label above name input: " + nameLabel);

            // 2. Click input box below 'Date of Birth' label
            WebElement dateOfBirthLabel = driver.findElement(By.cssSelector("[for='dateofBirth']"));
            // Note: May skip flex elements and select next input below
            driver.findElement(with(By.tagName("input")).below(dateOfBirthLabel)).click();

            // 3. Select checkbox to the left of 'Love IceCreams' label
            WebElement iceCreamLabel = driver.findElement(By.xpath("//label[text()='Check me out if you Love IceCreams!']"));
            WebElement iceCreamCheckbox = driver.findElement(with(By.tagName("input")).toLeftOf(iceCreamLabel));
            iceCreamCheckbox.click();

            // 4. Print label text to the right of radio button with id 'inlineRadio1'
            WebElement radioButton = driver.findElement(By.id("inlineRadio1"));
            String radioLabel = driver.findElement(with(By.tagName("label")).toRightOf(radioButton)).getText();
            System.out.println("Label to the right of radio button: " + radioLabel);

            // Test cases validations (simple console output)
            System.out.println("\n--- Test Case Results ---");
            if ("Name".equalsIgnoreCase(nameLabel.trim())) {
                System.out.println("Test 1 Passed: Correct label above name input.");
            } else {
                System.out.println("Test 1 Failed");
            }

            if (iceCreamCheckbox.isSelected()) {
                System.out.println("Test 2 Passed: Checkbox left of label is selected.");
            } else {
                System.out.println("Test 2 Failed");
            }

            if ("Student".equalsIgnoreCase(radioLabel.trim())) {
                System.out.println("Test 3 Passed: Correct label right of radio button.");
            } else {
                System.out.println("Test 3 Failed");
            }

            // Note: Clicking input below date of birth label is demonstrated, but
            // no direct assertion since flex elements may interfere.

        } finally {
            // Cleanup
            driver.quit();
        }
    }
}
```

### Summary
- Relative locators in Selenium 4 allow more intuitive, spatial element location.

- Improves test robustness and readability.

- Essential for UI elements lacking unique IDs or attributes.

- Remember limitations with flexbox or dynamic UI frameworks.

--- 

# 125. Invoking Multiple Windows/Tabs from Selenium
### 📌 Feature Introduction
- Feature Name: `driver.switchTo().newWindow(WindowType.TAB/WINDOW)`

- Available from: Selenium 4+

- Purpose: Work across multiple websites or browser contexts in the same test without interrupting the original flow.

- Use Case Example: Fetching data from another application (e.g., a course title) and using it in the current one (e.g., filling a form).

### 🧪 Scenario Explained
**Objective:**
> Fill the "Name" field on page A using the first course title from page B.

**Steps:**
1. Open https://rahulshettyacademy.com/angularpractice/

2. Open a new tab

3. Navigate to https://rahulshettyacademy.com/

4. Extract first course title

5. Switch back to the first tab

6. Paste the course title into the "Name" input box

### 🚀 Implementation Breakdown
**Step 1: Open Main Page (Parent Window)**
```java
driver.get("https://rahulshettyacademy.com/angularpractice/");
String parentWindow = driver.getWindowHandle(); // Save handle
```

**Step 2: Open New Tab or Window**
```java
driver.switchTo().newWindow(WindowType.TAB); // or WindowType.WINDOW
```
> 🔹 This opens a new blank tab. But Selenium’s control is still in the parent window.

**Step 3: Switch Control to New Tab**
```java
Set<String> handles = driver.getWindowHandles();
for(String handle : handles) {
    if (!handle.equals(parentWindow)) {
        driver.switchTo().window(handle); // Move to new tab
    }
}
```

Code: 
```java
// File: MultipleWindowEnhanced.java

package section_015;

import java.util.List;
import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.WindowType;
import org.openqa.selenium.chrome.ChromeDriver;

import io.github.bonigarcia.wdm.WebDriverManager;

public class MultipleWindowEnhanced {

    public static void main(String[] args) {

        // ===============================
        // Objective:
        // ===============================
        // Automate a real-world test case using Selenium 4's multiple window/tab feature:
        // 1. Open https://rahulshettyacademy.com/angularpractice/
        // 2. Open a new TAB and navigate to https://rahulshettyacademy.com
        // 3. Fetch the title of the first available course
        // 4. Switch back to the original page and input this course name into the "name" field

        // ===============================
        // Step 1: Setup Chrome WebDriver
        // ===============================
        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver();

        try {
            // Step 2: Navigate to the main page (parent window)
            driver.get("https://rahulshettyacademy.com/angularpractice/");
            String parentWindow = driver.getWindowHandle(); // Store parent window handle

            // Step 3: Open a new tab and switch to it
            driver.switchTo().newWindow(WindowType.TAB);

            // Step 4: Navigate to the homepage in the new tab
            driver.get("https://rahulshettyacademy.com");

            // Step 5: Locate the first course card using common CSS selector
            List<WebElement> courses = driver.findElements(By.cssSelector("#courses-block .inner-box"));
            WebElement firstCourse = courses.get(0); // First course is at index 0

            // Step 6: Extract course title text
            String courseName = firstCourse.findElement(By.tagName("h2")).getText();

            // Step 7: Switch back to the parent/original window
            driver.switchTo().window(parentWindow);

            // Step 8: Input the course name into the "name" field on the form
            driver.findElement(By.cssSelector("input[name='name']")).sendKeys(courseName);

            // Step 9 (Optional): Keep browser open for verification
            Thread.sleep(3000);

        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            // Step 10: Close all browser windows
            driver.quit();
        }
    }
}
```

## ✅ Summary of Key Methods

Method | Purpose
-- | --
driver.switchTo().newWindow(WindowType.TAB) | Opens new tab
driver.getWindowHandle() | Get current window handle
driver.getWindowHandles() | Get all open window handles
driver.switchTo().window(handle) | Switch to desired tab/window
driver.findElement(...) | Locate element
sendKeys() / getText() | Read/write to input field or label

### ⚠️ Important Notes
- The driver doesn't automatically switch to the new tab; you must switch it manually using switchTo().window(...).

- Handle windows using Set<String> and Iterator if needed for sequential access.

- Always validate elements in ChroPath/DevTools to confirm the correct index/locator.

- The first visible element might be at index 1 if index 0 is hidden/invisible.

## 🧹 Good Practices
- Always store your parent window handle before opening a new one.

- Use explicit waits in real-world cases for stable behavior.

- Use driver.quit() in finally block to clean up sessions.

---

# 126. Taking WebElement Partial Screenshot with Selenium
### Overview
Selenium 4 introduced a powerful feature to capture partial screenshots — i.e., screenshots of specific WebElements instead of the full page.

This is useful for debugging, verifying UI data entry, or logging test failures when using remote execution (e.g., cloud VMs, Dockerized containers).

### Use Case
**Scenario:**

You autofill the "Name" input field with the first course name fetched from another website, and you want to capture a screenshot of just that input box to confirm the correct value is entered.

## 🆕 Feature Introduced in Selenium 4
- ✅ `WebElement.getScreenshotAs(OutputType.FILE)`
 - Captures only the specified element.
 - Returns a temporary File object.
 - Must be copied to a permanent location to retain.

### How to Implement It (Steps)
**Step 1: Locate the WebElement**
```java
WebElement name = driver.findElement(By.cssSelector("input[name='name']"));
```

**Step 2: Send Value to the WebElement**
```java
name.sendKeys(courseName);
```

**Step 3: Capture Element Screenshot**
```java
File file = name.getScreenshotAs(OutputType.FILE);
```

**Step 4: Copy Screenshot to Disk**
```java
FileUtils.copyFile(file, new File("logo.png"));
```

### Required Dependency
- Apache Commons IO for `FileUtils`
```java
<!-- Maven dependency -->
<dependency>
  <groupId>commons-io</groupId>
  <artifactId>commons-io</artifactId>
  <version>2.11.0</version> <!-- or latest -->
</dependency>
```

> 🔄 If not using Maven, download manually and add the JAR to your classpath.

### 📂 Complete Code Snippet
```java
WebElement name = driver.findElement(By.cssSelector("input[name='name']"));
name.sendKeys(courseName);  // Fill the fetched course name

// Take screenshot of that specific WebElement
File file = name.getScreenshotAs(OutputType.FILE);

// Save the screenshot as a file in the project root directory
FileUtils.copyFile(file, new File("logo.png"));
```

### 🧠 Why Use Element-Level Screenshot?

Scenario | Benefit
-- | --
Test running on headless/cloud | Can’t see UI - screenshot gives visual evidence
Field-specific verification | Confirm correct values entered
Debug test failure | Capture only the failed component
Element styling validation | Snapshot helps check CSS rendering issues

### ⚠️ Notes
**File saved using:**
```java
new File("logo.png")
```
will be created in the project root directory unless path is specified.

- You must add:
```java
throws IOException
```
to your method signature if not using try-catch for copyFile.

- **To view the screenshot:**

 - Refresh your project directory.

 - Locate logo.png.

 - Open to verify visual correctness.

### ✅ Summary
- Selenium 4 supports element-specific screenshots.

- Use getScreenshotAs(OutputType.FILE) on a WebElement.

- Save using Apache FileUtils.copyFile().

- Ideal for debugging tests running in CI/CD, Docker, or cloud environments.

--- 
# 127. Capturing Height and Width of WebElement for UX validation
<html><head></head><body>
<h2>🎯 Objective</h2>
<p>Learn how to <strong>capture height and width of a WebElement</strong> using Selenium 4 for <strong>UX/UI validation</strong> against design specifications.</p>
<hr>
<h2>📌 Why This Matters</h2>
<p>Modern websites are built to be <strong>responsive</strong> across devices (e.g., iPad, mobile, desktop). Designers often specify:</p>
<ul>
<li>
<p>Minimum/maximum <strong>width and height</strong> of UI components (like input fields)</p>
</li>
<li>
<p>Strict <strong>pixel-based layouts</strong></p>
</li>
</ul>
<p>QA teams can now validate these dimensions via automation using Selenium 4.</p>
<hr>
<h2>🆕 Selenium 4 Feature: <code inline="">getRect()</code></h2>
<h3>✅ Method Used:</h3>
<pre><code class="language-java">WebElement element = driver.findElement(By.cssSelector("input[name='name']"));
int height = element.getRect().getDimension().getHeight();
int width = element.getRect().getDimension().getWidth();
</code></pre>
<h3>🔍 Explanation:</h3>
<ul>
<li>
<p><code inline="">getRect()</code> → returns a <code inline="">Rectangle</code> object</p>
</li>
<li>
<p><code inline="">getDimension()</code> → returns a <code inline="">Dimension</code> object</p>
</li>
<li>
<p><code inline="">getHeight()</code> &amp; <code inline="">getWidth()</code> → fetch pixel height &amp; width</p>
</li>
</ul>
<hr>
<h2>🧪 Sample Output</h2>
<pre><code>Height: 38 px
Width: 930 px
</code></pre>
<p>These values can be printed or asserted against expected values:</p>
<pre><code class="language-java">Assert.assertEquals(height, 40);
Assert.assertEquals(width, 930);
</code></pre>
<hr>
<h2>📂 Code Summary</h2>
<pre><code class="language-java">WebElement name = driver.findElement(By.xpath("//input[@name='name']"));
name.sendKeys(courseName);

// Get and print height and width of the input box
System.out.println(name.getRect().getDimension().getHeight());
System.out.println(name.getRect().getDimension().getWidth());
</code></pre>
<hr>
<h2>🧠 When to Use</h2>

Scenario | Benefit
-- | --
Responsive design testing | Validate layout scaling correctly
Cross-browser/device verification | Ensure UI elements fit screen size
UX testing | Assert UI alignment meets Figma/UX designs


<hr>
<h2>🔚 Conclusion</h2>
<ul>
<li>
<p>Selenium 4 allows precise <strong>UX validation</strong> using <code inline="">getRect()</code>.</p>
</li>
<li>
<p>You can automate checks for dimensions to ensure compliance with responsive design requirements.</p>
</li>
<li>
<p>Works well with test frameworks like TestNG or JUnit using assertions.</p>
</li>
</ul>
<hr>
<blockquote>
<p>"UX is not just how it looks, but how it behaves across screens. Automation can now validate both."</p>
</blockquote></body></html>