# 🗓️ Week 4 
The last week for our project. Still could do lots of thing to improve the project, but the main functions work so adding nonsense is what I wanted to do. But we still have a test with Nicolette so more feedback could resolve in making the project even better. 

## ⚙️ Week planning
|Which Day | What did I do?|
|----------|-----------|
|Wednesday 24/04 | <ul><li>Test with Nicolette</li><li>Making small adjustments</li><li>Updating readme</li></ul> |
|Tuesday 25/04 | <ul><li>Present my concept</li></ul> |

## ✅ What worked and what did not?
Since the main functionalities were working in my project adding nonsense was the way to go. I already had visual feedback but remembered that Nicolette often would miss some thing on the screen. So auditive feedback is where I thought I could help Nicolette aswell. Selecting text was still a little weird for her but that was also because everyone had a different idea of how to fix her problem. I guess for Nicolette it must become a standardised exercise for her to remember which steps she has to take when copying and pasting text, and when having 10 different takes on how to fix her problem was a bit hard for her. Anyway giving her feedback on what she is doing must help her with the things she wanted to do.

### The fourth prototype | Test 4
In the picture underneath you can see my second prototype that I used during the test.



<img width="800px" src="https://github.com/Kboere/HCD-2324/assets/112857604/e0e3fcae-3767-4c6e-9474-e26fc7eed8cd" /><br>
What is different in V4:
- Adding a "plop" sound when selecting text
- Refined some code
- Added more descriptive popup messages
- When first click is made, a visual effect is being made by hovering over other text (see code)

### Show code here
```JS
body.addEventListener('mousemove', function(event) {
    if (selectedPoints.length === 1) {
        const clickedPoint = document.caretRangeFromPoint(event.clientX, event.clientY);
        const selectionRange = document.createRange();
        selectionRange.setStart(selectedPoints[0].startContainer, selectedPoints[0].startOffset);
        selectionRange.setEnd(clickedPoint.startContainer, clickedPoint.startOffset);

        const selectedText = selectionRange.toString().trim();

        // Apply the selection to the document
        const selection = window.getSelection();
        selection.removeAllRanges();
        selection.addRange(selectionRange);
    }
});
}
```
In this code when a frist point is selected the selection is set to the mouse so that in a visual view you can see what you are copying

### **Things I have learned this week:**
- Adding sounds helps, but could also distract
- Clear messages make a huge difference in understanding things

## 👨🏻‍🔧 Fixes & Feedback?
Since this the last week and after the last test we hadn't had much time to fix thing, here is a list with things a could fix:

**Fixes:**
- Character counter for when sending copied text to different platform
- Selection menu should be folded in when clicked on "selecteer tekst"
- More auditive feedback
- A custom Cursor for different events
