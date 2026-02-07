# 🏥 MedSupply AI

Medical Supply Intelligence & Forecasting System - A React-based frontend application for managing medical supply inventory, demand forecasting, and procurement recommendations.

## 📋 Features

- **Role-Based Access**: Select from Supply Chain Manager, Inventory Analyst, or Procurement Officer roles
- **Demand Forecasting**: View predicted demand for medical supplies with confidence levels
- **Stockout Risk Alerts**: Monitor critical inventory levels and receive priority-based alerts
- **Procurement Recommendations**: Get AI-powered suggestions for purchase orders with cost savings
- **Interactive Dashboard**: Clean, modern UI with responsive design
- **Real-time Updates**: Simulated data updates and user feedback messages

## 🚀 Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm (comes with Node.js)

### Installation

1. Navigate to the project directory:
```bash
cd MedSupplyAI_Irfan
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open your browser and visit:
```
http://localhost:3000
```

The application will automatically open in your default browser.

## 📁 Project Structure

```
MedSupplyAI_Irfan/
├── public/
│   └── index.html              # HTML template
├── src/
│   ├── components/
│   │   ├── Login.js            # Role selection component
│   │   ├── Login.css
│   │   ├── Dashboard.js        # Main dashboard container
│   │   ├── Dashboard.css
│   │   ├── DemandForecast.js   # Demand forecasting display
│   │   ├── DemandForecast.css
│   │   ├── StockoutAlerts.js   # Risk alerts component
│   │   ├── StockoutAlerts.css
│   │   ├── ProcurementRecommendations.js  # Purchase recommendations
│   │   └── ProcurementRecommendations.css
│   ├── App.js                  # Main app component
│   ├── App.css
│   ├── index.js                # App entry point
│   └── index.css               # Global styles
├── package.json                # Dependencies and scripts
└── README.md                   # This file
```

## 🎯 How to Use

1. **Login/Role Selection**:
   - On the landing page, select your role (Manager, Analyst, or Purchaser)
   - Click "Access Dashboard" to enter the application

2. **Dashboard Overview**:
   - **Demand Forecast Section**: View predicted demand for the next week or month
   - **Stockout Alerts**: Monitor critical inventory items that need attention
   - **Procurement Recommendations**: Review suggested purchase orders

3. **Interactive Features**:
   - Switch between weekly and monthly forecasts
   - Click on procurement recommendations to view detailed information
   - View role-specific messages and actions
   - Logout anytime to switch roles

## 🎨 Technologies Used

- **React** (v18.2.0) - UI framework
- **CSS3** - Styling and animations
- **React Hooks** - State management
- **Create React App** - Build tooling

## 📊 Sample Data

The application uses static/sample data for demonstration purposes:
- 5 medical supply items in demand forecast
- 5 stockout risk alerts with varying severity levels
- 4 procurement recommendations with cost estimates
- All data is frontend-only with no backend integration

## 🔧 Available Scripts

- `npm start` - Run the app in development mode
- `npm build` - Build the app for production
- `npm test` - Run tests (if configured)

## 💡 Student Project Notes

This is a frontend-only React application created as a student project. It demonstrates:
- Component-based architecture
- State management with React Hooks
- Responsive design principles
- Clean code organization
- User experience best practices

**No backend or database is required** - all data is simulated within the frontend.

## 🌟 Future Enhancements (Ideas)

- Backend API integration
- Real-time data updates
- User authentication system
- Data visualization charts
- Export reports functionality
- Mobile app version

## 📝 License

This is a student project created for educational purposes.

## 👤 Author

**Irfan**  
AIML 515 - Week 2 Assignment

---

**Note**: This application is for demonstration purposes only and uses simulated data. No actual medical supply management is performed.
