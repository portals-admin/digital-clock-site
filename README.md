# Digital Clock Website

A beautiful, real-time digital clock with modern styling and responsive design.

## Features

- **Real-time Clock Updates**: Displays hours, minutes, and seconds that update every second
- **Current Date Display**: Shows the full date with day name and formatted date
- **Modern UI**: Glass-morphism design with gradient background and smooth animations
- **Responsive Design**: Optimized for all screen sizes, from mobile to desktop
- **No Dependencies**: Pure HTML, CSS, and JavaScript - no frameworks required

## Project Structure

```
├── index.html      # Main HTML file with clock structure
├── styles.css      # Modern styling with animations and responsive design
├── script.js       # JavaScript for real-time clock updates
└── README.md       # Project documentation
```

## Setup Instructions

### Quick Start

1. **Clone or download the project** to your local machine

2. **Open the website** in your browser:
   - **Option 1**: Double-click `index.html` to open it directly
   - **Option 2**: Serve with a local HTTP server:
     ```bash
     # Using Python 3
     python3 -m http.server 3000

     # Using Python 2
     python -m SimpleHTTPServer 3000

     # Using Node.js (if available)
     npx http-server -p 3000
     ```

3. **Access the clock**:
   - If using Option 1: The clock should appear immediately
   - If using Option 2: Open `http://localhost:3000` in your browser

## How It Works

- **HTML**: Provides the structure with a time display element and date element
- **CSS**: Creates a modern glassmorphism design with:
  - Gradient background (purple/blue)
  - Frosted glass effect using backdrop-filter
  - Smooth animations and glow effects
  - Responsive breakpoints for mobile devices
- **JavaScript**: Updates the clock every second with:
  - Formatted 24-hour time (HH:MM:SS)
  - Full date with day name
  - Immediate initial update, then continuous updates

## Browser Compatibility

Works on all modern browsers that support:
- ES6 JavaScript (Arrow functions, template literals)
- CSS backdrop-filter
- CSS Grid/Flexbox

## Customization

### Change the Time Format
Edit `script.js` to modify the time formatting:
```javascript
// Change to 12-hour format
const hours12 = now.getHours() % 12 || 12;
```

### Customize Colors
Edit `styles.css` to change the gradient background:
```css
background: linear-gradient(135deg, #YOUR_COLOR_1 0%, #YOUR_COLOR_2 100%);
```

### Adjust Font Sizes
Modify the `font-size` values in `styles.css` for different screen sizes.

## License

Free to use and modify for any purpose.