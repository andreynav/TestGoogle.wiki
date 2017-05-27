
***
Проект автоматизированных тестов на примере сайта google.com основанный на Page Object Pattern с использованием Selenium Webdriver + Maven + TestNG +Java.

Структура проекта:

`--TestGoogle`
    `--src/main/java`
        `--com.google.pages`
            `--BasePage.java`
            `--GoogleHomePage.java`
            `--GoogleSearchResultPage.java`
            `--GoogleSignInPage.java`
    `--src/main/resources`
    `--src/test/java`
        `--com.google.test`
            `--Basetest.java`
            `--GoogleTest.java`
        `--testng.xml`
    `--src/test/resources`
        `--Geckodriver 0.16.1`
            `--geckodriver.exe`
    `--target`
    `--pom.xml`