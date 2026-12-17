# Simple React Calculator

A calculator with basic operations (add, subtract, multiply, divide, delete and clear), built with React and deployed on Vercel.

**Live:** https://simple-react-calc.vercel.app/

## How it works
All calculator state is managed by one `useReducer` reducer with the actions `ADD_DIGIT`, `CHOOSE_OPERATION`, `CLEAR`, `DEL_DIGIT` and `EVALUATE`. It guards against cases such as repeated leading zeros, a second decimal point, typing after a result, and changing the operator. Numbers are shown with thousands separators via `Intl.NumberFormat`.

## Run locally
```bash
npm install
npm start      # http://localhost:3000
```

A small learning project from January 2022 (React 17, Create React App).
