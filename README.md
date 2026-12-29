<<<<<<< HEAD

=======
>>>>>>> bd819ac (Finalize capstone README and supporting development evidence)
# 👜 Catch-A-Bag — Luxury Boutique Edition

**Click START to Slay!**

## 01 — Project Overview

- Developer: Alexzandara Love
- Program: Chegg Skills — Web Development Certificate
- Project: Final Capstone
- Original Game: Whack-A-Mole
- Customized Game: Catch-A-Bag
- Completion: December 2026

### Project Links

- [Play Catch-A-Bag](https://theswankymerchant.github.io/catch-a-bag/)
- [GitHub Repository](https://github.com/TheSwankyMerchant/catch-a-bag)
- [Git Commit History](https://github.com/TheSwankyMerchant/catch-a-bag/commits/main/)

### Game Selection

I selected Whack-A-Mole as my final capstone because
it provided an opportunity to demonstrate JavaScript,
DOM manipulation, event handling, randomization,
timing functions, and creative web design.

I transformed the traditional arcade game into
Catch-A-Bag, an interactive luxury handbag boutique
experience inspired by my personal interest in
fashion, luxury handbags, and entrepreneurship.

The objective is to catch as many handbags as possible
before the 10-second countdown expires.

## 02 — Technologies and Tools

- HTML5
- CSS3
- JavaScript
- Node.js
- npm
- Parcel
- Jest
- Puppeteer
- Visual Studio Code
- Git
- GitHub
- GitHub Pages
- ChatGPT

## 03 — Project Planning and Implementation

I organized development around the seven provided
user stories. My approach was to establish the core
functionality, validate each component incrementally,
customize the visual design, and deploy the application.

<<<<<<< HEAD
| User Story | Implementation |
|---|---|
| US-01 | Establish HTML structure and DOM selectors |
| US-02 | Implement randomization and difficulty logic |
| US-03 | Implement handbag visibility and game lifecycle |
| US-04 | Implement scoring and click event listeners |
| US-05 | Implement countdown timer |
| US-06 | Customize the game with original visual designs |
| US-07 | Deploy the application using GitHub Pages |
=======
| User Story | Implementation                                  |
| ---------- | ----------------------------------------------- |
| US-01      | Establish HTML structure and DOM selectors      |
| US-02      | Implement randomization and difficulty logic    |
| US-03      | Implement handbag visibility and game lifecycle |
| US-04      | Implement scoring and click event listeners     |
| US-05      | Implement countdown timer                       |
| US-06      | Customize the game with original visual designs |
| US-07      | Deploy the application using GitHub Pages       |
>>>>>>> bd819ac (Finalize capstone README and supporting development evidence)

### Implementation Strategy

1. Review the starter code and acceptance criteria.
2. Establish a baseline using automated tests.
3. Complete the HTML structure.
4. Implement JavaScript functions incrementally.
5. Run automated tests after major changes.
6. Commit completed functionality using Git.
7. Customize CSS and image assets.
8. Conduct manual gameplay testing.
9. Build and deploy the application.
10. Complete project documentation.

This approach allowed me to isolate defects,
monitor progress, and reduce the risk of introducing
multiple issues simultaneously.

## 04 — Functions, Features, and Algorithms

### Randomization

- `randomInteger(min, max)` generates a random
  integer within a specified range.

- `setDelay(difficulty)` determines how long a
  handbag remains visible based on difficulty.

- `chooseHole(holes)` randomly selects a display
  position and prevents consecutive selections
  of the same position.

### Handbag Visibility

- `toggleVisibility(hole)` toggles the CSS show
  class to reveal or hide a handbag.

- `showAndHide(hole, delay)` uses setTimeout()
  to control how long a handbag remains visible.

- `showUp()` coordinates random position selection
  and display duration.

### Game Lifecycle

- `startGame()` clears the score, initializes
  the countdown, registers event listeners,
  starts the timer, and begins gameplay.

- `gameOver()` determines whether gameplay
  should continue or stop.

- `stopGame()` clears the countdown interval
  when the game ends.

### Scoring

- `updateScore()` increments the player's score
  and updates the scoreboard.

- `clearScore()` resets the score to zero.

- `whack(event)` handles handbag click events
  and updates the score during active gameplay.

- `setEventListeners()` registers click event
  listeners for the handbag sprites.

### Countdown Timer

- `setDuration(duration)` initializes the game
  duration and updates the timer display.

- `startTimer()` uses setInterval() to execute
  the countdown function every second.

- `updateTimer()` decreases the remaining time
  and updates the timer displayed to the player.

## 05 — Originality and Creative Design

I transformed the original Whack-A-Mole game into
an immersive luxury handbag boutique experience.

My objective was to create an environment that
resembled shopping inside an upscale boutique
rather than playing a traditional arcade game.

Customizations include:

- Nine individual handbag designs.
- Custom AL monogram branding.
- Photorealistic luxury boutique background.
- Shoppers browsing handbags and accessories.
- Small leather goods and merchandise displays.
- Marble flooring and gold-accented fixtures.
- Crystal chandelier and floral arrangements.
- Deep espresso serif typography.
- Champagne-colored text shadows.
- Metallic gold floating display shelves.
- Customized Start button and hover effects.
- Coordinated scoreboard and countdown displays.
- Customized gameplay messaging.

I retained the original HTML identifiers and shared
CSS classes to maintain compatibility with the
existing JavaScript functionality and automated tests.

## 06 — Design Decisions and Trade-Offs

### Difficulty and Game Duration

The application supports easy, normal, and hard
difficulty logic.

I selected easy as the default difficulty because
manual testing demonstrated that the longer display
duration provided a more enjoyable experience,
particularly when using a trackpad.

The easy difficulty displays handbags for 1,500
milliseconds. I retained the original 10-second
game duration to maintain the intended gameplay
and compatibility with the provided tests.

### Visual Design

I experimented with several handbag display designs,
including gold oval platforms, white platforms,
luxury gift boxes, and branded shopping bags.

I ultimately selected floating gold shelves because
they provided the cleanest luxury boutique appearance.

The initial background consisted of a champagne
and gold CSS gradient. I later replaced it with
a photorealistic boutique interior to create a
more immersive shopping experience.

The trade-off was an increase in image asset size
and visual complexity.

### Code Compatibility

I retained the original function names, HTML
identifiers, and shared CSS classes to minimize
unnecessary changes to the starter architecture
and preserve automated test compatibility.

### Scope Management

I prioritized the required functionality and
visual originality rather than introducing
unnecessary features.

Audio effects and background music were considered
but intentionally excluded to maintain a clean,
distraction-free experience and control project scope.

### Known Limitations

- Difficulty is configured in JavaScript rather
  than through a player-facing control.
- Custom image assets increase the application size.
- Smaller browser windows may require scrolling
  or adjustments to browser zoom.
- Clicking Start during an active round resets
  the score without restarting the countdown.

## 07 — Challenges and Debugging

### DOM Selectors

Initial errors occurred because required DOM
selectors had not been initialized.

I corrected the declarations using querySelector()
and querySelectorAll() to establish the connection
between the HTML elements and JavaScript.

### Function Organization

During development, some functions were incorrectly
nested within other functions.

I reorganized the functions into their intended
scope and used automated test results to identify
and resolve the errors.

### Timer Behavior

Manual testing identified an issue with the initial
countdown display.

I updated setDuration() to initialize both the
remaining time and the visible timer display.

### Click Detection and Gameplay Speed

During manual gameplay testing, I experienced
difficulty catching some handbags using a trackpad.

I used temporary console logging to investigate
click events and reviewed CSS positioning and
pointer-event behavior.

I selected a longer display duration to improve
the gameplay experience and removed the temporary
debugging statements.

### Restart Behavior

I added a conditional check to prevent multiple
countdown intervals from starting during an
active game.

I also adjusted the placement of clearScore()
to preserve compatibility with the automated tests.

### Background Integration and Readability

After implementing the realistic boutique background,
I identified a text readability issue.

I selected deep espresso lettering (#211509)
and champagne-colored text shadows (#fff4dc)
to improve contrast while maintaining the
luxury aesthetic.

I also removed redundant CSS from an earlier
display design.

### Deployment Configuration

I configured Parcel to generate a production build
using relative asset paths for GitHub Pages.

I encountered Node.js compatibility issues during
development and deployment and used Node Version
Manager to select compatible Node.js versions.

## 08 — Quality Assurance and Testing

I used incremental automated testing and manual
quality assurance throughout development.

### Automated Test Progress

<<<<<<< HEAD
| Development Milestone | Passed | Total |
|---|---:|---:|
| US-01 — Basic Structure | 15 | 32 |
| US-02 — Randomization | 20 | 32 |
| US-03 — Game Lifecycle | 23 | 32 |
| US-04 — Scoring | 25 | 32 |
| US-05 — Countdown Timer | 32 | 32 |
| US-06 — Gameplay and Design Testing | 32 | 32 |
=======
| Development Milestone               | Passed | Total |
| ----------------------------------- | -----: | ----: |
| US-01 — Basic Structure             |     15 |    32 |
| US-02 — Randomization               |     20 |    32 |
| US-03 — Game Lifecycle              |     23 |    32 |
| US-04 — Scoring                     |     25 |    32 |
| US-05 — Countdown Timer             |     32 |    32 |
| US-06 — Gameplay and Design Testing |     32 |    32 |
>>>>>>> bd819ac (Finalize capstone README and supporting development evidence)

### Achieved Automated Test Results

- Total tests: 32
- Tests passed: 32
- Tests failed: 0
- Pass rate: 100%

### Manual Quality Assurance

Manual testing included:

- Starting the game.
- Verifying random handbag appearances.
- Confirming handbag visibility.
- Clicking handbags to increase the score.
- Observing the countdown timer.
- Reviewing game completion behavior.
- Testing repeated gameplay.
- Evaluating display duration.
- Reviewing visual appearance and text readability.
- Accessing the deployed GitHub Pages application.

Automated testing helped identify functional
defects, while manual testing helped identify
usability and visual design improvements.

## 09 — AI Assistance and Justification

I used ChatGPT as an AI-assisted learning and
development resource throughout the project.

AI assistance included:

- Reviewing user stories and acceptance criteria.
- Organizing the implementation plan.
- Explaining JavaScript functions and concepts.
- Providing code examples and debugging guidance.
- Interpreting automated test failures.
- Generating custom handbag image assets.
- Generating a photorealistic boutique background.
- Evaluating CSS positioning and text readability.
- Troubleshooting deployment configuration.
- Organizing project documentation.

I used AI assistance to support development,
reduce troubleshooting time, and reinforce my
understanding of web development concepts.

I participated in implementing and testing the
code, evaluating design alternatives, identifying
gameplay issues, and selecting the final design.

AI-generated recommendations were evaluated through
automated testing, manual testing, and review
before being incorporated into the application.

## 10 — Version Control

I used Git and GitHub throughout development
to maintain version control and document
incremental progress.

Commits were created after completing user stories,
resolving defects, improving gameplay, customizing
the visual design, and configuring deployment.

This approach provided a historical record of
development decisions and protected completed work.

[View Git Commit History](https://github.com/TheSwankyMerchant/catch-a-bag/commits/main/)

## 11 — Installation and Deployment

### Local Installation

    git clone https://github.com/TheSwankyMerchant/catch-a-bag.git
    cd catch-a-bag
    npm install

### Start the Application

    npm start

### Run Automated Tests

    npm test

### Create Production Build

    npm run build

### Deploy to GitHub Pages

    npx gh-pages -d dist

The application uses Parcel for production builds
and GitHub Pages for website hosting.

[Launch Catch-A-Bag](https://theswankymerchant.github.io/catch-a-bag/)

## 12 — Supporting Evidence

The following screenshots document incremental
development, automated testing, debugging,
creative design, and version control throughout
the Catch-A-Bag project.

### 12.1 — Baseline Testing

Initial automated testing established a baseline
for measuring development progress.

![Baseline Testing](screenshots/01-baseline-test.png)

### 12.2 — US-01: Basic Game Structure

Initial implementation of the HTML game structure,
including the game title, display grid, Start button,
scoreboard, and timer.

![Basic Game Structure](screenshots/02-US01-game-structure.png)

### 12.3 — US-01: Automated Test Results

Validation of the basic game structure and
DOM selectors.

![US-01 Test Results](screenshots/03-US01-test-results.png)

### 12.4 — US-03: Game Lifecycle

Incremental testing of randomized handbag
visibility and game lifecycle functions.

![US-03 Test Results](screenshots/03-US03-test-results.png)

### 12.5 — US-04: Scoring

Validation of scoring functionality and
click event handling.

![US-04 Test Results](screenshots/03-US04-test-results.png)

### 12.6 — US-05: All Automated Tests Passed

Successful completion of all 32 automated tests,
achieving a 100% pass rate during development.

![All Tests Passed](screenshots/03-US05-all-tests-passed.png)

### 12.7 — Final Application

The completed Catch-A-Bag Luxury Boutique Edition
demonstrates originality through custom handbag
designs, AL branding, realistic boutique imagery,
metallic gold shelves, and coordinated typography.

![Final Catch-A-Bag Application](screenshots/final-game.png)

### 12.8 — Git Commit History

Git commit history demonstrates incremental
development, defect resolution, feature
implementation, and version control.

![Git Commit History](screenshots/git-commit-history.png)

[View Complete Git Commit History](https://github.com/TheSwankyMerchant/catch-a-bag/commits/main/)

### 12.9 — Replit Reference Availability

The Replit reference examples provided in the
original capstone instructions were inaccessible.

Development, debugging, and testing were conducted
using Visual Studio Code, local browser testing,
Jest, and Puppeteer.

Git commit history, automated test results, and
application screenshots are provided as alternative
supporting evidence of the development process.

<<<<<<< HEAD

=======
>>>>>>> bd819ac (Finalize capstone README and supporting development evidence)
## 13 — Project Summary

Catch-A-Bag demonstrates my ability to transform
a provided starter application into a functional,
customized web game using HTML, CSS, and JavaScript.
I followed a structured implementation approach,
completing seven user stories and validating
functionality through incremental testing.

Throughout development, I addressed challenges
involving DOM manipulation, function organization,
timer behavior, click detection, visual readability,
and deployment configuration.

The application features nine custom AL handbag
designs, a photorealistic luxury boutique environment,
metallic gold floating shelves, randomized gameplay,
scoring, and a countdown timer.

I used automated testing, manual quality assurance,
version control, and AI-assisted technical guidance
throughout development. I achieved a 100% automated
test pass rate during development and successfully
deployed the application through GitHub Pages.

This project strengthened my understanding of web
development, creative design, debugging, quality
assurance, and application deployment.

---

# Original Capstone Requirements

<<<<<<< HEAD

# Original Capstone Requirements

=======
>>>>>>> bd819ac (Finalize capstone README and supporting development evidence)
Chegg's existing README content, unchanged.# Whack-a-Mole!

A local game development studio has decided to create a new game that's based on Whack-A-Mole. If you've ever been to an arcade, you have probably seen or played Whack-A-Mole. It's a game in which a player uses a mallet to hit toy moles, which appear at random, back into their holes.

The game designers have asked you to come up with a computer version of this game. They have provided some source code, but it still needs to be completed. You are encouraged to come up with an original visual design for this game or even change the theme. The game designers expect you to use the JavaScript, HTML, and CSS skills that you've learned in this program to give the game a unique feel.

![whackamole](https://github.com/gabrielsanchez/erddiagram/blob/main/whackamole.gif?raw=true)

## Steps to complete

To complete this project, you must do the following:

- Write code that passes all of the requirements in the project rubric, and submit your GitHub link to the Chegg Skills team.

Go ahead and get started by following the installation steps below. You'll submit your project to the Chegg Skills team when you are finished.

# Installation

1. Fork and clone this repository.
2. Navigate to the project's folder.
3. Run `npm install` to install.
4. To run the unit tests, run `npm test`.

**Note:** It's not required to pass all the unit tests to complete this assignment but it is recommended that you use the tests to deliver a functional game and meet the rubric requirements.

# Existing files

| Folder/file path        | Description                                                                                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `index.html`            | The HTML document that holds the game structure. You will need to modify this file so that the tests pass.                                                                                 |
| `src/styles.css`        | The CSS file that holds the styling of the game. You don't need to modify this file for the tests to pass, but you may want to make optional changes to the file to change the appearance. |
| `src/index.js`          | The JS file that holds the functionality of the game. You will need to change this file for the tests to pass.                                                                             |
| `test/solution.test.js` | This file holds the unit tests of the game.                                                                                                                                                |

### Reminder: Secure your progress with regular commits

As you work on this project, let's not forget the golden rule of coding: **commit early, commit often**. Each commit acts as a snapshot of your progress, safeguarding your work against unexpected issues and showcasing your methodical approach to problem-solving.

- **Feature complete?** Commit it.
- **Made noticeable progress?** Commit it.
- **Project stretching over days or weeks?** That's even more reason to commit regularly.

By committing after completing features or making significant progress, you ensure that your GitHub timeline reflects the depth and breadth of your work. This habit is invaluable, not just for keeping your work secure, but also for demonstrating your dedication and reliability to future employers. It's a practice that sets you apart in the tech world.

So, as you embark on this project, take a moment to review your commit history. Is it a true reflection of your effort and progress? If not, now's the time to update it. Your future self, tackling complex projects and your future employer, assessing your potential, will thank you for this discipline. You're welcome to commit as often as you like.

If you're unsure about uploading your work, revisit the _Pushing and Pulling_ lesson in the _Git & GitHub_ module.

### AI Assistance

For your final capstone project, it's crucial that you plan for and use AI tools to support your work—such as for idea generation, debugging, documentation, or helping evaluate possible models—but these tools must supplement, not replace, your own critical reasoning.

This approach is vital for a number of reasons: it nurtures essential critical thinking and problem-solving skills, which are crucial for grasping complex concepts; it prepares you for live coding challenges in technical interviews; it equips you to handle unique professional scenarios where AI tools may not be available; and it guarantees that the assessments genuinely represent your skill level.

While AI tools are beneficial for practice, they should not substitute your effort in assessments. We trust in your commitment to honesty and self-improvement and wish you the best in your learning journey.

# User Stories

User stories aren't just tasks; they're your training ground for real-world software engineering. As you work through them:

1. **Interpreting requirements**: You'll learn to translate user needs into technical features, a key skill in software development.

2. **Prioritization**: Tackling stories in order simulates real project timelines and teaches you to build features systematically.

3. **Problem-solving**: Trying to solve challenges independently before seeking help mirrors the self-sufficiency expected in professional roles.

4. **Meeting standards**: Adhering to acceptance criteria parallels quality assurance practices, ensuring your work meets user expectations.

5. **Effective communication**: Documenting your progress and marking TODOs in code improves clarity and teamwork, crucial in collaborative environments.

6. **Adaptability**: Facing and overcoming obstacles enhances your adaptability and promotes continuous learning, essential in the ever-evolving tech landscape.

Each story you complete is a step towards job readiness, embodying the skills and mindset sought after by employers in the tech industry.

Your work should meet the functionality as described in the _acceptance criteria_ of each user story. Find the _TODO_ comments in the code and create the necessary functionality. Try to implement the functionality by yourself and check the hints and REPLs are provided for you if you get stuck.

Good luck - you can do this!

## US-01 - Basic game structure

The game needs to have the basic structure for it to function. The game will need a name, some basic board controls such as a start button, a score, and a timer display. The game needs nine holes and moles defined.

#### 1. Add a title to the game, surrounded by `h1` tags.

You need to name your game. The default is `whack-a-mole`, but you can choose another name depending on the theme that you want to set for the game. Some variations could be `whack-a-virus`, `catch-a-cat`, or something else. Surround your title in `h1` tags. Besides naming your game, you will also need to assign an `id` attribute to the `h1` tag and set the `id` attribute's value to a string of `"title"` for the test to pass. It should look something like this:

```html
<h1 id="title">My game!!</h1>
```

#### 2. Add nine holes and moles to the grid in `index.html`

The `index.html` file has only two holes defined. The game should have up to nine holes defined. Add the missing holes and moles to the HTML file.

```html
<div class="grid">
  <div id="hole0" class="hole">
    <div id="mole0" class="mole"></div>
  </div>
  <div id="hole1" class="hole">
    <div id="mole1" class="mole"></div>
  </div>

  <!-- TODO: Add the missing holes and moles to the grid -->
</div>
```

#### 3. Define a `start` button in `index.html`

The game needs a `start` button so that a player can start playing the game. Use a `button` tag with `start` set as the `id`.

```html
<button id="start">start</button>
```

#### 4. Use `querySelector()` or `querySelectorAll()` to access the elements in `index.js`

Great! You have defined most of the HTML structure! Now you need to make sure that you can access the elements in JavaScript. Go to `src/index.js` and take some time to analyze the query selectors. You should see something like this:

```js
const holes = document.querySelectorAll(".hole");
const moles = document.querySelectorAll(".mole");
const startButton = document.querySelector("#start");
// TODO: Add the missing query selectors:
const score; // Use querySelector() to get the score element
const timerDisplay; // use querySelector() to get the timer element.
```

Use `querySelector()` to get the missing `score` and `timer` elements.

**Hint:** Review the _Selecting elements on the DOM_ lesson from the _JavaScript and the DOM_ module if you don't remember how to use query selectors. You can also consult the [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector).

**Commit your code**: If you've made notable progress, now might be a good time to make a commit to secure your progress.

#### Acceptance criteria

1. The title is surrounded by `h1` tags and has `title` set as `id`.
1. Nine holes and moles are declared in the HTML file as `div` elements.
1. A `start` button is defined in the HTML file.
1. The missing query selectors for the score and timer were added in the `index.js` file.

## US-02 - Basic game functionality: Randomness

Good job! You have the HTML of your game all set up. Now, it's time to implement some of the game functionality in JavaScript. The moles (or other chosen entity) need to appear and disappear randomly.

#### 1. `randomInteger(min, max)`

The function takes two values as parameters to limit the range of the number to be generated. For example, calling `randomInteger(0,10)` will return a random integer between 0 and 10. Calling `randomInteger(10,200)` will return a random integer between 10 and 200.

Study [this example](https://replit.com/@thinkful/randomInteger#index.js) and implement the `randomInteger(min, max)` function in `index.js`.

_**Note:** This function is already implemented for you. You only need to study the REPL and use the code provided._

#### 2. `setDelay(difficulty)`

Implement the `setDelay(difficulty)` function. The moles need to appear and disappear at a certain interval of time. The function takes a `difficulty` parameter that can have three values: `easy`, `normal`, or `hard`. If difficulty is `easy`, then the function returns a time delay of 1,500 milliseconds (or 1.5 seconds). If the difficulty is set to `normal`, it should return 1,000. If difficulty is set to `hard`, it should return a `randomInteger` between 600 and 1,200.

```js
setDelay("easy"); //> Returns 1500
setDelay("normal"); //> Returns 1000
setDelay("hard"); //> Returns 856 (returns a random number between 600 and 1200).
```

**Hint:** Study the _Control flow_ lesson if you need to review `if`/`else` statements.

#### 3. `chooseHole(holes)`

Implement the `chooseHole(holes)` function. This function should select a random hole from the list of holes that you defined. When you call the function, you should make sure that it doesn't return the last hole.

```js
const holes = document.querySelectorAll(".hole");
chooseHole(holes); //> Returns one of the 9 holes that you defined
```

Feel free to use the following pseudocode as a guide for your implementation.

```
function chooseHole(holes){
  // 1. Generate a random integer from 0 to 8 and assign it to an index variable.
  // 2. Get a random hole with the random index (e.g., const hole = holes[index]).
  // 3. if hole === lastHole, then call chooseHole(holes) again because you don't want to return the same hole.
  // 4. if hole is not the same as the lastHole, then keep track of it (lastHole = hole) and return the hole.
}
```

**Hint:** If you get stuck, study [this REPL](https://replit.com/@thinkful/chooseHole#script.js).

**Commit your code**: If you've made notable progress, now might be a good time to make a commit to secure your progress.

#### Acceptance criteria

1. The `randomInteger()` function works as expected.
2. The `setDelay()` function returns the correct values when a difficulty is set.
3. The `chooseHole()` function returns a random hole as specified in the pseudocode above.

## US-03 - Game flow

In the previous user story, you implemented some of the basic functions necessary for the game to work correctly. Congrats! You are making good progress!

In this user story, you are going to implement the game flow so that a player can start a game and the moles hide and appear randomly using the functions that you created in the previous story.

#### 1. `toggleVisibility(hole)`

In the _Selecting elements on the DOM_ lesson in the _JavaScript and the DOM_ module, you learned about the `classList()` method. Take some time to review the [classList MDN docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList) before you proceed with implementing this function. Previously, you used `classList.add()` and `classList.remove()` to add and remove classes to HTML elements. In this case, you are asked to use `classList.toggle()` so that it adds or removes the `show` class. In the `styles.css` file, notice how the `show` class is used so that the mole class appears in the respective hole:

```
function toggleVisibility(hole){
  // TODO: Add hole.classList.toggle() so that it adds or removes the show class.

  return hole
}
```

**Hint:** If you get stuck, study the [classList MDN docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList) and see how `classList.toggle()` is used in [ this REPL](https://replit.com/@thinkful/chooseHole#script.js).

#### 2. `showAndHide(hole)`

The purpose of this function is to show and hide the mole given a delay time and the hole where the mole is hidden. You'll need to call the `toggleVisibility()` function that you just created. First, call the function so that it adds the `show` class. Then, inside the `setTimeout()`, the `toggleVisibility()` function will also need to be called so that it removes the `show` class. You will also need to set the delay that is given as a parameter.

```js
function showAndHide(hole, delay) {
  // TODO: Call the toggleVisibility() function so that it adds the show class.

  const timeoutID = setTimeout(() => {
    // TODO: Call the toggleVisibility() function so that it removes the show class when the timer times out.

    gameOver();
  }, 0); // TODO: Change the setTimeout() delay to the one provided as a parameter
  return timeoutID;
}
```

**Hint:** Study [this REPL](https://replit.com/@thinkful/showAndHide#script.js) if you get stuck. The REPL has a very similar example that implements the mechanism that you want to implement here. Recall that `setTimeout()` is explained in the _JavaScript and the DOM: Events_ lesson. You can also consult the [`setTimeout()` MDN docs](https://developer.mozilla.org/en-US/docs/Web/API/setTimeout).

#### 3. `showUp()`

This function simply calls the `showAndHide()` function with a specific delay and hole. The function needs to call `setDelay()` and `chooseHole()` to call `showAndHide(hole, delay)`.

```js
function showUp() {
  let delay = 0; // TODO: call setDelay()
  const hole = 0; // TODO: call chooseHole()
  return showAndHide(hole, delay);
}
```

**Hint:** Study [this REPL](https://replit.com/@thinkful/showAndHide#script.js) if you get stuck. The REPL has a very similar example that implements the mechanism that you want to implement here.

**Commit your code**: If you've made notable progress, now might be a good time to make a commit to secure your progress.

#### 4. `gameOver()`

The purpose of this function is simply to determine if the game should continue or stop. The game continues if there is still time (`if(time > 0)`). If there is still time, then `showUp()` needs to be called again so that it sets a different delay and a different hole. If there is no more time, then it should call the `stopGame()` function. The function also needs to return the `timeoutId` if the game continues or the string `"game stopped"` if the game is over. You don't need to worry about the time right now. The time will be addressed in US-05.

```js
function gameOver() {
  // if time > 0:
  //   timeoutId = showUp()
  //   return timeoutId
  // else
  //   gameStopped = stopGame()
  //   return gameStopped
}
```

**Hint:** Study [this REPL](https://replit.com/@thinkful/showAndHide#script.js) if you get stuck. The REPL has a very similar example that implements the mechanism that you want to implement here.

#### 5. `startGame()`

This is the function that starts the game when the `start` button is clicked.

```js
function startGame() {
  // setDuration(10);
  // showUp();
  // return "game started";
}
```

_**Note:** This function is provided to you. You only need to uncomment the code inside the function._

**Commit your code**: If you've made notable progress, now might be a good time to make a commit to secure your progress.

#### Acceptance criteria

1. The `toggleVisibility()` function works as expected and uses `hole.classList.toggle()` to add or remove the `show` class.
2. The `showAndHide()` calls `toggleVisibility()` to show or hide a mole after a delay of time using the `setTimeout()` function provided.
3. The `showUp()` function calls `setDelay()` and `chooseHole()` to set a delay and hole used to call `showAndHide()`.
4. The `gameOver()` function works as described in the pseudocode provided.
5. The `startGame()` function works as expected.

## US-04: Whack!

The moles now show and hide, but nothing happens when a user clicks on them. In this user story, you are tasked to implement the functions that handle the clicking events and scoring.

#### 1. `updateScore()`

This function increments the `points` global variable and updates the scoreboard. Use the `points` global variable that is already defined and increment it by 1. After the `points` variable is incremented, proceed by updating the scoreboard that you defined in the `index.html` file. To update the scoreboard, you can use `score.textContent = points;`. Use the comments in the following function as a guide for your implementation.

```js
function updateScore() {
  // Increment the points global variable by 1 point
  // Update score.textContent with points.
  // Return points;
}
```

#### 2. `clearScore()`

This function is similar to `updateScore()`, but instead of incrementing the scoreboard, it resets it to 0. This is necessary if the game finishes and the player wants to play again.

```js
function clearScore() {
  // set the points global variable to 0
  // update score.textContent
  // return points;
}
```

#### 3. `whack(event)`

This is an event handler that simply calls the `updateScore()` function to increment the score if a mole has been clicked by the player.

```js
function whack(event) {
  // call updateScore();
  // return points;
}
```

**Hint:** Try to implement the solution by yourself and then look at the suggested function implementation in this [REPL](https://replit.com/@thinkful/addEventListeners#script.js). If you don't remember event handlers, you can review the _Event listeners_ lesson from the _JavaScript and the DOM_ module.

#### 4. `setEventListeners(moles)`

You defined an event handler in the previous step. Now, it's time to set the event listeners so that the event handler gets called when a player clicks on a mole.

```js
function setEventListeners() {
  // forEach mole add the whack event handler when a player clicks on the mole.
  // return moles;
}
```

**Hint:** Try to implement the solution by yourself and then look at the suggested implementation for this function in this [REPL](https://replit.com/@thinkful/addEventListeners#script.js). If you don't remember event listeners, you can review the _Event listeners_ lesson from the _JavaScript and the DOM_ module.

**Commit your code**: If you've made notable progress, now might be a good time to make a commit to secure your progress.

#### Acceptance criteria

1. The score points increment by 1, and the scoreboard is updated when `updateScore()` is called.
2. The `clearScore()` function sets the points to 0, and the scoreboard is updated accordingly.
3. `setEventListeners(moles)` adds a click event listener to each of the moles.
4. `whack(event)` calls `updateScore()` when a player clicks on a mole.

## US-05: Timer

The game needs a timer that informs the player how many seconds they have left. You'll need to use `setInterval()` to create a timer. If you need to, go back and review the `setInterval()` function in the _JavaScript and the DOM: Events_ lesson. You may also use the functions provided in [this REPL](https://replit.com/@thinkful/timer#script.js).

#### 1. `startTimer()`

Implement the `startTimer()` function in the game.

```js
function startTimer() {
  timer = setInterval(updateTimer, 1000);
  return timer;
}
```

_**Note:** This is the same function that's provided in [this REPL](https://replit.com/@thinkful/timer#script.js)._

#### 2. `updateTimer()`

Implement the `updateTimer()` function in the game:

```js
function updateTimer() {
  if (time > 0) {
    time -= 1;
    timerDisplay.textContent = time;
  }
  return time;
}
```

_**Note:** This is the same function that's provided in [this REPL](https://replit.com/@thinkful/timer#script.js)._

**Commit your code**: If you've made notable progress, now might be a good time to make a commit to secure your progress.

#### Acceptance criteria

1. `startTimer()` and `updateTimer()` work as expected.
2. The timer displays in the game.

## US-06: Originality

Good job making it this far!

You have a functional game, and now it's time to enhance it with your creativity and originality. This step is crucial, not just for the satisfaction of making something unique but also because potential employers and collaborators will be looking at your work. Your ability to innovate and personalize projects is highly valued in the tech industry, as it showcases your problem-solving skills, creativity, and attention to detail. Let's make your game stand out!

Read the following suggestions and implement whatever you want. There are no unit tests for this user story, but originality will be considered in the rubric.

#### 1. Change the look of the game.

The game looks great, but it looks similar to the games of some other students in the program. Hack the `styles.css` file and make some changes to make your game look unique. You can change the background, the sprites, the fonts, and the general appearance of the game. Why not use zombies or monsters instead of moles? Study and experiment with `styles.css` and see what you can come up with.

#### 2. Audio FX and music

A game without sound FX and music can be pretty boring. Here is a [REPL](https://replit.com/@thinkful/audiofx-and-music#script.js) with an example of how to add audio to your game. Feel free to use your own audio files.

#### 3. Additional features

You can add additional features to your game. Here are some examples: adding more user controls to control difficulty, adding a sprite that takes off points if it gets hit, or adding additional animations.

**Commit your code**: If you've made notable progress, now might be a good time to make a commit to secure your progress.

#### Acceptance criteria

1. There are no unit tests for this user story, but originality and creativity will be considered in the rubric. Consider implementing at least one of the suggested options listed above.

## US-07: Deploying to GitHub

You made it! You finished the first version of your game. Now, it's time to show it to the world so that your friends and potential employers can look at your work. Follow the instructions in the _Git and GitHub_ module to deploy your game so that it becomes part of your portfolio.

#### Acceptance criteria

1. The project is deployed to GitHub.

# Success criteria

Functionality:

- The sprites appear and disappear randomly, and the score is incremented when a player clicks on the sprite.
- The game includes a timer that tells the player how many seconds they have left.
- The game is deployed to GitHub.
- The game presents some aspects of originality and creativity, as specified in US-06.

General code organization:

- Minimal code duplication
- Comments are used to describe the functions.

# Tips

- Start by completing the required HTML elements and then proceed to work on the JavaScript functions. It's recommended that you leave any CSS changes for last. Follow the order of the user stories.
- If you are stuck, take a careful look at the provided resources. If you are still stuck, ask a friend or a mentor for help.
- Read the user stories and tests carefully.# 👜 Catch-A-Bag — Luxury Boutique Edition

**Click START to Slay!**

## 01 — Project Overview

- Developer: Alexzandara Love
- Program: Chegg Skills — Web Development Certificate
- Project: Final Capstone
- Original Game: Whack-A-Mole
- Customized Game: Catch-A-Bag
- Completion: December 2026

### Project Links

- [Play Catch-A-Bag](https://theswankymerchant.github.io/catch-a-bag/)
- [GitHub Repository](https://github.com/TheSwankyMerchant/catch-a-bag)
- [Git Commit History](https://github.com/TheSwankyMerchant/catch-a-bag/commits/main/)

### Game Selection

I selected Whack-A-Mole as my final capstone because
it provided an opportunity to demonstrate JavaScript,
DOM manipulation, event handling, randomization,
timing functions, and creative web design.

I transformed the traditional arcade game into
Catch-A-Bag, an interactive luxury handbag boutique
experience inspired by my personal interest in
fashion, luxury handbags, and entrepreneurship.

The objective is to catch as many handbags as possible
before the 10-second countdown expires.

## 02 — Technologies and Tools

- HTML5
- CSS3
- JavaScript
- Node.js
- npm
- Parcel
- Jest
- Puppeteer
- Visual Studio Code
- Git
- GitHub
- GitHub Pages
- ChatGPT

## 03 — Project Planning and Implementation

I organized development around the seven provided
user stories. My approach was to establish the core
functionality, validate each component incrementally,
customize the visual design, and deploy the application.

| User Story | Implementation                                  |
| ---------- | ----------------------------------------------- |
| US-01      | Establish HTML structure and DOM selectors      |
| US-02      | Implement randomization and difficulty logic    |
| US-03      | Implement handbag visibility and game lifecycle |
| US-04      | Implement scoring and click event listeners     |
| US-05      | Implement countdown timer                       |
| US-06      | Customize the game with original visual designs |
| US-07      | Deploy the application using GitHub Pages       |

### Implementation Strategy

1. Review the starter code and acceptance criteria.
2. Establish a baseline using automated tests.
3. Complete the HTML structure.
4. Implement JavaScript functions incrementally.
5. Run automated tests after major changes.
6. Commit completed functionality using Git.
7. Customize CSS and image assets.
8. Conduct manual gameplay testing.
9. Build and deploy the application.
10. Complete project documentation.

This approach allowed me to isolate defects,
monitor progress, and reduce the risk of introducing
multiple issues simultaneously.

## 04 — Functions, Features, and Algorithms

### Randomization

- `randomInteger(min, max)` generates a random
  integer within a specified range.

- `setDelay(difficulty)` determines how long a
  handbag remains visible based on difficulty.

- `chooseHole(holes)` randomly selects a display
  position and prevents consecutive selections
  of the same position.

### Handbag Visibility

- `toggleVisibility(hole)` toggles the CSS show
  class to reveal or hide a handbag.

- `showAndHide(hole, delay)` uses setTimeout()
  to control how long a handbag remains visible.

- `showUp()` coordinates random position selection
  and display duration.

### Game Lifecycle

- `startGame()` clears the score, initializes
  the countdown, registers event listeners,
  starts the timer, and begins gameplay.

- `gameOver()` determines whether gameplay
  should continue or stop.

- `stopGame()` clears the countdown interval
  when the game ends.

### Scoring

- `updateScore()` increments the player's score
  and updates the scoreboard.

- `clearScore()` resets the score to zero.

- `whack(event)` handles handbag click events
  and updates the score during active gameplay.

- `setEventListeners()` registers click event
  listeners for the handbag sprites.

### Countdown Timer

- `setDuration(duration)` initializes the game
  duration and updates the timer display.

- `startTimer()` uses setInterval() to execute
  the countdown function every second.

- `updateTimer()` decreases the remaining time
  and updates the timer displayed to the player.

## 05 — Originality and Creative Design

I transformed the original Whack-A-Mole game into
an immersive luxury handbag boutique experience.

My objective was to create an environment that
resembled shopping inside an upscale boutique
rather than playing a traditional arcade game.

Customizations include:

- Nine individual handbag designs.
- Custom AL monogram branding.
- Photorealistic luxury boutique background.
- Shoppers browsing handbags and accessories.
- Small leather goods and merchandise displays.
- Marble flooring and gold-accented fixtures.
- Crystal chandelier and floral arrangements.
- Deep espresso serif typography.
- Champagne-colored text shadows.
- Metallic gold floating display shelves.
- Customized Start button and hover effects.
- Coordinated scoreboard and countdown displays.
- Customized gameplay messaging.

I retained the original HTML identifiers and shared
CSS classes to maintain compatibility with the
existing JavaScript functionality and automated tests.

## 06 — Design Decisions and Trade-Offs

### Difficulty and Game Duration

The application supports easy, normal, and hard
difficulty logic.

I selected easy as the default difficulty because
manual testing demonstrated that the longer display
duration provided a more enjoyable experience,
particularly when using a trackpad.

The easy difficulty displays handbags for 1,500
milliseconds. I retained the original 10-second
game duration to maintain the intended gameplay
and compatibility with the provided tests.

### Visual Design

I experimented with several handbag display designs,
including gold oval platforms, white platforms,
luxury gift boxes, and branded shopping bags.

I ultimately selected floating gold shelves because
they provided the cleanest luxury boutique appearance.

The initial background consisted of a champagne
and gold CSS gradient. I later replaced it with
a photorealistic boutique interior to create a
more immersive shopping experience.

The trade-off was an increase in image asset size
and visual complexity.

### Code Compatibility

I retained the original function names, HTML
identifiers, and shared CSS classes to minimize
unnecessary changes to the starter architecture
and preserve automated test compatibility.

### Scope Management

I prioritized the required functionality and
visual originality rather than introducing
unnecessary features.

Audio effects and background music were considered
but intentionally excluded to maintain a clean,
distraction-free experience and control project scope.

### Known Limitations

- Difficulty is configured in JavaScript rather
  than through a player-facing control.
- Custom image assets increase the application size.
- Smaller browser windows may require scrolling
  or adjustments to browser zoom.
- Clicking Start during an active round resets
  the score without restarting the countdown.

## 07 — Challenges and Debugging

### DOM Selectors

Initial errors occurred because required DOM
selectors had not been initialized.

I corrected the declarations using querySelector()
and querySelectorAll() to establish the connection
between the HTML elements and JavaScript.

### Function Organization

During development, some functions were incorrectly
nested within other functions.

I reorganized the functions into their intended
scope and used automated test results to identify
and resolve the errors.

### Timer Behavior

Manual testing identified an issue with the initial
countdown display.

I updated setDuration() to initialize both the
remaining time and the visible timer display.

### Click Detection and Gameplay Speed

During manual gameplay testing, I experienced
difficulty catching some handbags using a trackpad.

I used temporary console logging to investigate
click events and reviewed CSS positioning and
pointer-event behavior.

I selected a longer display duration to improve
the gameplay experience and removed the temporary
debugging statements.

### Restart Behavior

I added a conditional check to prevent multiple
countdown intervals from starting during an
active game.

I also adjusted the placement of clearScore()
to preserve compatibility with the automated tests.

### Background Integration and Readability

After implementing the realistic boutique background,
I identified a text readability issue.

I selected deep espresso lettering (#211509)
and champagne-colored text shadows (#fff4dc)
to improve contrast while maintaining the
luxury aesthetic.

I also removed redundant CSS from an earlier
display design.

### Deployment Configuration

I configured Parcel to generate a production build
using relative asset paths for GitHub Pages.

I encountered Node.js compatibility issues during
development and deployment and used Node Version
Manager to select compatible Node.js versions.

## 08 — Quality Assurance and Testing

I used incremental automated testing and manual
quality assurance throughout development.

### Automated Test Progress

| Development Milestone               | Passed | Total |
| ----------------------------------- | -----: | ----: |
| US-01 — Basic Structure             |     15 |    32 |
| US-02 — Randomization               |     20 |    32 |
| US-03 — Game Lifecycle              |     23 |    32 |
| US-04 — Scoring                     |     25 |    32 |
| US-05 — Countdown Timer             |     32 |    32 |
| US-06 — Gameplay and Design Testing |     32 |    32 |

### Achieved Automated Test Results

- Total tests: 32
- Tests passed: 32
- Tests failed: 0
- Pass rate: 100%

### Manual Quality Assurance

Manual testing included:

- Starting the game.
- Verifying random handbag appearances.
- Confirming handbag visibility.
- Clicking handbags to increase the score.
- Observing the countdown timer.
- Reviewing game completion behavior.
- Testing repeated gameplay.
- Evaluating display duration.
- Reviewing visual appearance and text readability.
- Accessing the deployed GitHub Pages application.

Automated testing helped identify functional
defects, while manual testing helped identify
usability and visual design improvements.

## 09 — AI Assistance and Justification

I used ChatGPT as an AI-assisted learning and
development resource throughout the project.

AI assistance included:

- Reviewing user stories and acceptance criteria.
- Organizing the implementation plan.
- Explaining JavaScript functions and concepts.
- Providing code examples and debugging guidance.
- Interpreting automated test failures.
- Generating custom handbag image assets.
- Generating a photorealistic boutique background.
- Evaluating CSS positioning and text readability.
- Troubleshooting deployment configuration.
- Organizing project documentation.

I used AI assistance to support development,
reduce troubleshooting time, and reinforce my
understanding of web development concepts.

I participated in implementing and testing the
code, evaluating design alternatives, identifying
gameplay issues, and selecting the final design.

AI-generated recommendations were evaluated through
automated testing, manual testing, and review
before being incorporated into the application.

## 10 — Version Control

I used Git and GitHub throughout development
to maintain version control and document
incremental progress.

Commits were created after completing user stories,
resolving defects, improving gameplay, customizing
the visual design, and configuring deployment.

This approach provided a historical record of
development decisions and protected completed work.

[View Git Commit History](https://github.com/TheSwankyMerchant/catch-a-bag/commits/main/)

## 11 — Installation and Deployment

### Local Installation

    git clone https://github.com/TheSwankyMerchant/catch-a-bag.git
    cd catch-a-bag
    npm install

### Start the Application

    npm start

### Run Automated Tests

    npm test

### Create Production Build

    npm run build

### Deploy to GitHub Pages

    npx gh-pages -d dist

The application uses Parcel for production builds
and GitHub Pages for website hosting.

[Launch Catch-A-Bag](https://theswankymerchant.github.io/catch-a-bag/)

## 12 — Supporting Evidence

Supporting project evidence includes:

- Git commit history.
- Automated test results.
- Replit reference screenshots.
- Final application screenshots.
- GitHub Pages deployment evidence.

[View Git Commit History](https://github.com/TheSwankyMerchant/catch-a-bag/commits/main/)

<!-- Insert supporting screenshots here before submission. -->

## 13 — Project Summary

Catch-A-Bag demonstrates my ability to transform
a provided starter application into a functional,
customized web game using HTML, CSS, and JavaScript.
I followed a structured implementation approach,
completing seven user stories and validating
functionality through incremental testing.

Throughout development, I addressed challenges
involving DOM manipulation, function organization,
timer behavior, click detection, visual readability,
and deployment configuration.

The application features nine custom AL handbag
designs, a photorealistic luxury boutique environment,
metallic gold floating shelves, randomized gameplay,
scoring, and a countdown timer.

I used automated testing, manual quality assurance,
version control, and AI-assisted technical guidance
throughout development. I achieved a 100% automated
test pass rate during development and successfully
deployed the application through GitHub Pages.

This project strengthened my understanding of web
development, creative design, debugging, quality
assurance, and application deployment.

---

# Original Capstone Requirements

Steps to complete
To complete this project, you must do the following:

Write code that passes all of the requirements in the project rubric, and submit your GitHub link to the Chegg Skills team.
Go ahead and get started by following the installation steps below. You'll submit your project to the Chegg Skills team when you are finished.

Installation
Fork and clone this repository.
Navigate to the project's folder.
Run npm install to install.
To run the unit tests, run npm test.
Note: It's not required to pass all the unit tests to complete this assignment but it is recommended that you use the tests to deliver a functional game and meet the rubric requirements.

Existing files
Folder/file path Description
index.html The HTML document that holds the game structure. You will need to modify this file so that the tests pass.
src/styles.css The CSS file that holds the styling of the game. You don't need to modify this file for the tests to pass, but you may want to make optional changes to the file to change the appearance.
src/index.js The JS file that holds the functionality of the game. You will need to change this file for the tests to pass.
test/solution.test.js This file holds the unit tests of the game.
Reminder: Secure your progress with regular commits
As you work on this project, let's not forget the golden rule of coding: commit early, commit often. Each commit acts as a snapshot of your progress, safeguarding your work against unexpected issues and showcasing your methodical approach to problem-solving.

Feature complete? Commit it.
Made noticeable progress? Commit it.
Project stretching over days or weeks? That's even more reason to commit regularly.
By committing after completing features or making significant progress, you ensure that your GitHub timeline reflects the depth and breadth of your work. This habit is invaluable, not just for keeping your work secure, but also for demonstrating your dedication and reliability to future employers. It's a practice that sets you apart in the tech world.

So, as you embark on this project, take a moment to review your commit history. Is it a true reflection of your effort and progress? If not, now's the time to update it. Your future self, tackling complex projects and your future employer, assessing your potential, will thank you for this discipline. You're welcome to commit as often as you like.

If you're unsure about uploading your work, revisit the Pushing and Pulling lesson in the Git & GitHub module.

AI Assistance
For your final capstone project, it's crucial that you plan for and use AI tools to support your work—such as for idea generation, debugging, documentation, or helping evaluate possible models—but these tools must supplement, not replace, your own critical reasoning.

This approach is vital for a number of reasons: it nurtures essential critical thinking and problem-solving skills, which are crucial for grasping complex concepts; it prepares you for live coding challenges in technical interviews; it equips you to handle unique professional scenarios where AI tools may not be available; and it guarantees that the assessments genuinely represent your skill level.

While AI tools are beneficial for practice, they should not substitute your effort in assessments. We trust in your commitment to honesty and self-improvement and wish you the best in your learning journey.

User Stories
User stories aren't just tasks; they're your training ground for real-world software engineering. As you work through them:

Interpreting requirements: You'll learn to translate user needs into technical features, a key skill in software development.

Prioritization: Tackling stories in order simulates real project timelines and teaches you to build features systematically.

Problem-solving: Trying to solve challenges independently before seeking help mirrors the self-sufficiency expected in professional roles.

Meeting standards: Adhering to acceptance criteria parallels quality assurance practices, ensuring your work meets user expectations.

Effective communication: Documenting your progress and marking TODOs in code improves clarity and teamwork, crucial in collaborative environments.

Adaptability: Facing and overcoming obstacles enhances your adaptability and promotes continuous learning, essential in the ever-evolving tech landscape.

Each story you complete is a step towards job readiness, embodying the skills and mindset sought after by employers in the tech industry.

Your work should meet the functionality as described in the acceptance criteria of each user story. Find the TODO comments in the code and create the necessary functionality. Try to implement the functionality by yourself and check the hints and REPLs are provided for you if you get stuck.

Good luck - you can do this!

US-01 - Basic game structure
The game needs to have the basic structure for it to function. The game will need a name, some basic board controls such as a start button, a score, and a timer display. The game needs nine holes and moles defined.

1. Add a title to the game, surrounded by h1 tags.
   You need to name your game. The default is whack-a-mole, but you can choose another name depending on the theme that you want to set for the game. Some variations could be whack-a-virus, catch-a-cat, or something else. Surround your title in h1 tags. Besides naming your game, you will also need to assign an id attribute to the h1 tag and set the id attribute's value to a string of "title" for the test to pass. It should look something like this:

<h1 id="title"> My game!! </h1>
2. Add nine holes and moles to the grid in index.html
The index.html file has only two holes defined. The game should have up to nine holes defined. Add the missing holes and moles to the HTML file.

    <div class="grid">
      <div id="hole0" class="hole">
        <div id="mole0" class="mole"></div>
      </div>
      <div id="hole1" class="hole">
        <div id="mole1" class="mole"></div>
      </div>

      <!-- TODO: Add the missing holes and moles to the grid -->

3. Define a start button in index.html
   The game needs a start button so that a player can start playing the game. Use a button tag with start set as the id.

<button id="start">start</button> 4. Use querySelector() or querySelectorAll() to access the elements in index.js
Great! You have defined most of the HTML structure! Now you need to make sure that you can access the elements in JavaScript. Go to src/index.js and take some time to analyze the query selectors. You should see something like this:

const holes = document.querySelectorAll('.hole');
const moles = document.querySelectorAll('.mole');
const startButton = document.querySelector('#start');
// TODO: Add the missing query selectors:
const score; // Use querySelector() to get the score element
const timerDisplay; // use querySelector() to get the timer element.
Use querySelector() to get the missing score and timer elements.

Hint: Review the Selecting elements on the DOM lesson from the JavaScript and the DOM module if you don't remember how to use query selectors. You can also consult the MDN Docs.

Commit your code: If you've made notable progress, now might be a good time to make a commit to secure your progress.

Acceptance criteria
The title is surrounded by h1 tags and has title set as id.
Nine holes and moles are declared in the HTML file as div elements.
A start button is defined in the HTML file.
The missing query selectors for the score and timer were added in the index.js file.
US-02 - Basic game functionality: Randomness
Good job! You have the HTML of your game all set up. Now, it's time to implement some of the game functionality in JavaScript. The moles (or other chosen entity) need to appear and disappear randomly.

1. randomInteger(min, max)
   The function takes two values as parameters to limit the range of the number to be generated. For example, calling randomInteger(0,10) will return a random integer between 0 and 10. Calling randomInteger(10,200) will return a random integer between 10 and 200.

Study this example and implement the randomInteger(min, max) function in index.js.

Note: This function is already implemented for you. You only need to study the REPL and use the code provided.

2. setDelay(difficulty)
   Implement the setDelay(difficulty) function. The moles need to appear and disappear at a certain interval of time. The function takes a difficulty parameter that can have three values: easy, normal, or hard. If difficulty is easy, then the function returns a time delay of 1,500 milliseconds (or 1.5 seconds). If the difficulty is set to normal, it should return 1,000. If difficulty is set to hard, it should return a randomInteger between 600 and 1,200.

setDelay("easy") //> Returns 1500
setDelay("normal") //> Returns 1000
setDelay("hard") //> Returns 856 (returns a random number between 600 and 1200).
Hint: Study the Control flow lesson if you need to review if/else statements.

3. chooseHole(holes)
   Implement the chooseHole(holes) function. This function should select a random hole from the list of holes that you defined. When you call the function, you should make sure that it doesn't return the last hole.

const holes = document.querySelectorAll('.hole');
chooseHole(holes) //> Returns one of the 9 holes that you defined
Feel free to use the following pseudocode as a guide for your implementation.

function chooseHole(holes){
// 1. Generate a random integer from 0 to 8 and assign it to an index variable.
// 2. Get a random hole with the random index (e.g., const hole = holes[index]).
// 3. if hole === lastHole, then call chooseHole(holes) again because you don't want to return the same hole.
// 4. if hole is not the same as the lastHole, then keep track of it (lastHole = hole) and return the hole.
}
Hint: If you get stuck, study this REPL.

Commit your code: If you've made notable progress, now might be a good time to make a commit to secure your progress.

Acceptance criteria
The randomInteger() function works as expected.
The setDelay() function returns the correct values when a difficulty is set.
The chooseHole() function returns a random hole as specified in the pseudocode above.
US-03 - Game flow
In the previous user story, you implemented some of the basic functions necessary for the game to work correctly. Congrats! You are making good progress!

In this user story, you are going to implement the game flow so that a player can start a game and the moles hide and appear randomly using the functions that you created in the previous story.

1. toggleVisibility(hole)
   In the Selecting elements on the DOM lesson in the JavaScript and the DOM module, you learned about the classList() method. Take some time to review the classList MDN docs before you proceed with implementing this function. Previously, you used classList.add() and classList.remove() to add and remove classes to HTML elements. In this case, you are asked to use classList.toggle() so that it adds or removes the show class. In the styles.css file, notice how the show class is used so that the mole class appears in the respective hole:

function toggleVisibility(hole){
// TODO: Add hole.classList.toggle() so that it adds or removes the show class.

return hole
}
Hint: If you get stuck, study the classList MDN docs and see how classList.toggle() is used in this REPL.

2. showAndHide(hole)
   The purpose of this function is to show and hide the mole given a delay time and the hole where the mole is hidden. You'll need to call the toggleVisibility() function that you just created. First, call the function so that it adds the show class. Then, inside the setTimeout(), the toggleVisibility() function will also need to be called so that it removes the show class. You will also need to set the delay that is given as a parameter.

function showAndHide(hole, delay){
// TODO: Call the toggleVisibility() function so that it adds the show class.

const timeoutID = setTimeout(() => {
// TODO: Call the toggleVisibility() function so that it removes the show class when the timer times out.

    gameOver();

}, 0); // TODO: Change the setTimeout() delay to the one provided as a parameter
return timeoutID;
}
Hint: Study this REPL if you get stuck. The REPL has a very similar example that implements the mechanism that you want to implement here. Recall that setTimeout() is explained in the JavaScript and the DOM: Events lesson. You can also consult the setTimeout() MDN docs.

3. showUp()
   This function simply calls the showAndHide() function with a specific delay and hole. The function needs to call setDelay() and chooseHole() to call showAndHide(hole, delay).

function showUp() {
let delay = 0; // TODO: call setDelay()
const hole = 0; // TODO: call chooseHole()
return showAndHide(hole, delay);
}
Hint: Study this REPL if you get stuck. The REPL has a very similar example that implements the mechanism that you want to implement here.

Commit your code: If you've made notable progress, now might be a good time to make a commit to secure your progress.

4. gameOver()
   The purpose of this function is simply to determine if the game should continue or stop. The game continues if there is still time (if(time > 0)). If there is still time, then showUp() needs to be called again so that it sets a different delay and a different hole. If there is no more time, then it should call the stopGame() function. The function also needs to return the timeoutId if the game continues or the string "game stopped" if the game is over. You don't need to worry about the time right now. The time will be addressed in US-05.

function gameOver() {
// if time > 0:
// timeoutId = showUp()
// return timeoutId
// else
// gameStopped = stopGame()
// return gameStopped
}
Hint: Study this REPL if you get stuck. The REPL has a very similar example that implements the mechanism that you want to implement here.

5. startGame()
   This is the function that starts the game when the start button is clicked.

function startGame(){
// setDuration(10);
// showUp();
// return "game started";
}
Note: This function is provided to you. You only need to uncomment the code inside the function.

Commit your code: If you've made notable progress, now might be a good time to make a commit to secure your progress.

Acceptance criteria
The toggleVisibility() function works as expected and uses hole.classList.toggle() to add or remove the show class.
The showAndHide() calls toggleVisibility() to show or hide a mole after a delay of time using the setTimeout() function provided.
The showUp() function calls setDelay() and chooseHole() to set a delay and hole used to call showAndHide().
The gameOver() function works as described in the pseudocode provided.
The startGame() function works as expected.
US-04: Whack!
The moles now show and hide, but nothing happens when a user clicks on them. In this user story, you are tasked to implement the functions that handle the clicking events and scoring.

1. updateScore()
   This function increments the points global variable and updates the scoreboard. Use the points global variable that is already defined and increment it by 1. After the points variable is incremented, proceed by updating the scoreboard that you defined in the index.html file. To update the scoreboard, you can use score.textContent = points;. Use the comments in the following function as a guide for your implementation.

function updateScore() {
// Increment the points global variable by 1 point
// Update score.textContent with points.
// Return points;
} 2. clearScore()
This function is similar to updateScore(), but instead of incrementing the scoreboard, it resets it to 0. This is necessary if the game finishes and the player wants to play again.

function clearScore() {
// set the points global variable to 0
// update score.textContent
// return points;
} 3. whack(event)
This is an event handler that simply calls the updateScore() function to increment the score if a mole has been clicked by the player.

function whack(event) {
// call updateScore();
// return points;
}
Hint: Try to implement the solution by yourself and then look at the suggested function implementation in this REPL. If you don't remember event handlers, you can review the Event listeners lesson from the JavaScript and the DOM module.

4. setEventListeners(moles)
   You defined an event handler in the previous step. Now, it's time to set the event listeners so that the event handler gets called when a player clicks on a mole.

function setEventListeners(){
// forEach mole add the whack event handler when a player clicks on the mole.
// return moles;
}
Hint: Try to implement the solution by yourself and then look at the suggested implementation for this function in this REPL. If you don't remember event listeners, you can review the Event listeners lesson from the JavaScript and the DOM module.

Commit your code: If you've made notable progress, now might be a good time to make a commit to secure your progress.

Acceptance criteria
The score points increment by 1, and the scoreboard is updated when updateScore() is called.
The clearScore() function sets the points to 0, and the scoreboard is updated accordingly.
setEventListeners(moles) adds a click event listener to each of the moles.
whack(event) calls updateScore() when a player clicks on a mole.
US-05: Timer
The game needs a timer that informs the player how many seconds they have left. You'll need to use setInterval() to create a timer. If you need to, go back and review the setInterval() function in the JavaScript and the DOM: Events lesson. You may also use the functions provided in this REPL.

1. startTimer()
   Implement the startTimer() function in the game.

function startTimer() {
timer = setInterval(updateTimer, 1000);
return timer;
}
Note: This is the same function that's provided in this REPL.

2. updateTimer()
   Implement the updateTimer() function in the game:

function updateTimer() {
if (time > 0){
time -= 1;
timerDisplay.textContent = time;
}
return time;
}
Note: This is the same function that's provided in this REPL.

Commit your code: If you've made notable progress, now might be a good time to make a commit to secure your progress.

Acceptance criteria
startTimer() and updateTimer() work as expected.
The timer displays in the game.
US-06: Originality
Good job making it this far!

You have a functional game, and now it's time to enhance it with your creativity and originality. This step is crucial, not just for the satisfaction of making something unique but also because potential employers and collaborators will be looking at your work. Your ability to innovate and personalize projects is highly valued in the tech industry, as it showcases your problem-solving skills, creativity, and attention to detail. Let's make your game stand out!

Read the following suggestions and implement whatever you want. There are no unit tests for this user story, but originality will be considered in the rubric.

1. Change the look of the game.
   The game looks great, but it looks similar to the games of some other students in the program. Hack the styles.css file and make some changes to make your game look unique. You can change the background, the sprites, the fonts, and the general appearance of the game. Why not use zombies or monsters instead of moles? Study and experiment with styles.css and see what you can come up with.

2. Audio FX and music
   A game without sound FX and music can be pretty boring. Here is a REPL with an example of how to add audio to your game. Feel free to use your own audio files.

3. Additional features
   You can add additional features to your game. Here are some examples: adding more user controls to control difficulty, adding a sprite that takes off points if it gets hit, or adding additional animations.

Commit your code: If you've made notable progress, now might be a good time to make a commit to secure your progress.

Acceptance criteria
There are no unit tests for this user story, but originality and creativity will be considered in the rubric. Consider implementing at least one of the suggested options listed above.
US-07: Deploying to GitHub
You made it! You finished the first version of your game. Now, it's time to show it to the world so that your friends and potential employers can look at your work. Follow the instructions in the Git and GitHub module to deploy your game so that it becomes part of your portfolio.

Acceptance criteria
The project is deployed to GitHub.
Success criteria
Functionality:

The sprites appear and disappear randomly, and the score is incremented when a player clicks on the sprite.
The game includes a timer that tells the player how many seconds they have left.
The game is deployed to GitHub.
The game presents some aspects of originality and creativity, as specified in US-06.
General code organization:

Minimal code duplication
Comments are used to describe the functions.
Tips
Start by completing the required HTML elements and then proceed to work on the JavaScript functions. It's recommended that you leave any CSS changes for last. Follow the order of the user stories.
If you are stuck, take a careful look at the provided resources. If you are still stuck, ask a friend or a mentor for help.
Read the user stories and tests carefully.
