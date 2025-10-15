# Quick Start Guide

## 🚀 Get Started in 2 Steps

### Step 1: Get the Extension

**Option A:** Download the `.vsix` file if available

**Option B:** Package it yourself (see [`PUBLISHING.md`](PUBLISHING.md) for details)

### Step 2: Install in VS Code/Cursor

1. Open VS Code or Cursor
2. Press `Ctrl+Shift+X` (or `Cmd+Shift+X` on Mac) to open Extensions
3. Click the `...` menu → "Install from VSIX..."
4. Select the `.vsix` file

**Now test it!**

Create a new file `test.glicol`:

```glicol
// Your first Glicol code with syntax highlighting!
o: sin 440 >> mul 0.3
```

**You should now see syntax highlighting! 🎉**

---

## 🎨 What Gets Highlighted?

✅ **Comments** - `// like this`  
✅ **Chain names** - `o1:`, `~mod:`  
✅ **References** - `~mod`, `~t..`  
✅ **Operators** - `>>`  
✅ **Keywords** - `sin`, `seq`, `lpf`, `plate`, etc.  
✅ **Numbers** - `440`, `0.3`  
✅ **Samples** - `\808bd`  
✅ **JavaScript blocks** - `##s()#`  
✅ **Meta blocks** - `` `rhai code` ``

---

## 🔧 Development Mode (Alternative)

Want to test without packaging?

1. Open the `glicol-vscode-support` folder in VS Code/Cursor
2. Press `F5` to launch Extension Development Host
3. A new window opens with the extension loaded
4. Open any `.glicol` file to test

---

## 📝 Example Code

Try this in a `.glicol` file:

```glicol
// Drums and bass pattern
~t1: speed 4.0 >> seq 60 >> bd 0.1 >> mul 0.5

~t2: seq 33_33_ _33 33__33 _33
>> sawsynth 0.01 0.3
>> lpf 1000.0 5.0

// Modulation
~mod: sin 0.5 >> mul 1000 >> add 1200
filtered: noiz 42 >> lpf ~mod 10.0

// Mix with reverb
out: mix ~t.. >> plate 0.1
```

---

## 💡 Tips

- Use `Ctrl+/` to toggle comments
- The `>>` operator chains nodes together
- Chains starting with `~` are references (not played)
- Check `examples/example.glicol` for more syntax examples

---

## 🆘 Troubleshooting

**Syntax not highlighting?**
- Check the file extension is `.glicol`
- Click language mode in bottom-right → Select "Glicol"
- Reload window: `Ctrl+Shift+P` → "Reload Window"

**Extension not working?**
- Make sure you installed the `.vsix` file correctly
- Try uninstalling and reinstalling
- Check VS Code version is 1.60.0 or higher

---

## 📚 Learn More

- Check `README.md` for full documentation
- See `INSTALL.md` for detailed installation guide
- Explore `examples/example.glicol` for syntax samples
- Visit [glicol.org](https://glicol.org) for Glicol tutorials

Enjoy coding music with Glicol! 🎵✨

