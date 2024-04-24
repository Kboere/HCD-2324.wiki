# 🗓️ Week 1 
In the first week of this project we had a short period of making our first concept. because on Thursday Nicolette would come over and test our first concepts. As a group we sat together and made a document with all of our questions we had for nicolette. This way, we could gather as much as [information](https://docs.google.com/document/d/1HJHWkRh5vONlzDRUyV5MQtVIaXLOupRfMRwPi7NRBnY/edit?usp=sharing) needed for starting with our project.

## ⚙️ Week planning
|Which Day | What did I do?|
|----------|-----------|
|Wednesday 03/04 | <ul><li>Intro of subject "HCD"</li><li>Thinking about questions</li><li>Making first concept for test</li></ul> |
|Tuesday 04/04 | <ul><li>Test with Nicolette</li><li>Working on feedback</li><li>Making copy functionality work</li></ul> |

## ✅ What worked and what did not?
During this first week, thinking about what to ask to Nicolette helped all of us I think. We could ask her anything and got an idea of what she could and could not do. What did not help was that she forgot her drawing tablet and laptop, so we had to test it on our devices which did work a little different then hers.

### The first prototype
In the picture underneath you can see my first prototype that I used during the test.

<img width="800px" src="https://github.com/Kboere/HCD-2324/assets/112857604/9f5c0a81-6d6f-41be-8402-198dd078c2f7" />

### Part of function to click 2 points in text
```JS
const selectedPoints = [];
const body = document.body;
const selectButton = document.getElementById("selectButton");

// Function to handle word selection
function handleWordSelection(event) {
  const range = document.caretRangeFromPoint(event.clientX, event.clientY);
  const clickedPoint = range.cloneRange();
  clickedPoint.collapse(true);

  const firstClickIndicator = body.querySelector(".first-click-indicator");

  if (selectedPoints.length < 2) {
    selectedPoints.push(clickedPoint);

    // If the indicator node doesn't exist, create and insert it
    if (!firstClickIndicator) {
        const newIndicator = document.createElement("span");
        newIndicator.classList.add("first-click-indicator");
        clickedPoint.insertNode(newIndicator);
      }
  }

  if (selectedPoints.length === 2) {
    // Remove the indicator node if it exists
    if (firstClickIndicator) {
        firstClickIndicator.remove();
    }

    // Create a range that spans the two selected points
    const selectionRange = document.createRange();
    selectionRange.setStart(selectedPoints[0].startContainer, selectedPoints[0].startOffset);
    selectionRange.setEnd(selectedPoints[1].startContainer, selectedPoints[1].startOffset);

    // Log the selected text to the console
    const selectedText = selectionRange.toString();
    console.log("Selected Text:", selectedText);

    // Call the function to copy the selected text
    copyToClipboard(selectedText);

    // Highlight the selection
    const selection = window.getSelection();
    selection.removeAllRanges();
    selection.addRange(selectionRange);

    // Reset selection
    selectedPoints.length = 0;
  }
}
```

### **Things I have learned this week:**
- Asking as many as questions as needed helps you to get in the right direction
- Thinking of thins what could doens't need to work for someone who has a disibillity

## 👨🏻‍🔧 fixes & Feedback?
On Thursday we had the test with Nicolette. During this Test i only had been able to test the clicking on 2 point with her beaceus we hadn't had a lot of time the think of anything else.

On Friday we had feedback but had an appointment at the hospital so i couldn't be there.

**Feedback:**
- Exact positioning of mouse is hard to determine
  - make mouse bigger or text bigger
- Clicked position is not visible

**Fixes:**
- Fix a visual element when clicked in text
