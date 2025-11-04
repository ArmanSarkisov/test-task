# Front-End Developer Test Task: Generic Table Component

## 🎯 Objective
Build a **reusable, generic table component** capable of dynamically rendering data from any API response structure.  
The component should be flexible, type-safe, and demonstrate strong state management, clean architecture, and testing practices.

---

## 📋 Requirements

### 1. Generic Data Handling
- The table should automatically adapt to any data structure returned by the API.  
  Examples:  
  - If the API returns `{ a: "val" }`, the table displays one column `a`.  
  - If the API returns `{ a: "val1", b: "val2" }`, the table displays two columns `a` and `b`.  
- No manual column configuration should be required.

### 2. Core Features
- **Sorting:** Local sorting for all columns (ascending/descending).  
- **Search:** Client-side search that filters rows across all columns.  
- **Row Deletion:** Ability to delete individual rows from the table.  
- **Pagination:** Client-side pagination with adjustable page size.  
- **Drag & Drop (Bonus):** Ability to reorder rows using drag and drop.  
  > 💡 This feature is optional but will be considered a strong plus.

### 3. State Management
- All state (data, pagination, sorting, search query, etc.) must be handled using **Effector.js**.  
- The table should be designed as a **reusable component** that can easily be integrated into different projects.

### 4. Technical Stack
- **Language:** TypeScript (mandatory)  
- **Framework:** React  
- **State Management:** Effector.js (mandatory) 
- **Styling:** Any preferred method (e.g. CSS Modules, Tailwind, styled-components)  
- **Testing:** Unit test coverage is a significant plus (e.g. Jest or Vitest with React Testing Library)

---

## 🚀 Deliverables
- A **GitHub repository link** containing the implemented solution.  
- A working demo (can be a local setup or deployed via GitHub Pages, Vercel, etc.).  
- Clean, modular, and maintainable code.  
- A `README.md` file including:
  - Setup and run instructions  
  - Testing instructions (if applicable)  
  - Short explanation of architecture and decisions made  

---

## ⏰ Deadline
You have **3–4 days** to complete the task and share the GitHub repository link.

---

## 🧠 Evaluation Criteria
- Code clarity, structure, and maintainability  
- Correct and efficient use of TypeScript types  
- Proper state management using Effector.js  
- Correct implementation of:
  - Sorting  
  - Search  
  - Pagination  
  - Row deletion  
- **Bonus points for:**
  - Drag-and-drop row reordering  
  - Comprehensive test coverage  
  - Thoughtful component design and reusability  

---

### ✅ Tip
Focus on writing **clean, typed, and maintainable code**. The goal is to show your ability to design reusable UI components and manage state effectively.
