# Glicol Language Support for VS Code

Syntax highlighting for [Glicol](https://glicol.org), a computer music language.

### Highlighted Elements

| Element | Example | Color Scope |
|---------|---------|-------------|
| Comments | `// comment` | comment.line |
| Output chain names | `o1:`, `out:` | entity.name.function |
| Reference chain defs | `~mod:`, `~fm:` | variable.other.reference.definition |
| Reference usage | `mul ~mod` | variable.other.reference |
| Tilde prefix | `~` | punctuation.definition.variable |
| Operators | `>>` | keyword.operator |
| Flow control | `speed`, `choose`, `arrange` | keyword.control.flow |
| Oscillators | `sin`, `saw`, `squ`, `tri` | keyword.control.oscillator |
| Sequencer | `seq`, `imp` | keyword.control.sequencer |
| Synths | `sawsynth`, `bd`, `sn` | keyword.control.synthesis |
| Samplers | `sp`, `sample` | keyword.control.sampler |
| Filters | `lpf`, `hpf`, `bpf` | keyword.control.filter |
| Envelopes | `envperc`, `adsr` | keyword.control.envelope |
| Effects | `plate`, `delay`, `reverb` | keyword.control.effect |
| Noise | `noiz`, `noise` | keyword.control.noise |
| Mixers | `mix`, `balance`, `pan` | keyword.control.mixer |
| Math ops | `mul`, `add`, `sub`, `div` | keyword.control.math |
| Meta nodes | `meta` | keyword.control.meta |
| Samples | `\808bd` | string.quoted.other |
| Numbers | `440`, `0.5` | constant.numeric |
| JS blocks | `##...#` | meta.embedded.block.javascript |
| Rhai blocks | `` `...` `` | meta.embedded.block.rhai |

## Customizing Colors

You can customize syntax colors in your VS Code settings:

1. Open Settings (`Ctrl+,`)
2. Search for "workbench.colorCustomizations"
3. Add rules like these. You can check scopes of words with "Inspect Editor Tokens and Scopes" vscode command:

```json
{
  "editor.tokenColorCustomizations": {
    "textMateRules": [
      {
        "scope": "keyword.control.oscillator.glicol",
        "settings": {
          "foreground": "#FF6188"
        }
      },
      {
        "scope": "keyword.control.effect.glicol",
        "settings": {
          "foreground": "#78DCE8"
        }
      },
      {
        "scope": "variable.other.reference.glicol",
        "settings": {
          "foreground": "#FFD866",
          "fontStyle": "italic"
        }
      },
      {
        "scope": "keyword.operator.chain.glicol",
        "settings": {
          "foreground": "#AB9DF2",
          "fontStyle": "bold"
        }
      }
    ]
  }
}
```


## Troubleshooting

- Check that the `.glicol` file extension is recognized
- Check that extension is installed and enabled in vscode
- Reload VS Code window (`Ctrl+Shift+P` > "Reload Window")
- Check the language mode in bottom-right corner (should say "Glicol")
- Manually set language: `Ctrl+Shift+P` > "Change Language Mode" > "Glicol"


## Resources

- [Glicol Official Website](https://glicol.org)
- [Glicol Tour](https://glicol.org/tour)
- [Glicol GitHub](https://github.com/chaosprint/glicol)
