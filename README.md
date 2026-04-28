# Flightbook Automation

A comprehensive Selenium-based test automation framework for the Flightbook application, built with Java, TestNG, and Maven.

---

## Project Overview

This project implements automated testing for the Flightbook application, covering:

* Flight search
* Flight selection
* Booking workflow
* Purchase process

The framework uses the **Page Object Model (POM)** design pattern for better maintainability and scalability.

---

##  Technologies & Dependencies

* **Java** – Programming language
* **Selenium WebDriver (4.34.0)** – Browser automation
* **TestNG (7.10.2)** – Testing framework
* **WebDriverManager (5.9.2)** – Driver management
* **Apache POI (5.4.1)** – Excel handling
* **Maven** – Build tool

---

##  Project Structure

```
flightbook-automation/
│
├── pom.xml                          # Maven configuration & dependencies
├── testng.xml                       # TestNG suite configuration
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/srm/hackathon/flightbook/
│   │   │       ├── base/
│   │   │       │   └── BasePage.java
│   │   │       └── pages/
│   │   │           ├── HomePage.java
│   │   │           ├── FlightListPage.java
│   │   │           ├── PurchasePage.java
│   │   │           └── ConfirmationPage.java
│   │   │
│   │   └── resources/
│   │       └── config.properties
│   │
│   └── test/
│       ├── java/
│       │   └── com/srm/hackathon/flightbook/
│       │       ├── base/
│       │       │   └── BaseTest.java
│       │       └── tests/
│       │           ├── RouteSearchTest.java
│       │           ├── FlightSelectionTest.java
│       │           ├── PurchaseTest.java
│       │           └── ValidationTest.java
│       │
│       └── resources/
│
├── target/
├── reports/
├── screenshots/
├── test-output/
├── .classpath
├── .project
├── .settings/
├── .git/
├── .gitignore
└── Design Document.pdf
```

---

##  Key Components

### Page Object Model (POM)

* **BasePage.java**
  Contains common WebDriver methods and reusable utilities.

* **HomePage.java**
  Handles route selection, date picker, and homepage actions.

* **FlightListPage.java**
  Manages flight search results and selection.

* **PurchasePage.java**
  Handles booking and checkout flow.

* **ConfirmationPage.java**
  Verifies successful booking and displays confirmation details.

---

##  Test Classes

* **RouteSearchTest.java** – Tests search functionality
* **FlightSelectionTest.java** – Tests selecting flights
* **PurchaseTest.java** – Tests booking workflow
* **ValidationTest.java** – Tests validation rules and error scenarios

---

##  Configuration

* **config.properties**

  * Application URL
  * Browser type
  * Test data

---

##  Test Execution

### Build Project

```
mvn clean install
```

### Run All Tests

```
mvn test
```

### Run Specific Test Suite

```
mvn test -Dsuite=testng.xml
```

---

## Test Reports

* **TestNG Report:**
  `test-output/index.html`

* **Extent Report:**
  `reports/extent-report.html`

---

## Outputs

* `reports/` → Detailed HTML reports
* `screenshots/` → Failure screenshots with timestamps
* `test-output/` → TestNG-generated reports

---

## Best Practices

* Page Object Model for clean and scalable design
* Explicit and implicit waits for stable execution
* Screenshot capture on failures
* Extent Reports for detailed analysis
* Data-driven testing using Excel (Apache POI)
* Centralized configuration management

---

## Notes

* Screenshots are stored in the `screenshots/` directory
* Reports are automatically generated after execution
* WebDriverManager automatically downloads and manages browser drivers

---

## Prerequisites

* Java Development Kit (JDK 8 or higher)
* Maven 3.6+
* Supported browsers:

  * Chrome
  * Firefox
  * Safari
  * Edge

## Author
Bhavya Sree Kasa
