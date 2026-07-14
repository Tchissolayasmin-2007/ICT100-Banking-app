# ICT100-Banking-app
# Sprint 1 Retrospective - Core Interface

**Sprint Goal:** Successfully implement the core user interface, including the application name banner, safe exit prompts, and the main repetitive menu loop (User Stories 1, 2, and 3).

## 1. What Worked Well?
* **Clean Menu Loop:** Implementing a controlled `while` loop successfully allowed the menu to repeat without crashing or requiring program restarts[cite: 1, 3].
* **Modular Setup:** Keeping the core menu structure isolated from the actual banking logic allowed for a quick and clean setup of the user interface[cite: 1, 3].
* **Frequent Commits:** Committing to GitHub immediately after completing each user story made it easy to track development milestones chronologically[cite: 1].

## 2. What Didn't Work (or Worked Poorly)?
* **Input Validation Bugs:** During initial testing of the menu choice, typing non-numeric characters (like letters) or pressing "Enter" without typing anything caused minor display bugs before fallback validation was implemented[cite: 3].
* **Redundant Print Statements:** Early drafts had duplicate "Welcome" banners printing inside the loop instead of only at startup[cite: 1, 3].

## 3. What Could Be Improved?
* **User Confirmation Logic:** The exit confirmation logic could be made more flexible to accept inputs like "Y" or "YES" in any case-insensitive format[cite: 1, 3].
* **System Message Styling:** Adding clearer visual separation (like dashed lines or spacing) for error messages would make the console application much more readable for the user[cite: 1].

## 4. Continuous Improvement Actions
* **Write Tests First:** For Sprint 2, I will write out my test input and expected output cases *before* writing the Python code to speed up my debugging process[cite: 1, 3].
* **Input Handling Sanitization:** I will ensure all future user inputs automatically use `.strip().lower()` to prevent whitespace or capitalization from causing logic errors[cite: 3].
