# Coding Standards for ChatHaven 

## 1. Code Formatting

- **Indentation**: Use 2 spaces for indentation.
- **Line Length**: Limit lines to 200 characters for readability.
- **Backend Call**: Use capitalize word for MySQL keyword. 
- **

---

## 2. Naming Conventions

- **Variables and Functions**: Use 'camelCase' (e.g., 'getUserData').
- **State Naming**: Use descriptive words not random attributes. 
- **Boolean**: Use descriptive action (e.g, 'isAdmin').

---

## 3. File and Folder Structure

- **Pages**: Route-level views go in the 'pages/' directory (e.g., 'Login.js', 'Marketplace.js', 'Messages.js').
  - Each file represents a top-level route.
- **Backend**: All backend are in the Backend file in the repository. 
- **Frontend**: All backend are in the Backend file in the repository. 

---

## 4. Comments and Documentation

- **Function Documentation**: Use JSDoc-style comments for functions and methods.
- **Inline Comments**: Add comments to explain complex logic or algorithms.
- **Comments**: Describe the 'why' not the 'what'. 

---

## 5. UseEffect

- **Logic**: Keep `useEffect()` focused and scoped to a single purpose. 
- **Format**: Avoid placing too much logic inline inside `useEffect`. Instead, define helper functions outside and call them inside.


