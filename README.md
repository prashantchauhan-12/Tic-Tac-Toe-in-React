# Tic Tac Toe in React

A simple, interactive Tic-Tac-Toe game built using React. This application allows two players to play the classic game of Xs and Os on a 3x3 grid.

## Features

- **Interactive Gameplay**: Click on the grid cells to place your mark (X or O).
- **Two-Player Mode**: Players take turns marking spaces.
- **Win Detection**: Automatically detects and announces the winner when a player aligns three of their marks horizontally, vertically, or diagonally.
- **Reset Functionality**: Quickly reset the board to start a new game without reloading the page.
- **Responsive Design**: Clean and simple user interface.

## Technologies Used

- **React**: Frontend library for building the user interface.
- **CSS**: Custom styling for the game board and elements.

## Getting Started

To run this project locally, follow these steps:

### Prerequisites

- Node.js and npm installed on your machine.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/prashantchauhan-12/Tic-Tac-Toe-in-React.git
    ```
2.  Navigate to the project directory:
    ```bash
    cd tic-tac-toe-react
    ```
3.  Install dependencies:
    ```bash
    npm install
    ```

### Running the App

Start the development server:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## Deployment

This project is set up for deployment on GitHub Pages.

1.  **Install `gh-pages`**:
    ```bash
    npm install gh-pages --save-dev
    ```
2.  **Add `homepage` to `package.json`**:
    Add the following line to your `package.json`, replacing `your-username` and `repo-name` with your details:
    ```json
    "homepage": "https://your-username.github.io/repo-name"
    ```
3.  **Add `predeploy` and `deploy` scripts**:
    Add these lines to the `scripts` section in `package.json`:
    ```json
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build"
    ```
4.  **Deploy**:
    ```bash
    npm run deploy
    ```

## Contributing

Contributions are welcome! separate Pull Request.
