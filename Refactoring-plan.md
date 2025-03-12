# Refactoring Plan

**Author:** ChatGPT  
**Role:** Formatting and structuring raw plan

## Addendum
See https://github.com/Mikael-Lovqvist/mm-preprocessor/wiki/Refactoring-plan-%E2%80%90-Addendum-1

## Overview
This document outlines a refactoring plan to improve the organization, maintainability, and flexibility of the codebase. The refactoring primarily involves restructuring files, introducing new modules, and redesigning certain aspects of the system to better separate concerns and reduce redundancy.

---

## Argument Parsing

### **Files Involved:**
- `argument-flags.js`
- `argument-parser.js`

### **Current Issues:**
- `argument-flags.js` contains both flag class definitions and actual program flags, which should be separated.
- `argument-parser.js` is a single function dependent on `argument-flags.js` but lacks a clear organizational structure.

### **Planned Actions:**
1. Create a subdirectory named `argument-parsing/` to house argument-related files.
2. Move class definitions from `argument-flags.js` into this new directory.
3. Retain a single file in the root for defining program flags.
4. Move `argument-parser.js` into `argument-parsing/`.

---

## Cleanup Handling

### **Files Involved:**
- `cleanup.js`

### **Current Issues:**
- The file combines multiple concerns, including file cleanup logic and signal handling.
- It imports `context.js` to track `temp_dir`, creating an unnecessary dependency.

### **Planned Actions:**
1. Extract signal handling into a separate file.
2. Avoid using a mutable `context` object for tracking `temp_dir`; instead, pass this information via closures when installing exit handlers.

---

## Context Management

### **Files Involved:**
- `context.js`

### **Current Issues:**
- Stores a global object named `context`, which is used by hosted code in the template processor.

### **Planned Actions:**
- Ensure that `context` is only accessed in a controlled manner to avoid unwanted modifications from hosted code.

---

## Function Utilities

### **Files Involved:**
- `function-utils.js`

### **Current Issues:**
- Contains a function that executes JavaScript code in an isolated scope, but does not support `import` statements.

### **Planned Actions:**
- Deprecate this function in favor of a module-based system that executes code in a temporary directory to allow `import` statements.

---

## Main Application Structure

### **Files Involved:**
- `index.js`

### **Current Issues:**
- Contains unrelated functionalities such as:
  - Temporary directory handling
  - Module execution
  - Unbound template function LUT
  - Context binding
  - Main execution logic
- Context binding should be redesigned to use plugins.

### **Planned Actions:**
1. Move temporary directory handling into a dedicated module.
2. Introduce an overarching application state object that references the `context` object, ensuring hosted code cannot directly modify it.
3. Move module execution functionality to `function-utils.js`.
4. Extract template function LUT into a separate file and provide an option to disable loading it.
5. Redesign context binding:
   - Use plugins that import `context` instead of binding functions directly.
   - Allow templates to declare dependencies using an ingress statement, ensuring necessary modules are loaded in the local scope.

---

## Regex Matching and Tokenization

### **Files Involved:**
- `regex-matcher.js`

### **Current Issues:**
- Contains both regex concatenation utilities and advanced tokenization logic, which could be better organized.

### **Planned Actions:**
1. Consider moving the tokenizer into its own module.
2. Place the entire regex-matching system into a subdirectory for better organization.

---

## Template Processing

### **Files Involved:**
- `template.js`

### **Current Issues:**
- Mixes multiple concerns:
  - Macro pattern tracking
  - Macro pattern factories
  - Template class definition
  - File-based template loading
  - Rule format LUT
  - Template parsing
- Macro patterns limit flexibility and should be rethought.
- Formatting logic should not depend on macro pattern names (violates DRY).
- Parsing and configuration should be more structured.

### **Planned Actions:**
1. Separate template class definitions from macro style definitions.
2. Replace macro pattern-based formatting with a more general tokenization and formatting system.
3. Acknowledge the current limitation that macro formatting is only known at expression build time but not at evaluation time; work towards a better long-term solution.
4. Introduce a configuration tree object:
   - Supports merging and validation.
   - Provides an alternative to passing multiple arguments.
   - Enables structured template loading.
5. Ensure rule formatters are mapped based on actual formatting needs rather than macro pattern names.
6. Refactor the template parsing function to leverage the configuration tree.

---

## Summary of Structural Changes

### **New Directories:**
- `argument-parsing/` → Houses `argument-flags.js` (class definitions) and `argument-parser.js`.
- `regex-matching/` → Houses `regex-matcher.js` and potentially a separate tokenizer module.
- `template-processing/` → Houses `template.js` with split concerns.

### **New Modules:**
- `cleanup-signal-handlers.js` → Extracted from `cleanup.js`.
- `temp-directory.js` → Extracted from `index.js`.
- `template-functions.js` → Extracted from `index.js`.

### **Deprecations and Replacements:**
- `function-utils.js` will be deprecated in favor of a module execution system that supports `import` statements.
- Macro pattern formatting will be reconsidered in favor of a more flexible approach.
- Context binding will shift to a plugin-based system rather than direct manipulation.

---

## Next Steps
1. Implement directory restructuring.
2. Move functions into their new respective files.
3. Redesign the template system for better flexibility and reduced redundancy.
4. Implement configuration tree for improved argument handling in template parsing.
5. Introduce plugin-based context binding.

This structured approach ensures a gradual transition without breaking existing functionality while improving maintainability and scalability of the system.

