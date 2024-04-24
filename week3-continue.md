# 🗓️ Week 3 
Week 3 already, but I'm happy with the progress I have so far. still have some small details to fix and functions to make but I'm getting there. In this week I wanted to focus on what extra Nicolette wanted, Being able to paste the copied text to other platforms and with that there were different problems to solve. What if the copied text has some thing you don't want to send or what if you want to add text. You then should be able to edit the text right? These kind of things were the small details that could make this project even better. Another problem I keep having is the visibility of a clicked point.

## ⚙️ Week planning
|Which Day | What did I do?|
|----------|-----------|
|Wednesday 17/04 | <ul><li>Working on feedback</li><li>Fixing drag and drop for test</li><li>chrome extension problem fixing</li></ul> |
|Tuesday 18/04 | <ul><li>Test with Nicolette</li><li>Working on feedback</li><li>adding buttons for scrolling</li></ul> |
|Tuesday 19/04 | <ul><li>Getting feedback from Vasilis</li><li>adding whatsapp button</li><li>added popup messages</li></ul> |

## ✅ What worked and what did not?
So looking back at the past week all fixes were done on Wednesday and I could build other functions that would give Nicolette a better experience. Not being able to feel what Nicolette is touching must be really hard and so Visual feedback is a nice way to help Nicolette with what she is doing. That's why in version 3.5, which is after the feedback session on Thursday, You see a popup which suggest you have done something. and I added different kind of messages on different interactions.

### The third prototype | Test 3 and 3.5
In the picture underneath you can see my third prototype that I used during the test. and prototype 3.5

<img width="800px" src="https://github.com/Kboere/HCD-2324/assets/112857604/c416ae1b-88c8-47ee-b1c6-1edc658c1a91" /><br>
The Differences from now and past week are:
- The control buttons for the drag and drop field
- button for copying the input field for hen editing the pasted text
- A clear button for emptying the input field

<img width="800px" src="https://github.com/Kboere/HCD-2324/assets/112857604/96809d9a-e1f3-4ffc-96e1-3b99e30113d1" /><br>
Difference from V3 to V3.5 are:
- Added Popup messages
- More styling
- Whatsapp function 

### Show come code
Here are some functions I'm proud of:

#### WhatsApp function
```JS
function sendToWhatsApp() {
    event.stopPropagation();
    const inputField = document.getElementById("paste").value;

    if (inputField === "") {
        popup.classList.add("hide");
        popup.style.display = "block";
        popup.textContent = "Je hebt geen tekst om te versturen!";
    } else {
        const encodedText = encodeURIComponent(inputField);
        const whatsappUrl = "https://api.whatsapp.com/send?text=" + encodedText;
        window.open(whatsappUrl, '_blank');
    }
}
```

#### Controlling drag and drop field 
```JS
const moveUpButton = document.getElementById("moveUp");
moveUpButton.addEventListener("click", () => {
    const mainElement = document.querySelector("main");
    mainElement.scrollTop -= 100; 
    event.stopPropagation();
});
const moveDownButton = document.getElementById("moveDown");
moveDownButton.addEventListener("click", () => {
    const mainElement = document.querySelector("main");
    mainElement.scrollTop += 100;
    event.stopPropagation();
});
const moveLeftButton = document.getElementById("moveLeft");
moveLeftButton.addEventListener("click", () => {
    const mainElement = document.querySelector("main");
    mainElement.scrollLeft -= 100;
    event.stopPropagation();
});
const moveRightButton = document.getElementById("moveRight");
moveRightButton.addEventListener("click", () => {
    const mainElement = document.querySelector("main");
    mainElement.scrollLeft += 100; 
    event.stopPropagation();
});
```

#### Adding popup messages
```JS
// When input is copied display the popup
function copyInput() {
    const textarea = document.getElementById('paste');
    event.stopPropagation();
    if (textarea) {
        textarea.select();
        document.execCommand("copy");

        popup.classList.add("hide");
        popup.style.display = "block";
        popup.textContent = "De nieuwe tekst is gekopieerd naar het klembord!";

        // set a timeout of 6 seconds to remove the hide class of the popup
        setTimeout(() => {
            popup.classList.remove("hide");
            popup.style.display = "none";
        }, 7000);
    }
}
```

### **Things I have learned this week:**
- Don't work on functions that do not have a high priority
- drag and drop is working great

## 👨🏻‍🔧 Fixes & Feedback?
On Thursday & Friday we had the test with Nicolette and a feedback session with Vasilis. A better worked out version of the second test and also added a function.

**Feedback:**
- Add nonsense, think about sounds or animations
- Making text visible selected while hoevering the mouse after first click
- Visual feedback, messages that you clicked something etc.
- buttons for scrolling
- Button for pastin text to whatsapp

**Fixes:**
- all of the feedback before next test
- add character count
