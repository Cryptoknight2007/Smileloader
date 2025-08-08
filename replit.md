# Overview

This is an Electricity Savings Calculator web application designed to help users calculate potential energy cost savings with clean energy solutions. The application provides a comprehensive comparison tool that shows different energy cost scenarios over time, helping users make informed decisions about energy protection and reduction plans. It features interactive calculations, data visualization through charts, and the ability to generate PDF reports of the analysis.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The application is built as a single-page web application using vanilla HTML, CSS, and JavaScript. The frontend follows a component-based approach with modular card sections for different input categories:

- **Location Information Card** - Captures user address and zip code data
- **Rate Information Inputs** - Handles electricity rate calculations and averages
- **Scenario Comparison Tool** - Provides interactive buttons to generate different cost scenarios
- **Data Visualization** - Interactive charts using Chart.js for visual representation
- **Report Generation** - PDF export functionality using jsPDF

## UI/UX Design Patterns
The interface uses a modern card-based layout with:
- CSS Grid for responsive form layouts
- Custom CSS properties for consistent theming (navy blue and green color scheme)
- Font Awesome icons for visual enhancement
- Responsive design principles for mobile compatibility
- Shadow effects and rounded corners for modern aesthetics

## Data Processing Logic
The application implements client-side calculations for:
- **Zip Code Rate Mapping** - Applies regional electricity rate increases based on zip codes
- **Average Rate Calculation** - Computes average rates from highest and lowest input values
- **Scenario Generation** - Creates multi-year projections for three scenarios:
  - "As Today" - Current rate trajectory with standard increases
  - "Protection Only" - Lower rate increases with protection plans
  - "Reduction + Protection" - Combined savings from both reduction and protection

## Calculation Engine
The core calculation logic handles:
- Annual compound interest calculations for rate increases
- Monthly to annual cost projections
- Comparative analysis between different energy plans
- Total savings calculations over specified time periods

## External Dependencies

### JavaScript Libraries
- **Chart.js** - Data visualization and interactive charts via CDN
- **jsPDF** - PDF report generation functionality via CDN
- **Font Awesome** - Icon library for UI enhancement via CDN

### No Backend Dependencies
The application operates entirely on the client-side with no server requirements, databases, or external API calls. All calculations and data processing happen in the browser using vanilla JavaScript.