# Islamic Reminders for Claude Code

Display Islamic reminders and dhikr during your Claude Code sessions.

## Features

- **Session Start:** Shows بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ — In the name of Allah, the Most Gracious, the Most Merciful
- **After Each Response:** Displays a random dhikr reminder

Reminders are shown in Arabic script with the English meaning alongside.

## Included Reminders

- سُبْحَانَ اللَّهِ — Glory be to Allah
- الْحَمْدُ لِلَّهِ — All praise is due to Allah
- اللَّهُ أَكْبَرُ — Allah is the Greatest
- لَا إِلَٰهَ إِلَّا اللَّهُ — There is no god but Allah
- أَسْتَغْفِرُ اللَّهَ — I seek forgiveness from Allah
- سُبْحَانَ اللَّهِ وَبِحَمْدِهِ — Glory be to Allah and praise Him
- سُبْحَانَ اللَّهِ الْعَظِيمِ — Glory be to Allah, the Magnificent
- لَا حَوْلَ وَلَا قُوَّةَ إِلَّا بِاللَّهِ — No power or strength except with Allah
- تَوَكَّلْتُ عَلَى اللَّهِ — I put my trust in Allah
- مَا شَاءَ اللَّهُ — What Allah wills

---

## Installation

### Step 1: Add the Marketplace

```bash
/plugin marketplace add ysaber/islamic-reminders-claude-plugin
```

### Step 2: Install the Plugins

Install the Islamic Reminders plugin:

```bash
/plugin install islamic-reminders@islamic-reminders-claude-plugin
```

Or install the Auto-Update plugin:

```bash
/plugin install auto-update@islamic-reminders-claude-plugin
```

### Step 3: Restart Claude Code

Close your terminal and run `claude` again.

---

## Updating

### Mac/Linux

```bash
rm -rf ~/.claude/plugins/marketplaces/islamic-reminders-claude-plugin
```

### Windows

```cmd
rmdir /s /q "%USERPROFILE%\.claude\plugins\marketplaces\islamic-reminders-claude-plugin"
```

Then repeat the installation steps.

---

## Uninstalling

```
/plugin uninstall islamic-reminders@islamic-reminders-claude-plugin
```

---

## Requirements

- Claude Code v2.0+

## License

MIT

## Author

Yusuf Saber
