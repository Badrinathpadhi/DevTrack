# Code0 AI Development Usage Documentation

> **Important Honesty Notice**
>
> The initial project scaffolding, backend APIs, React UI, and test suite in this workspace were built with AI coding assistance outside the Code0 VS Code Extension because **Code0 (`frigga.code0`) cannot be executed from this automated environment**.
>
> In accordance with Frigga Cloud Labs' assessment requirements, **no Code0 usage has been fabricated**. Before submitting your assessment, install the official Code0 VS Code Extension, perform the five activities below yourself inside VS Code, and replace the `[TO BE COMPLETED AFTER USING CODE0]` sections with your real observations and outcomes.

Official Code0 VS Code Extension:
https://marketplace.visualstudio.com/items?itemName=frigga.code0

---

## How to Complete Your Real Code0 Activities in VS Code

1. Open this folder (`Software Developer Intern`) in **VS Code**.
2. Install **Code0** from the VS Code Marketplace (`frigga.code0`) and sign in if prompted.
3. For each of the 5 activities below:
   - Open the referenced file(s) in VS Code.
   - Ask Code0 the suggested prompt (or write your own).
   - Review Code0's response critically and verify any suggested changes by running the app or tests.
   - Update the activity table below with your actual experience, any diffs you accepted/rejected, and verification steps.
4. Keep your notes clear and concise so you can explain them confidently during the interview.

---

## Activity 1: Understanding & Planning the Application Architecture

- **Development Task**: Review the full-stack MERN architecture of DevTrack and verify separation of concerns between `client/` and `server/`.
- **Suggested Prompt for Code0**:
  > *"Explain the request lifecycle in this repository from a React page calling `api.post('/tasks')` through Express routes, validators, auth middleware, controller, Mongoose model, and error handler. Highlight any edge cases or architectural improvements."*
- **Files to Inspect**: `server/app.js`, `server/routes/taskRoutes.js`, `server/controllers/taskController.js`, `client/src/services/api.js`
- **How Code0 Assisted**: `[TO BE COMPLETED AFTER USING CODE0]`
- **What I Independently Verified**: `[TO BE COMPLETED AFTER USING CODE0 — e.g., confirmed `protect` runs before task controllers and `userId` is checked on every query]`
- **Final Outcome**: `[TO BE COMPLETED AFTER USING CODE0]`

---

## Activity 2: Developing React Dashboard Components

- **Development Task**: Enhance or review the Dashboard analytics UI (`StatCard`, Recharts PieChart/BarChart, responsive layout).
- **Suggested Prompt for Code0**:
  > *"Review `client/src/pages/DashboardPage.jsx` and suggest improvements for accessibility, empty states, or mobile responsiveness in the Recharts visualizations."*
- **Files to Inspect**: `client/src/pages/DashboardPage.jsx`, `client/src/components/StatCard.jsx`
- **How Code0 Assisted**: `[TO BE COMPLETED AFTER USING CODE0]`
- **What I Independently Verified**: `[TO BE COMPLETED AFTER USING CODE0 — e.g., ran `npm run dev:client`, resized viewport to mobile/tablet widths, verified charts render without console errors]`
- **Final Outcome**: `[TO BE COMPLETED AFTER USING CODE0]`

---

## Activity 3: Creating Express REST APIs

- **Development Task**: Review validation, pagination, filtering, and error handling across the REST API endpoints.
- **Suggested Prompt for Code0**:
  > *"Audit `server/controllers/projectController.js` and `server/controllers/taskController.js` for input validation edge cases, query injection risks (especially regex search), and consistent HTTP status codes."*
- **Files to Inspect**: `server/controllers/projectController.js`, `server/controllers/taskController.js`, `server/middleware/errorMiddleware.js`
- **How Code0 Assisted**: `[TO BE COMPLETED AFTER USING CODE0]`
- **What I Independently Verified**: `[TO BE COMPLETED AFTER USING CODE0 — e.g., ran backend tests with `npm test --prefix server` and tested invalid ObjectId / cross-user access]`
- **Final Outcome**: `[TO BE COMPLETED AFTER USING CODE0]`

---

## Activity 4: Integrating MongoDB Models & Database Operations

- **Development Task**: Inspect Mongoose schemas, compound indexes, password hashing hooks, and cascade deletion logic.
- **Suggested Prompt for Code0**:
  > *"Analyze `server/models/User.js`, `server/models/Project.js`, and `server/models/Task.js`. Are the indexes optimal for dashboard stats and task filtering? Explain how password hashing and `toJSON` protect sensitive data."*
- **Files to Inspect**: `server/models/User.js`, `server/models/Project.js`, `server/models/Task.js`, `server/config/db.js`
- **How Code0 Assisted**: `[TO BE COMPLETED AFTER USING CODE0]`
- **What I Independently Verified**: `[TO BE COMPLETED AFTER USING CODE0 — e.g., verified stored passwords are bcrypt hashes and deleted projects cascade-remove associated tasks]`
- **Final Outcome**: `[TO BE COMPLETED AFTER USING CODE0]`

---

## Activity 5: Debugging, Refactoring & Testing

- **Development Task**: Run and review automated tests (`server/tests/api.test.js` and `client/src/test/helpers.test.jsx`) and add at least one new test case or bug fix with Code0.
- **Suggested Prompt for Code0**:
  > *"Review `server/tests/api.test.js` and identify one missing edge-case test (for example: updating a task to reference another user's projectId, or sorting tasks by `-dueDate`). Write the test case."*
- **Files to Inspect**: `server/tests/api.test.js`, `client/src/test/helpers.test.jsx`
- **How Code0 Assisted**: `[TO BE COMPLETED AFTER USING CODE0]`
- **What I Independently Verified**: `[TO BE COMPLETED AFTER USING CODE0 — e.g., executed `npm test --prefix server` and `npm test --prefix client` and confirmed all tests pass]`
- **Final Outcome**: `[TO BE COMPLETED AFTER USING CODE0]`

---

## Summary: Tools Distinction

| Development Stage | Tool Used |
| --- | --- |
| Initial scaffolding, REST API, React UI, tests & documentation templates | Antigravity AI coding assistant |
| Code review, architecture walkthrough, edge-case audit & final verification | Code0 VS Code Extension (`frigga.code0`) — *to be completed by candidate* |
