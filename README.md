# 🛒 Shopping List App

A simple and interactive **Shopping List App** built with React.js. This application allows users to search for shopping items, filter the list dynamically, and mark items as selected by checking their respective checkboxes.

## ✨ Features

- **Dynamic Search:** Search for specific shopping items using the search input.
- **Real-Time Filtering:** Automatically filters the shopping list as the user types.
- **Item Selection:** Select or deselect items using checkboxes.
- **Visual Feedback:** Selected items are displayed with a strikethrough effect.
- **Optimized Performance:** Uses React Hooks (`useState`, `useMemo`, and `useCallback`) to manage state and optimize rendering.
- **Reusable Component:** Implements the shopping list as an exported React component.

## 🛠️ Technologies Used

- **React.js** – Building the user interface.
- **JavaScript (ES6+)** – Application logic and functionality.
- **React Hooks:**
  - `useState` – Managing search queries and selected items.
  - `useMemo` – Optimizing the filtering operation.
  - `useCallback` – Memoizing the item toggle function.
- **HTML & JSX** – Structuring the application interface.

## 📋 Shopping Items

The application comes with a predefined list of 10 items:

- Apples
- Bananas
- Strawberries
- Blueberries
- Mangoes
- Pineapple
- Lettuce
- Broccoli
- Paper Towels
- Dish Soap

## 📖 How It Works

1. Enter an item name in the search field.
2. The application filters the predefined shopping list based on the search query.
3. Check the box beside an item to mark it as selected.
4. Selected items appear with a strikethrough effect.
5. Uncheck an item to remove its selected status.

## 🎯 Learning Objectives

This project demonstrates practical use of:

- React functional components.
- State management with React Hooks.
- Array methods such as `filter()`, `includes()`, and `map()`.
- Conditional rendering and styling.
- Performance optimization using `useMemo` and `useCallback`.
- Handling user input and checkbox events.
