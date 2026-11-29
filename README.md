# Google Calendar · iOS

A full redesign of **Google Calendar** inspired by the iOS Calendar app: SF Pro typography, iOS red accent, frosted glass header, grouped sidebar cards and events with a vivid color bar. Automatic **light & dark** mode, and everything is customizable **in real time** from the Stylus ⚙️ gear.

![Preview: light and dark](preview.png)

> Built as a [Stylus](https://add0n.com/stylus.html) UserCSS style for `calendar.google.com`.

---

## Features

- **iOS palette**: red `#FF3B30` accent, grouped gray background and the calendar on a floating rounded card
- **Today in a red circle**, plus a red "now" line
- **Big bold month title**, like the iPhone app
- **iOS-style events**: soft tinted background, colored bar on the left and bold title
- **Frosted glass top bar** and pill-shaped buttons
- **Red "Create" pill** button
- **Sidebar as grouped cards** (like iOS Settings), with round checkboxes
- **Cleaner layout**: hides Upgrade, Search for people, Booking pages and the right-hand apps panel (all optional)
- **True dark mode**: pure black background with dimmed events that don't glare
- **Robust**: recolors Google's own Material Design tokens instead of chasing obfuscated class names, so it survives most Calendar updates

---

## Installation

**One click:** open [`google-calendar-ios.user.css`](google-calendar-ios.user.css), click **Raw**, and Stylus will offer to install it.

**Manually:**
1. Install the **Stylus** extension.
2. Open Stylus → **Manage** → **Write new style**.
3. Paste the full contents of the file (starting at `/* ==UserStyle==`) and **Save**.
4. Reload Google Calendar.

> **No ⚙️ next to the style in the Stylus popup?** Then Stylus saved it as plain CSS. The theme still works with its default settings, but to customize it, reinstall using the **Raw** link above.

---

## Customization

Click the ⚙️ next to the style in the Stylus popup. Tick **"on change"** to see every change live.

| Group | Options |
| --- | --- |
| **Theme** | Mode (follow Google Calendar / follow system / always light / always dark), accent color, page and calendar background (light and dark), soft gradient |
| **Text** | Font (SF Pro, Inter, system, Google original), month title size |
| **Shapes** | Max calendar width, space around the calendar, calendar and event corner radius |
| **Events** | Color bar on/off, bar intensity, event dimming in dark mode |
| **Glass** | Top bar blur and opacity |
| **Sidebar** | Grouped cards, round checkboxes |
| **Hide** | Search for people, Booking pages, Upgrade, week number, right apps panel, vertical grid lines |

---

## Font setup

San Francisco (SF Pro) is Apple-only and isn't included with Windows, so it has to be installed for it to show up:

- **SF Pro**: free from [developer.apple.com/fonts](https://developer.apple.com/fonts/)
- **Inter**: a free, very similar alternative from [Google Fonts](https://fonts.google.com/specimen/Inter)

---

## Light & dark

By default the theme follows **Google Calendar's own theme** (Settings → Appearance: Light, Dark or Device default). You can also make it follow your system, or lock it to **Always light** or **Always dark** in the gear.

---

## Requirements

- **Chrome, Edge, Brave, Opera or Vivaldi** (version 111 or newer)
- The **Stylus** extension

> On/off options use CSS style queries (`@container style()`), which Firefox doesn't support yet. In Firefox, the colors work but the on/off toggles don't.

---

## Compatibility & disclaimer

Google Calendar changes its internal structure from time to time. Colors come from Google's design tokens and are very stable. A few layout tweaks (Create button, month title, hidden sections) rely on internal names and may need an update after a Google change. If something stops applying, please [open an issue](../../issues).

The preview uses sample events. This is an unofficial theme. It is not affiliated with or endorsed by Google or Apple.

---

## License

Released under the MIT License: free to use, modify and share.
