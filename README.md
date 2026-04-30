# Reflected XSS Lab

## Description

This lab demonstrates a basic Reflected Cross-Site Scripting (XSS) vulnerability.

The application takes user input and directly reflects it into the page without validation.

---

## Vulnerable Code

```js
document.getElementById("result").innerHTML = "Result: " + value;