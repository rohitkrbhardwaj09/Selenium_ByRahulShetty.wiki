# 115. Learn everything about Java Streams

> Please refer to this - [About Streams](https://github.com/rohitkrbhardwaj09/Stream/wiki)


# 116. ✅ Selenium Web Table Sorting Verification Using Java Streams

This document explains how to **verify if a web table column is sorted** after clicking its header using **Selenium WebDriver** and **Java 8 Streams**.

---

## 🎯 Objective

To check whether the web table column (Veg/Fruit names) is properly sorted after clicking the header.

---

### 🔗 Practice URL
https://rahulshettyacademy.com/seleniumPractise/#/offers

## 🧠 Key Concepts

### Selenium Concepts Used:
- WebDriver navigation
- XPath & CSS selectors
- Element interaction
- WebElement list handling
- Assertion using TestNG

### Java 8 Stream Concepts:
- `stream()` – Converts a collection to stream
- `map()` – Applies transformation
- `collect(Collectors.toList())` – Collects elements into a list
- `sorted()` – Sorts elements in natural order

---

## 📋 Step-by-Step Algorithm

1. **Navigate** to the webpage.
2. **Click** on the "Veg/Fruit Name" column header.
3. **Capture all cell values** in the first column.
4. **Extract the text** into a list → `originalList`.
5. **Create a new sorted list** from `originalList` → `sortedList`.
6. **Compare** `originalList` and `sortedList` using `equals()`.
7. **Assert** that both lists are equal.

---

## ✅ Positive Test Case – Sorted Table

**Test Steps:**
1. Open the web page.
2. Click on "Veg/Fruit name" column.
3. Capture cell texts into `originalList`.
4. Create `sortedList` from original.
5. Compare both lists.

**Expected Result:** `originalList.equals(sortedList)` should return `true`.

---

## ❌ Negative Test Case – Unsorted Table

**Test Steps:**
1. Open the web page.
2. Click on "Veg/Fruit name" column.
3. Manually un-sort the column.
4. Continue execution to capture unsorted `originalList`.
5. Compare with `sortedList`.

**Expected Result:** Assertion should fail.

---

## 💻 Complete Java Code with Comments

```java
package section_014;

import java.util.List;
import java.util.stream.Collectors;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;

import io.github.bonigarcia.wdm.WebDriverManager;

public class WebTableDemo {

    public static void main(String[] args) {

        // Setup ChromeDriver using WebDriverManager
        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver();

        // Navigate to the page with a sortable web table
        driver.get("https://rahulshettyacademy.com/seleniumPractise/#/offers");

        // Step 1: Click the Veg/Fruit name column to sort
        driver.findElement(By.cssSelector("th[role='columnheader']:first-child")).click();

        // Step 2: Capture all first-column cells (Veg/Fruit names)
        List<WebElement> elementsList = driver.findElements(By.xpath("//tbody//td[1]"));

        // Step 3: Extract text into original list using Streams
        List<String> originalList = elementsList.stream()
                .map(WebElement::getText)
                .collect(Collectors.toList());

        // Step 4: Create a sorted version of the original list
        List<String> sortedList = originalList.stream()
                .sorted()
                .collect(Collectors.toList());

        // Step 5: Assert both lists are equal
        Assert.assertTrue(originalList.equals(sortedList), "Table is not sorted correctly!");

        // Close the browser
        driver.quit();
    }
}
```

### 🛠 Locators Used
Purpose | Selector Type | Selector Value
-- | -- | --
Click Header Column | CSS | th[role='columnheader']:first-child
Capture Column Cells | XPath | //tbody//td[1]

### 📦 Optional Enhancements
- Add logging:
```java
System.out.println("Original List: " + originalList);
System.out.println("Sorted List: " + sortedList);
```

- Add a wait to ensure sorting loads:
```java
Thread.sleep(1000); // Use WebDriverWait for best practice
```
- Use `Assert.assertEquals()` for cleaner assertion (optional).

### 💡 Best Practices
- Always validate your locators before using them.

- Use streams for readability, but know when to use traditional loops.

- Test both positive and negative cases to confirm logic.

- Use proper assertion messages for debugging failed tests.


***

# 117. Build Custom Selenium methods using Streams Mapper

This guide explains how to extract the **price of a specific vegetable** (e.g., "Beans") from a dynamic web table using **Selenium WebDriver** and **Java 8 Streams**.

---

## 🎯 Objective

* Click on the header to sort the column.
* Capture first column (veg/fruit name).
* Filter for the desired vegetable (e.g., "Beans").
* Traverse to its corresponding price cell.
* Extract and print the price.

---

## 📋 Step-by-Step Algorithm

1. Navigate to the webpage.
2. Click on the "Veg/Fruit Name" column header to sort the table.
3. Capture all veg name column elements into a list.
4. Filter the list to find the desired vegetable (e.g., Beans).
5. From the matched WebElement, use XPath to go to the next sibling column (price).
6. Extract the price and print it.

---

## 🔍 XPath Explanation

```xpath
following-sibling::td[1]
```

* This navigates from the current `<td>` (veg name) to its sibling `<td>` (price).
* Useful when both cells are in the same `<tr>` row.

---

## 💡 Key Java Stream Concepts

* **filter()**: to pick only the desired veg name.
* **map()**: to transform a WebElement into a price string.
* **forEach()**: to iterate over the result list and print it.

---

## 💻 Full Java Code with Comments

```java
package section_014;

import java.util.List;
import java.util.stream.Collectors;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;

import io.github.bonigarcia.wdm.WebDriverManager;

public class WebTableDemo {

    public static void main(String[] args) {

        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver();

        driver.get("https://rahulshettyacademy.com/seleniumPractise/#/offers");

        // Step 1: Click on veg name column to sort
        driver.findElement(By.cssSelector("th[role='columnheader']:first-child")).click();

        // Step 2: Capture all veg names into a list
        List<WebElement> elementsList = driver.findElements(By.xpath("//tbody//td[1]"));

        // Step 3: Extract text and sort to verify sorting logic (from earlier lesson)
        List<String> originalList = elementsList.stream().map(item -> item.getText()).collect(Collectors.toList());
        List<String> sortedList = originalList.stream().sorted().collect(Collectors.toList());
        Assert.assertTrue(originalList.equals(sortedList));

        // Step 4: Filter for "Beans" and get price of it
        List<String> price = elementsList.stream()
                .filter(s -> s.getText().contains("Beans"))
                .map(s -> getPriceVeggie(s))
                .collect(Collectors.toList());

        // Step 5: Print price
        price.forEach(a -> System.out.println(a));
    }

    // Helper method to find price by navigating to the next sibling cell
    private static String getPriceVeggie(WebElement s) {
        String priceValue = s.findElement(By.xpath("following-sibling::td[1]")).getText();
        return priceValue;
    }
}
```

---

## 🧪 Test Case

### ✅ Test Case: Fetch price of "Beans"

**Steps:**

1. Open the application.
2. Click on "Veg/Fruit Name" column to sort.
3. Filter for element containing "Beans".
4. Navigate to its sibling cell.
5. Extract and print the price.

**Expected Result:**

```
38
```

(assuming the price for Beans is 38)

---

## 📦 Points to Remember

* `filter()` helps in reducing the list to only needed elements.
* `map()` is used to transform WebElement to its sibling price.
* `following-sibling::td[1]` is crucial for sibling navigation.
* Use `forEach()` to iterate and print results.

---

## 🧩 Next Topic Preview

> What if the required vegetable is not on the **first page** of the table?
> We need to implement **pagination logic** to traverse pages and search across them.
> This will be covered in the next lesson.

---

# 📘 118. Automating Pagination Scenarios to search the data using do while loop

## 🔍 Objective

Extract the price of a specific vegetable from a dynamic web table using Selenium and Java Streams, handling pagination to ensure results even if the item is on a different page.

---

## ✅ Key Concepts

### 🎯 Functional Requirement

* Search for a specific vegetable name (e.g., "Rice") in a web table.
* Retrieve and print its corresponding price.
* Handle sorting and pagination automatically.

---

## 🔧 Technologies Used

* Java Streams
* Selenium WebDriver
* XPath and DOM traversal
* Java Do-While Loop

---

## 🧠 Stream-Based Logic

### ✅ Step-by-step Process

#### 🔹 Sort Web Table Column

```java
// Click to sort the veg/fruit name column
WebDriverManager.chromedriver().setup();
WebDriver driver = new ChromeDriver();
driver.get("https://rahulshettyacademy.com/seleniumPractise/#/offers");
driver.findElement(By.cssSelector("th[role='columnheader']:first-child")).click();
```

#### 🔹 Validate Column Sorting

```java
List<WebElement> elementsList = driver.findElements(By.xpath("//tbody//td[1]"));
List<String> originalList = elementsList.stream().map(WebElement::getText).collect(Collectors.toList());
List<String> sortedList = originalList.stream().sorted().collect(Collectors.toList());
Assert.assertTrue(originalList.equals(sortedList));
```

#### 🔹 Handle Pagination & Extract Price

```java
List<String> price;
do {
    List<WebElement> rows = driver.findElements(By.xpath("//tr//td[1]"));

    price = rows.stream()
                .filter(s -> s.getText().contains("Rice"))
                .map(WebTableDemo::getPriceVeggie)
                .collect(Collectors.toList());

    price.forEach(System.out::println);

    if (price.size() < 1) {
        driver.findElement(By.cssSelector("li a[aria-label='Next']")).click();
    }
} while (price.size() < 1);
```

#### 🔹 Utility Method to Get Price

```java
private static String getPriceVeggie(WebElement s) {
    return s.findElement(By.xpath("following-sibling::td[1]"))
            .getText();
}
```

---

## 💡 Explanation

### 🔹 Map vs Filter

* **Filter**: Select elements matching the veg name.
* **Map**: Transform the filtered element to its price (sibling cell).

### 🔹 Sibling Traversal

* Use `following-sibling::td[1]` XPath to move from name to price.

### 🔹 Pagination Logic

* If the price list is empty (i.e., no match found), navigate to the next page using the `Next` button.
* Continue searching until the item is found.

### 🔹 Do-While Suitability

* Performs at least one scan before checking if further iteration is needed.

---

## 🧪 Sample Output

```
37
```

(Indicates that Rice is found on the 4th page and its price is ₹37.)

---

## 🧼 Best Practices

* Always refresh elements after page navigation to avoid `StaleElementReferenceException`.
* Avoid hardcoded waits; prefer conditional or fluent waits where necessary.
* Encapsulate reusable logic in helper methods like `getPriceVeggie`.

---

## ✅ Summary

This approach allows intelligent scanning and extraction from dynamic paginated tables using:

* Java Streams for concise logic
* Do-while loop for effective iteration
* XPath for DOM traversal

Ready for real-world test automation and commonly asked in interviews!

---

*Next Topic ➡️ Working with Filters using Java Streams.*

---

# 📘 120. Filter the web table using Selenium Java streams

## 🔍 Objective

Extract the price of a specific vegetable from a dynamic web table using Selenium and Java Streams, handling pagination to ensure results even if the item is on a different page.

---

## ✅ Key Concepts

### 🌟 Functional Requirement

* Search for a specific vegetable name (e.g., "Rice") in a web table.
* Retrieve and print its corresponding price.
* Handle sorting and pagination automatically.

---

## 🔧 Technologies Used

* Java Streams
* Selenium WebDriver
* XPath and DOM traversal
* Java Do-While Loop

---

## 🧠 Stream-Based Logic

### ✅ Step-by-step Process

#### 🔹 Sort Web Table Column

```java
// Click to sort the veg/fruit name column
WebDriverManager.chromedriver().setup();
WebDriver driver = new ChromeDriver();
driver.get("https://rahulshettyacademy.com/seleniumPractise/#/offers");
driver.findElement(By.cssSelector("th[role='columnheader']:first-child")).click();
```

#### 🔹 Validate Column Sorting

```java
List<WebElement> elementsList = driver.findElements(By.xpath("//tbody//td[1]"));
List<String> originalList = elementsList.stream().map(WebElement::getText).collect(Collectors.toList());
List<String> sortedList = originalList.stream().sorted().collect(Collectors.toList());
Assert.assertTrue(originalList.equals(sortedList));
```

#### 🔹 Handle Pagination & Extract Price

```java
List<String> price;
do {
    List<WebElement> rows = driver.findElements(By.xpath("//tr//td[1]"));

    price = rows.stream()
                .filter(s -> s.getText().contains("Rice"))
                .map(WebTableDemo::getPriceVeggie)
                .collect(Collectors.toList());

    price.forEach(System.out::println);

    if (price.size() < 1) {
        driver.findElement(By.cssSelector("li a[aria-label='Next']")).click();
    }
} while (price.size() < 1);
```

#### 🔹 Utility Method to Get Price

```java
private static String getPriceVeggie(WebElement s) {
    return s.findElement(By.xpath("following-sibling::td[1]"))
            .getText();
}
```

---

## 💡 Explanation

### 🔹 Map vs Filter

* **Filter**: Select elements matching the veg name.
* **Map**: Transform the filtered element to its price (sibling cell).

### 🔹 Sibling Traversal

* Use `following-sibling::td[1]` XPath to move from name to price.

### 🔹 Pagination Logic

* If the price list is empty (i.e., no match found), navigate to the next page using the `Next` button.
* Continue searching until the item is found.

### 🔹 Do-While Suitability

* Performs at least one scan before checking if further iteration is needed.

---

## 🧪 Sample Output

```
37
```

(Indicates that Rice is found on the 4th page and its price is ₹37.)

---

## 💜 Filter Validation with Streams

### 🔹 Objective

Verify that the table’s search/filter functionality works correctly using Java Streams.

### 🔹 Code to Validate Filter

```java
WebDriverManager.chromedriver().setup();
WebDriver driver = new ChromeDriver();
driver.get("https://rahulshettyacademy.com/seleniumPractise/#/offers");

driver.findElement(By.id("search-field")).sendKeys("Rice");
List<WebElement> veggies = driver.findElements(By.xpath("//tr/td[1]"));

List<WebElement> filteredList = veggies.stream()
    .filter(v -> v.getText().contains("Rice"))
    .collect(Collectors.toList());

Assert.assertEquals(veggies.size(), filteredList.size());
```

### 🔹 Explanation

* `veggies` contains all items currently visible in the table.
* `filteredList` includes only those with text containing "Rice".
* Assertion confirms that all visible items match the filter.

### ❌ Filter Break Example

If filter is broken and returns unrelated rows (e.g., Tomato, Wheat):

* `veggies.size()` will be more than 1.
* `filteredList.size()` will remain 1.
* Assertion will fail: ✅ helps detect faulty filter logic!

---

## 📆 Real-World Tip

* If your app's search is dynamic (e.g., AJAX), ensure you wait until DOM stabilizes before validating.

---

## ✅ Summary

This approach allows intelligent scanning and extraction from dynamic paginated tables and validates filter behavior using:

* Java Streams for concise logic
* Do-while loop for pagination
* XPath for DOM traversal
* Assertion checks for table filtering

Perfect for real-world Selenium automation and often asked in interview challenges!

---

*Next Topic ➡️ Filters & Validation with Java Streams.*

