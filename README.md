# Electricity Savings Calculator

A modern, responsive web application that helps users calculate potential energy cost savings with clean energy solutions. The calculator provides comprehensive comparison tools showing different energy cost scenarios over time, helping users make informed decisions about energy protection and reduction plans.

## Features

- **Interactive Cost Calculations** - Compare three scenarios: "As Today", "Protection Only", and "Reduction + Protection"
- **Visual Data Representation** - Interactive charts using Chart.js for clear cost comparisons
- **PDF Report Generation** - Export detailed savings reports using jsPDF
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI** - Clean energy company appearance with navy blue, green, and white color scheme

## Technology Stack

- **Frontend**: Vanilla HTML5, CSS3, JavaScript
- **Charts**: Chart.js
- **PDF Generation**: jsPDF
- **Icons**: Font Awesome
- **No Backend Required** - Runs entirely in the browser

## Getting Started

### Prerequisites

No special requirements - just a modern web browser.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/electricity-savings-calculator.git
cd electricity-savings-calculator
```

2. Open `index.html` in your web browser, or serve with a simple HTTP server:
```bash
# Using Python 3
python3 -m http.server 5000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:5000
```

3. Navigate to `http://localhost:5000` in your browser.

## Usage

1. **Enter Location Information** - Provide your address and zip code
2. **Input Rate Information** - Enter your lowest and highest electricity rates
3. **Configure Scenarios** - Set up different cost scenarios with various increase rates
4. **Generate Calculations** - Click the scenario buttons to calculate projections
5. **View Results** - Analyze the 25-year projections, charts, and summary cards
6. **Download Report** - Export your analysis as a PDF

## File Structure

```
electricity-savings-calculator/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── README.md           # Project documentation
└── LICENSE             # MIT License
```

## Features in Detail

### Calculation Engine
- Annual compound interest calculations for rate increases
- Monthly to annual cost projections
- Comparative analysis between different energy plans
- Total savings calculations over 25-year periods

### Design System
- **Colors**: Navy blue (#1e3a8a), Green (#059669), White (#ffffff)
- **Typography**: System fonts for optimal performance
- **Layout**: CSS Grid and Flexbox for responsive design
- **Components**: Card-based UI with modern shadows and transitions

### Responsive Breakpoints
- **Desktop**: 1200px+ (full multi-column layout)
- **Tablet**: 768px-1199px (adaptive grid)
- **Mobile**: <768px (single column)
- **Small Mobile**: <480px (optimized spacing)

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Chart.js for data visualization
- Font Awesome for icons
- jsPDF for report generation