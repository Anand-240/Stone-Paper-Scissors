# ✊📄✂️ Rock Paper Scissors Game

A fun and interactive **Rock Paper Scissors** game built using **HTML, CSS, and JavaScript**.  
Challenge the computer, track your score, and enjoy smooth visual feedback!

---

## 🎮 Features

- 🖱️ **Clickable UI** – Choose Rock, Paper, or Scissors  
- 🤖 **Smart computer opponent** – picks randomly each round  
- 📊 **Real-time score tracking** – for you and the computer  
- 🎉 **Visual feedback** – shows Win, Lose, or Draw in style  

---

## 🤖 How the Computer Chooses

The computer uses random logic:

```javascript
const randIdx = Math.floor(Math.random() * 3);
```

- Generates a random number: `0`, `1`, or `2`  
- Maps that number to: `rock`, `paper`, or `scissors`  

Simple and unpredictable, just like a real opponent!

---

## 🕹️ How to Play

1. 📥 Clone or download this repository.  
2. 🌐 Open `index.html` in your browser.  
3. ✊ Click on **Rock**, 📄 **Paper**, or ✂️ **Scissors** to play.  
4. 🧠 The computer will make its move.  
5. 🏆 The result and updated scores will be shown instantly!  

---

## 📁 Project Structure

```
.
├── app.js              # Game logic (JavaScript)
├── index.html          # Main HTML file
├── style.css           # CSS styling
├── rock.png            # Rock image
├── paper.png           # Paper image
└── scissors.png        # Scissors image
```

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

💡 *Feel free to customize the styles, add animations, or make it multiplayer!*  
Let the battle begin! 🥊
