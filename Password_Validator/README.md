# React Password Strength Checker

This project demonstrates how to check password strength using React JS and the `validator` npm package.

## Creating a React Application and Installing Modules

**Step 1: Create a React Application**

Create a new React application using Vite:

```bash
npm create vite@latest password-strength-checker -- --template react
```

Select the following options if prompted:

- Framework: React
- Variant: JavaScript
- Linter: ESLint
- Add Vite DevTools: No

**Step 2: Navigate to the Project Directory**

After creating your project folder, navigate to it using:

```bash
cd password-strength-checker
```

**Step 3: Install Dependencies**

Install the required project dependencies:

```bash
npm install
```

**Step 4: Install the Validator Module**

Install the `validator` package to check password strength:

```bash
npm install validator
```

## Project Structure

The project structure will look something like this:

```text
password-strength-checker/
│
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

## Dependencies

The `package.json` file will include the following dependencies (versions may vary):

```json
"dependencies": {
  "react": "...",
  "react-dom": "...",
  "validator": "..."
}
```

## App.jsx

Write the following code in the `App.jsx` file.

Here, `App` is our default React component. We use the `useState` Hook to manage the password validation message and the `validator` package to determine whether the entered password meets the required strength criteria.

The password is considered strong if it satisfies all the following conditions:

- Minimum length of 8 characters.
- At least one lowercase letter.
- At least one uppercase letter.
- At least one number.
- At least one special character.

## Running the Application

Start the Vite development server using:

```bash
npm run dev
```

Open the localhost URL displayed in your terminal (usually `http://localhost:5173/`) in your browser.

## Expected Output

- Enter a password in the input field.
- If the password satisfies all the specified conditions, the message **"Is Strong Password"** appears in green.
- Otherwise, the message **"Is not a Strong Password"** appears in red.

## Technologies Used

- React JS
- Vite
- JavaScript
- HTML (JSX)
- CSS
- Validator (NPM Package)
