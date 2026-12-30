# React Projects

Follow this repository to learn React JS through practical, beginner-friendly projects!

# Steps to Create a Form Using React JS

In this project, we will build a form using **React JS**. We will learn how to create different form elements, manage user inputs using React Hooks, and handle form submission and reset actions.

## Step 1. Set Up the React Project Using Vite

Instead of using Create React App, we will use Vite to quickly set up our React project.

Open your terminal and run:

```bash
npm create vite@latest my-react-form --template react
```

Select the following options if prompted:

- **Framework:** React
- **Variant:** JavaScript
- **Linter:** ESLint
- **Add Vite DevTools:** No

## Step 2. Navigate to the Project Directory

After creating the project, navigate to the project folder:

```bash
cd my-react-form
```

## Step 3. Install Dependencies

Install the required project dependencies:

```bash
npm install
```

## Step 4. Start the Development Server

Run the following command to start your React application:

```bash
npm run dev
```

Open the localhost URL displayed in your terminal to view the application in your browser.

## Step 5. Structure the Form Using JSX

Inside the `src` folder, locate `App.jsx` and start creating the form structure using JSX.

Include different form elements such as:

- Text input fields
- Email and password fields
- Textarea
- Radio buttons
- Checkboxes
- Select dropdown
- Submit and reset buttons

## Step 6. Style the Form Using CSS

Use CSS to make the form visually appealing and user-friendly.

You can write your styles in `App.css` or create a separate CSS file for the form.

Focus on:
- Form layout and alignment
- Input field dimensions
- Labels and placeholders
- Button styling
- Spacing and responsiveness
- Hover and focus effects

## Step 7. Use the useState Hook

Import React's `useState` Hook to store and manage form input values.

Create state variables for the different form fields and use them to control the input elements.

## Step 8. Define Event Handlers

Define functions to handle `onChange` events for the form elements.

Update the corresponding state variables whenever the user enters or changes information.

## Step 9. Implement Form Reset and Submission

Implement the following functionalities:

- **Submit:** Handle the submitted form data using an `onSubmit` event handler.
- **Reset:** Clear all form fields and restore their initial values.

Use React state to manage both operations.

## Step 10. Test the Application

Run the application and test all form elements.

Verify that:
- All input fields accept user data.
- Radio buttons and checkboxes work correctly.
- The dropdown allows users to select an option.
- Form submission works as expected.
- The reset button clears the form.
- The form displays correctly on different screen sizes.

## Step 11. Test the Application

After completing the form, follow these steps to run your React application.

Open the terminal in VS Code and execute:

```bash
npm run dev
```

Vite will start the development server and display a local URL, usually:

```text
http://localhost:5173/
```

Open this URL in your browser to view and test your React form.

**Note:** Keep the terminal running while using the application. Press `Ctrl + C` to stop the development server.
---

**Technologies Used:** React JS, Vite, JavaScript, HTML (JSX) and CSS.
