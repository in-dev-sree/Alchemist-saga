# Alchemist Saga

**Alchemist Saga** is a browser-based educational chemistry simulation game designed for students, educators, and enthusiasts to explore elements, reactions, and substance creation in a safe, interactive environment.

---

## Description

Alchemist Saga allows players to combine elements in a virtual crucible to discover known and new substances. The game features an intuitive drag-and-drop interface, a mixing engine with heuristic rules, and a logging system to track discoveries. It encourages experimentation, learning, and creativity.

**Key Features:**
- Drag-and-drop elements into the crucible.
- Mix elements to form known and unknown substances.
- Log system to track all reactions and discoveries.
- Expandable element library and recipe database.
- Hints and discovery system to guide players.
- Educational focus for chemistry learning.

---

## Folder Structure
```
alchemist-saga/
├─ index.html       # Main HTML file with game structure & UI
├─ style.css        # Styling for layout, panels, and elements
├─ script.js        # Core game logic (slots, mixing engine, UI interaction)
├─ elements.js      # Definitions and properties of all elements
├─ recipes.js       # Database of known recipes
├─ assets/          # Optional: images, icons, sounds
└─ README.md        # Project documentation
```

---

## Installation & Running

1. **Clone or download** the repository.
2. Open the folder in **VS Code**.
3. Install the **Live Server** extension in VS Code.
4. Right-click `index.html` → **Open with Live Server**.
5. The game will launch in your default browser.

> Tip: With Live Server, any changes to HTML, CSS, or JS will automatically refresh in the browser.

---

## How to Play

1. Drag elements from the left panel into the crucible slots.
2. Click **Mix** to attempt a reaction.
3. Successfully created substances appear in the right panel.
4. Use **Clear** to empty the crucible slots.
5. Click **Hint** for suggestions on potential reactions.

---

## Contributing

- Add new elements in `elements.js`.
- Add new recipes in `recipes.js`.
- Improve UI and animations in `style.css`.
- Enhance game logic or features in `script.js`.
- Pull requests are welcome for any educational improvements.

---

## License
This project is for educational purposes. You may use and modify it freely, but please credit the original author.

---

## Acknowledgements

- Built with **HTML, CSS, and JavaScript**.
- Inspired by chemistry learning games and interactive simulation tools.
