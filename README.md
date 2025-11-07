# AI Adventure Storyteller

This is a single-page website that uses ChatGPT (gpt-4o) to create "choose your own adventure" stories.

You give the AI your character's name, age, and a theme. The AI writes a story and gives you four choices. You pick one, and the story continues!

## Features

* **Dynamic Story:** Every story is unique.

* **Custom Character:** You decide who your character is and what the story is about (like "sci-fi mystery" or "fantasy kingdom").

* **"Craziness" Slider:** This slider lets you control how wild the story gets.

  * **0 (Logical):** A normal, realistic story.

  * **100 (Nonsensical):** A weird, wacky, and unpredictable story.

* **Interactive Choices:** You guide the story by picking from four options.

* **Single-File App:** Everything (HTML, CSS, JS) is in one file.

* **Clean Design:** Uses Tailwind CSS for a clean, modern look.

## How It Works

1. **Setup:** You fill out the form with your OpenAI API Key, character details, and "craziness" level.

2. **Start:** The app sends your details to the AI (ChatGPT).

3. **Get Response:** The AI sends back the first part of the story and four choices in a JSON format.

4. **Show Story:** The app shows you the story and the four buttons.

5. **The Loop:** You click a button. The app sends your choice back to the AI, which writes the *next* part of the story. This repeats until your adventure is over.

## How to Use

1. Open the `ai_adventure.html` file in your browser.

2. Enter your **OpenAI API Key** (it must start with `sk-`).

3. Fill in your character's name, age, and a theme.

4. Set the "Craziness" slider.

5. Click "Start Adventure" and play!

**Note:** Because this app uses an API key, you may need to run it from a local server (like the "Live Server" extension in VS Code) for it to work.
