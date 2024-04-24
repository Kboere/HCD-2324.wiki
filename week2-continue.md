# 🗓️ Week 2 
It's week 2 so there is work to do. The feedback i got from last week is something I want to work on this week but I also wanted to research the chrome extension functionality so that the functions I'm trying to build can be implemented on every site, not just the one I'm prototyping.

I also wanted to make sure that the copy and paste functions are complete as they can bey so that i can test other functionsthta Nicolette had problems with. And that is where Vasilis had a really goed idea: Drag and Drop. That is something we can do really easily but might be hard for someone with a disabillity.

## ⚙️ Week planning
|Which Day | What did I do?|
|----------|-----------|
|Wednesday 10/04 | <ul><li>Working on feedback</li><li>Making an "paste" function</li><li>research in chrome extension</li></ul> |
|Tuesday 11/04 | <ul><li>Test with Nicolette</li><li>Working on feedback</li><li>styling and fixing code</li></ul> |
|Tuesday 12/04 | <ul><li>Getting feedback from Vasilis</li><li>Drag and drop functionality</li></ul> |

## ✅ What worked and what did not?
Fixing the problems I had last week was a bit harder than I Thought. And I will explain that in the picture you see under this text. On the other hand Researching and trying to get the chrome extension was actually really nice to do. A little different, but also really new to me so it was interesting which steps I had to follow to make a Chrome Extension. In the end it took to much time and i abandoned the idea because more important function had a higher priority and this wasn't really the assignment aswell.

### The second prototype | Test 2
In the picture underneath you can see my second prototype that I used during the test.

<img width="800px" src="https://github.com/Kboere/HCD-2324/assets/112857604/4091ec95-fe48-46cc-af7c-d9ef3ab19d0c" /><br>
**Explanation of picture:**
So the biggest **visual** difference is that I have added a lot more CSS and gave everything a "Trello" like feel. In Trello you can add task, move task to different groups and edit tekst. I thought that this was the best way to showcase the functionalities I wanted to make for Nicolette. The problems I had with copying and pasting are now fixed but selecting text was a problem. Since that there are multiple `<p>` tags you should be able to select a sentence from one paragraph into another. And in my previous version I had made every word as a `<span>` element which was the easy way, but not realistic in other website and that problem is now fixed.

In this test I added:
- Lots more CSS
- Indicator for the first clicked point (see code)
- Paste function working
- Menu for copy and paste

### Show code here
```JS
// If the indicator node doesn't exist, create and insert it
if (!firstClickIndicator) {
   const newIndicator = document.createElement("span");
   newIndicator.classList.add("first-click-indicator");
   clickedPoint.insertNode(newIndicator);
}
```
So This is the If-statement in a larger function i had for when there is a first click. This whay it creates a span element and add a class on where the mouse had clicked.

### **Things I have learned this week:**
- Visualising the design helps prioritising which function to build and test
- Chrome extensions are cool to use but difficult to build

## 👨🏻‍🔧 Fixes & Feedback?
On Thursday & Friday we had the test with Nicolette and a feedback session with Vasilis. A better worked out version of the first test and also added a function.

**Feedback:**
- Nicolette couldn't really see where she clicked
- Pasting did not work as intended (too much clicking)
- Not able to see selected text
- Drag and Drop functionality to see how she handles that

**Fixes:**
- "paste" function code fix
- Feedback of friday and thursday
- Build Drag and drop functionality
