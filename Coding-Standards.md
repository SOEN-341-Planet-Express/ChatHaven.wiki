# Coding Standards for ChatHaven 

## 1. Code Formatting

- **Indentation**: Use 2 spaces for indentation.
- **Line Length**: Limit lines to 200 characters for readability.
- **Backend Call**: Use capitalize word for MySQL keyword. 

---

## 2. Naming Conventions

- **Components**:Use PascalCase and descriptive/meaningful name.

- **Files**: Use PascalCase and descriptive/meaningful name in link with their components name.

- **Props**: Use descriptive name and avoid abbreviation unless it is a very common one.

- **State Variable**: Boolean need validation prefix (is, has) 

- **Function**: Use camelCase and descriptive/meaningful name  

- **Handler**: Use 'handle' prefix for clarity

---

## 3. File and Folder Structure

- **Pages**: Route-level views go in the 'pages/' directory (e.g., 'Login.js', 'Marketplace.js', 'Messages.js').
  - Each file represents a top-level route.
- **Backend**: All backend are in the Backend file in the repository. 
- **Frontend**: All backend are in the Backend file in the repository. 

---

## 4. Comments and Documentation

- **Inline Comments**: Add comments to explain complex logic or algorithms.
- **Comments**: Describe the 'why' not the 'what'. 

---

## 5. UseEffect

- **Logic**: Keep `useEffect()` focused and scoped to a single purpose. 



