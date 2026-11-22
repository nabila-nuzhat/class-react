# ternary operator (? :)

The line button.textContent = isOn ? "ON" : "OFF"; uses a ternary operator (? :), which is a shorthand way of writing an if...else statement.
To expand this into its elaborate function form, you replace the ternary operator with a standard if...else block inside a function:
javascript
function updateButtonText(button, isOn) {
  if (isOn) {
    button.textContent = "ON";
  } else {
    button.textContent = "OFF";
  }
}
Use code with caution.

**How it breaks down:**

• if (isOn): Checks if the isOn condition is truthy (equivalent to the ? part).
• button.textContent = "ON";: Runs if the condition is true.
• else: Handles the fallback when the condition is falsy (equivalent to the : part).
• button.textContent = "OFF";: Runs if the condition is false.
