# Emoji Width Alignment Fix for Terminal UIs

**Date:** 2025-10-27
**Source:** Cross-terminal width investigation
**Issue:** Emoji alignment breaks in WezTerm/Termux but works in Windows Terminal

---

## The Problem

Some emojis with variation selectors (U+FE0F) render inconsistently across terminals:

| Emoji | Windows Terminal | WezTerm/Termux | Result |
|-------|------------------|----------------|--------|
| ⬆️ (U+2B06 + U+FE0F) | 2 cells | 1 cell | Misalignment |
| ⚙️ (U+2699 + U+FE0F) | 2 cells | 1 cell | Misalignment |
| 🗜️ (U+1F5DC + U+FE0F) | 2 cells | 1 cell | Misalignment |
| 📦 (U+1F4E6) | 2 cells | 2 cells | ✅ Aligned |

**Symptom:** File names with narrow emojis shift left by 1 space, breaking column alignment.

---

## Root Causes

### 0. Match the Width Table to the Terminal

`go-runewidth` does not provide a generic `unicode11` initialization switch. Select a width policy based on the application and terminal/font combination:

```go
import "github.com/mattn/go-runewidth"

condition := runewidth.Condition{EastAsianWidth: true}
width := condition.StringWidth("text")
```

### 1. go-runewidth Bug #76 (Open since Feb 2024)

**Issue:** Variation Selectors incorrectly report width = 1 instead of 0

```go
// WRONG: go-runewidth bug
runewidth.StringWidth("⬆️")  // Returns 2 (base=1 + VS=1)
// Should return 1 (base=1 + VS=0)
```

This causes padding calculations to fail:
- Code thinks "⬆️" is already 2 cells wide
- No padding added
- Terminal renders as 1 cell
- Result: 1 space misalignment

### 2. Terminal Rendering Differences

Different terminals handle emoji + variation selector differently:
- **Windows Terminal:** Honors VS-16 → renders as 2 cells (colorful, wide) - slightly different handling
- **WezTerm/Termux:** Ignores VS-16 for width → renders as 1 cell - **need identical fixes**
- **xterm-compatible terminals:** Width depends on terminal configuration and width-table choice
- **Kitty:** Actively adjusts width based on VS

**No standard exists** - Unicode only defines width at codepoint level, not grapheme level.

---

## The Fix

**Strategy:** Preserve original text. Use a terminal-width library for measurement and compensate only after reproducing the behavior in the affected terminal. Do not globally strip variation selectors.

### Implementation

```go
// In your width calculation function (strips ANSI codes first)
func visualWidth(s string) int {
	// Strip ANSI codes first
	stripped := stripANSI(s)

	// Now use StringWidth on the whole stripped string
	return runewidth.StringWidth(stripped)
}
```

### Terminal Type Detection

```go
// Detect terminal type early in initialization
func detectTerminalType() terminalType {
	// Check for Termux (Android) - BEFORE xterm check
	// Termux sets TERM=xterm-256color, so check PREFIX first
	if strings.Contains(os.Getenv("PREFIX"), "com.termux") {
		return terminalTermux
	}

	// Check for WezTerm
	if os.Getenv("TERM_PROGRAM") == "WezTerm" {
		return terminalWezTerm
	}

	// Check for Windows Terminal
	if os.Getenv("WT_SESSION") != "" {
		return terminalWindowsTerminal
	}

	// Check for Kitty
	if strings.Contains(os.Getenv("TERM"), "kitty") {
		return terminalKitty
	}

	// Fallback
	return terminalGeneric
}
```

---

## Results

**Before fix:**
```
  ⬆️ parent_dir      <-- shifted left by 1 space
  📦 package.tar    <-- correct alignment
  ⚙️ config.ini      <-- shifted left by 1 space
```

**After fix:**
```
  ⬆ parent_dir      <-- aligned (VS stripped, emoji less colorful)
  📦 package.tar    <-- aligned
  ⚙ config.ini      <-- aligned (VS stripped, emoji less colorful)
```

**Trade-off:** Emojis may appear slightly different (less colorful, more text-like) in WezTerm/Termux, but alignment is perfect.

---

## Alternative Approaches (Not Recommended)

### ❌ Emoji Replacement Map
```go
// Replace narrow emojis with always-wide alternatives
replacements := map[string]string{
    "⬆️": "⏫",  // Up arrow → double up
    "⚙️": "🔧",  // Gear → wrench
}
```
**Issue:** Loses semantic meaning, doesn't solve the root problem.

### ❌ Manual Space Addition
```go
// Add extra space after problematic emojis
icon := "⚙️ "
```
**Issue:** Doesn't work reliably - Lipgloss may re-measure width.

### ❌ Zero-Width Joiners (ZWJ)
**Issue:** Makes problems worse, poor terminal support.

---

## Key Takeaways

1. **Always use `StringWidth()`, never `RuneWidth()` for display width**
   - `RuneWidth()` breaks multi-rune emoji like flags, skin tones, emoji+VS

2. **Strip ANSI codes before width calculation**
   ```go
   stripped := stripANSI(text)
   width := runewidth.StringWidth(stripped)
   ```

3. **Terminal-specific compensation is necessary**
   - No universal solution exists
   - Different terminals render emoji differently
   - Detect terminal type and adjust accordingly

4. **Accept the trade-off**
   - Emoji appearance vs. alignment consistency
   - Most users prefer proper alignment

5. **This is a known ecosystem problem**
   - lazygit: Issue #3514 (still open)
   - k9s: Provides `noIcons` config option
   - Lipgloss: PR #563 (still open, trying to improve)
   - go-runewidth: Issue #76 (VS width bug, unfixed)

---

## Related Issues

- **go-runewidth #76** - Variation Selector width bug (OPEN)
- **go-runewidth #59** - "First non-zero width" heuristic limitation
- **Lipgloss #55** - Emoji width causing incorrect borders
- **Lipgloss #563** - PR to improve Unicode width (OPEN, not merged)
- **WezTerm #4223** - Terminal rendering differences discussion

---

## When to Use This Fix

Apply this fix when:
- ✅ Your TUI uses emoji icons for files/folders
- ✅ You support multiple terminal emulators
- ✅ Users report alignment issues in specific terminals
- ✅ You're using `github.com/mattn/go-runewidth` for width calculations

---

## Testing Checklist

When implementing this fix, test in:
- [ ] Windows Terminal (should maintain perfect alignment)
- [ ] WezTerm (should fix alignment, emoji may look different)
- [ ] Termux (Android) (should fix alignment)
- [ ] Kitty (should maintain good alignment)
- [ ] iTerm2 (macOS) (should maintain good alignment)
- [ ] Generic xterm (baseline compatibility)

Test all view modes:
- [ ] List/table views
- [ ] Tree views
- [ ] Split pane layouts
- [ ] Full-screen views

---

## Quick Reference Code Snippet

```go
// Complete minimal implementation
func visualWidth(s string) int {
	// Strip ANSI escape codes
	stripped := stripANSI(s)

	return runewidth.StringWidth(stripped)
}

func stripANSI(s string) string {
	stripped := ""
	inAnsi := false

	for _, ch := range s {
		if ch == '\033' {
			inAnsi = true
			continue
		}
		if inAnsi {
			if (ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z') {
				inAnsi = false
			}
			continue
		}
		stripped += string(ch)
	}

	return stripped
}
```

---

**Status:** Example workaround; validate in the target application and terminal versions.
**Affected Terminals:** Behavior varies by terminal, font, and width library.
