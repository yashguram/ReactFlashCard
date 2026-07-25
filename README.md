# React Flash Cards

A simple and interactive flash cards application built using React.

The project displays a collection of React-related questions. When a user clicks a card, the question is replaced with its answer. Clicking the same card again returns it to the question.

---

## Features

- Display multiple flash cards
- Show a question by default
- Reveal the answer when a card is clicked
- Hide the answer when the same card is clicked again
- Keep only one card selected at a time
- Highlight the selected card
- Render cards dynamically from an array
- Responsive grid-based card layout

---

## Technologies Used

- React
- JavaScript
- HTML
- CSS
- CodeSandbox

---

## React Concepts Practised

This project helped me practise:

- Functional components
- `useState` Hook
- Event handling
- Conditional rendering
- Rendering lists using `map()`
- Passing arguments to event handlers
- Using the `key` prop
- Updating the user interface using state
- Component composition

---

## How It Works

The flash card data is stored inside an array of objects.

```js
const questions = [
  {
    id: 3457,
    question: "What language is React based on?",
    answer: "JavaScript",
  },
];
```

Each card is rendered using the `map()` method:

```jsx
{questions.map((item) => (
  <div key={item.id}>
    <p>{item.question}</p>
  </div>
))}
```

The selected card ID is stored using React state:

```js
const [questionId, setQuestionId] = useState(null);
```

When a card is clicked, its ID is stored in state:

```js
function clickHandler(id) {
  setQuestionId(id !== questionId ? id : null);
}
```

If the clicked card is already selected, the state is reset to `null`.

The application displays either the question or answer depending on the selected card:

```jsx
<p>{questionId === item.id ? item.answer : item.question}</p>
```

---

## Project Structure

```text
React-Flash-Cards/
├── public/
│   └── index.html
├── src/
│   ├── App.js
│   ├── index.js
│   └── styles.css
├── package.json
└── README.md
```

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/yashguram/React-Flash-Cards.git
```

### Navigate to the Project

```bash
cd React-Flash-Cards
```

### Install Dependencies

```bash
npm install
```

### Start the Development Server

```bash
npm start
```

The application will open in the browser.

---

## Learning Outcome

While building this project, I learned:

- How React state controls the user interface
- How to identify the selected item using an ID
- How to render components from an array
- How conditional rendering changes displayed content
- How to toggle state when the same item is clicked
- How React re-renders after a state update
- How to apply CSS classes conditionally

---

## Future Improvements

- Add more flash cards
- Add flash card categories
- Add Previous and Next buttons
- Add card flip animation
- Track correct and incorrect answers
- Add quiz mode
- Add a reset button
- Store flash cards in a separate data file
- Improve mobile responsiveness
- Load questions from an API

---

## Author

**Yash Guram**

Computer Engineering graduate learning React and full-stack web development.

---

## Project Status

Completed as a React state, conditional rendering, and event-handling practice project.