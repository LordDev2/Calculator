# Calculator PWA

A fast, offline-capable calculator Progressive Web App (PWA) for all devices.

## Features

✨ **Progressive Web App**
- Installable on mobile (iOS & Android) and desktop
- Works fully offline with service worker caching
- Add to home screen capability

🎨 **Beautiful UI/UX**
- Smooth animations and transitions
- Dark mode support
- Responsive design for all devices
- Haptic feedback on button presses (Android)

📱 **Multi-Platform Support**
- iOS splash screens for all device sizes
- Android splash screens and install prompts
- Tablet and iPad optimized layouts
- Safe area inset support

⌨️ **Full Calculator Features**
- Basic arithmetic operations (+, -, *, /)
- Keyboard support (Enter to calculate, Escape to clear, Backspace to delete)
- Error handling with visual feedback
- Clean display interface

## File Structure

```
/
├── index.html           # Main application file
├── manifest.json        # PWA manifest for installation
├── service-worker.js    # Offline caching and service worker
├── images/              # App icons and splash screens
│   ├── icon-*.png      # App icons (96x96 to 512x512)
│   └── splash-*.png    # Splash screens (light & dark)
└── README.md           # This file
```

## Installation

### On Mobile Devices

**iOS:**
1. Open this page in Safari
2. Tap the Share button
3. Tap "Add to Home Screen"
4. Tap "Add"

**Android:**
1. Open this page in Chrome
2. Tap the menu (three dots)
3. Tap "Install app" or "Add to Home screen"
4. Tap "Install"

### On Desktop

**Chrome/Edge/Opera:**
1. Click the "Install" button in the address bar
2. Click "Install"

## Usage

- **Click buttons or use keyboard** to enter numbers and operators
- **Press Enter** to calculate
- **Press Escape** to clear the display
- **Press Backspace** to delete the last digit

## Technical Details

### Technologies Used
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations and gradients
- **JavaScript** - Vanilla JS (no frameworks)
- **Service Worker** - Offline functionality and caching
- **Web App Manifest** - PWA installation metadata

### Browser Support
- Chrome/Edge 42+
- Firefox 44+
- Safari 11.1+ (iOS 11.3+)
- Samsung Internet 4+
- Opera 29+

### Performance
- 100% offline capable after first load
- Instant load with service worker caching
- ~50KB total size (including images)
- Works on slow or no internet connection

## Development

To modify the calculator:

1. Edit `index.html` for structure and styling
2. Modify JavaScript functions in the `<script>` section
3. Update `manifest.json` for PWA settings
4. Replace image files in `images/` folder if desired

## License

This project is open source and available for personal and commercial use.
