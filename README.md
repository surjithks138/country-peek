# CountryPeek

A React application that lets users search for countries, browse basic information at a glance, and explore detailed data for any country they are curious about.

## 🚀 Project Overview

CountryPeek is built with modern React best practices including:
- **React Router** for navigation between pages
- **Vite** for fast development and building
- **Component-based architecture** for maintainability
- **Responsive design** for all screen sizes

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
├── pages/              # Page components for each route
├── context/            # React Context providers
├── hooks/              # Custom React hooks
├── store/              # Redux store (for Part 5)
├── styles/             # Global CSS files
└── App.jsx            # Main app component with routing
```

## 🛠️ Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR-USERNAME/country-peek.git
cd country-peek
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## 📝 Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview the production build

## 🗺️ Routes

- `/` - Home page with search functionality
- `/country/:name` - Country detail page (Part 3)
- `/favourites` - Favourites page (Part 5)
- `*` - 404 Not Found page

## 🎯 Development Workflow

This project is built incrementally across 6 parts:

1. **Part 1** (Current) - Project Setup and App Shell ✅
2. **Part 2** - API Integration and Country Cards
3. **Part 3** - Country Detail Page
4. **Part 4** - Filtering, Sorting and Theme Toggle
5. **Part 5** - Favourites Feature
6. **Part 6** - Polish, Accessibility and Deployment

## 🔗 Data Source

This application uses the [RestCountries API](https://restcountries.com/) for country data.

## 📄 License

This project is open source and available under the MIT License.