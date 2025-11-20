# 🍕 Fast React Pizza Co.

A simple React pizza ordering application built with **React** and **Vite**. This app displays a menu of delicious pizzas and allows customers to view available orders based on restaurant hours.

## Features

- 🎨 Responsive UI built with React components
- 📋 Dynamic pizza menu with 6 different varieties
- 💰 Price display for each pizza
- 🚫 "Sold Out" status indicators
- ⏰ Hour-based restaurant status (Open/Closed)
- ⚡ Fast development with Vite HMR (Hot Module Replacement)
- 🔍 ESLint configuration for code quality

## Pizza Menu

- **Focaccia** - Bread with Italian olive oil and rosemary - €6
- **Pizza Margherita** - Tomato and mozzarella - €10
- **Pizza Spinaci** - Tomato, mozzarella, spinach, and ricotta cheese - €12
- **Pizza Funghi** - Tomato, mozzarella, mushrooms, and onion - €12
- **Pizza Salamino** - Tomato, mozzarella, and pepperoni - €15 _(Sold Out)_
- **Pizza Prosciutto** - Tomato, mozzarella, ham, arugula, and burrata cheese - €18

## Tech Stack

- **Frontend**: React 18+
- **Build Tool**: Vite
- **Styling**: CSS
- **Linting**: ESLint

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:

   ```bash
   git clone <https://github.com/Furqan0020/pizza-app-react>
   cd 05-pizza-app
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

The application will open at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── App.jsx          # Main App component with pizza data
├── App.css          # App styling
├── index.css        # Global styles
├── main.jsx         # React entry point
└── assets/          # Static assets

public/
└── pizzas/          # Pizza images
```

## How It Works

- The app displays a header with "Fast React Pizza Co."
- The menu section renders all available pizzas using the `pizzaData` array
- Each pizza component shows the image, name, ingredients, price, and sold-out status
- The footer displays open/closed status based on current hour (12:00 - 22:00)

## Restaurant Hours

- **Open**: 12:00 PM - 10:00 PM
- **Closed**: All other times

## Contributing

Feel free to fork this project and submit pull requests with improvements!

## License

Open source - feel free to use and modify.
