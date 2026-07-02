<h1>
  <span class="prefix">Project 1 Alternate Assignment:</span>
  <span class="headline">Pearl Collector Game</span>
</h1>

## Goal

Build a very simple browser game using HTML, CSS, and JavaScript.

Your game must use:

* `document.querySelector()`
* `.addEventListener()`
* A variable that tracks the player’s score
* Updates when the player clicks a button


## Game Description

You will build a game called **Pearl Collector**.

The player clicks a button to collect pearls.

Each click adds `1` pearl.

When the player reaches `10` pearls, the game shows a winning message.


## Setup Instructions

Create a new GitHub repo named:

```bash
project-1-alternate
```

Clone the repo to your computer.

Inside the repo, create these files:

```bash
index.html
css/style.css
app.js
```

Your files should be connected correctly:

* `css/style.css` should be linked in `index.html`
* `app.js` should be connected with `defer`


## HTML Requirements

Your page must include:

1. A main heading with the name of your game
2. An `h2` that shows the current pearl count `ex: Pearls collected: 0`
3. A button the player can click `ex: Collect Pearl`
4. A paragraph that shows game messages `ex: Click the button to collect 10 pearls.`

You may add `id` attributes or `class` attributes where needed.


## JavaScript Requirements

In your `app.js` file, you must:

1. Create a variable to store the number of pearls

2. Use `document.querySelector()` to select:

   * The button
   * The `h2`
   * The message paragraph

3. Add a click event listener to the button using `.addEventListener()`

4. Each time the button is clicked:

   * Add `1` to the pearl count
   * Update the `h2`
   * Update the message when the player wins

5. When the player reaches `10` pearls, show this message:

```txt
You won! You collected 10 pearls.
```

## CSS Requirements

Your page should have simple styling.

You must style:

* The page background color or image
* The button
* The heading
* The message text

Your game does not need to look perfect, but it should be clean and readable.


## Minimum Passing Requirements

To pass this assignment, your project must:

* Have an `index.html`, `style.css`, and `app.js` file
* Show the game in the browser
* Use `document.querySelector()`
* Use `.addEventListener()`
* Increase the pearl count when the button is clicked
* Show a winning message at `10` pearls
* Include only basic CSS styling
* Be pushed to GitHub

## Not Required

You do **not** need to use:

* Arrays
* Objects
* Classes
* Multiple pages
* Images
* Audio
* A timer
* A reset button
* A lot of CSS

Keep the game simple and make sure you understand your code.

## Bonus Features

Only try these after the main game works.

You may add:

* A reset button
* A different message at `5` pearls
* A button that becomes disabled after the player wins
* A custom theme, such as space, football, cats, or a cafe


## Submission

Submit your GitHub repo link.

Before submitting, make sure:

* Your code is pushed to GitHub
* Your game opens in the browser
* Your button works
* You are ready to explain your JavaScript line by line to an instructor
