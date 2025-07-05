# Selenium 4 Relative Locators — Detailed Notes & Enhanced Code Example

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