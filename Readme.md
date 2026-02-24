1. The main differences lie in their selection mechanism (specific attribute vs. generic CSS selector), the return type (single element, live HTMLCollection, or static NodeList), and their flexibility. 

single vs multiple elements : getElementById and querySelector return at most one element. getElementsByClassName (html collection) and (nodeList) return a collection in matching elements.

speciality in html collection is change dynamically when change dom and nodeList is statice it's not change automatically

2. we want to create new element (document.createElement) and insert this element in html we (appendChild(document.createElement))
create example : const div = document.createElement("div")
div.innerText = "hello js"
const parent = document.getElementById("parent") 
parent.appendChild(div)

3. Event bubbling is the default JavaScript behavior where an event triggered on a child element propagates upward through its ancestor elements in the DOM tree—from the innermost target up to the document object. It works by first firing the event on the target element, then its parent, then grandparent, and so on

4. Event Delegation is a technique in JavaScript where you attach a single event listener to a parent element instead of attaching separate event listeners to multiple child elements.

It works because of event bubbling — when an event happens on a child element, it “bubbles up” through its ancestors in the DOM. You can capture that event at the parent level and determine which child triggered it.

5. In JavaScript event handling, preventDefault() and stopPropagation() serve completely different purposes — one stops the browser’s default behavior, the other stops the event from moving through the DOM.