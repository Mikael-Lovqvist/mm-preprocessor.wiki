# Refactoring Plan Addendum

**Author:** ChatGPT  
**Role:** Formatting and structuring additional points

Addendum 1 to [Refactoring plan](Refactoring-plan)

---

## Configuration Tree for Complex Features

### **Purpose:**
A configuration tree will be introduced to handle complex functions more cleanly by:
- Supporting structured configurations instead of multiple function arguments.
- Enabling validation and merging of configuration settings.
- Making it easier to override specific parameters without affecting unrelated settings.

### **Primary Areas of Application:**
#### **1. Template System**
- The current macro pattern approach is limited and requires a better definition structure.
- A configuration tree will:
  - Store tokenization rules and formatting data.
  - Allow merging of style definitions to avoid redundancy.
  - Provide a single entry point for template-related configuration.
  - Support overrides when loading templates.

#### **2. Template Parsing Function**
- The function currently takes a large number of arguments.
- Refactoring it to use a configuration object will:
  - Simplify function calls.
  - Allow defaults and overrides to be defined at different levels.

#### **3. Rule Formatters**
- Instead of being matched by macro pattern name, rule formatters should:
  - Be mapped via a structured configuration.
  - Support aliasing and reuse to avoid redundant definitions.

---

## Additional Considerations

### **Signal Handling Redesign**
- The refactoring plan mentions extracting signal handling but does not specify structure.
- The new file (`cleanup-signal-handlers.js`) should:
  - Provide a dedicated API for registering cleanup hooks.
  - Allow multiple handlers to be installed cleanly without interfering with each other.
  - Be configurable using the same configuration tree approach.

### **Context Binding via Plugins**
- Instead of binding functions manually, a plugin system will:
  - Import `context` dynamically.
  - Define functions locally within the module scope.
  - Allow template expressions to specify required plugins via an ingress declaration.

---

## Next Steps for Implementation
1. **Define the configuration tree structure.**
2. **Integrate it into the template system, template parsing, and rule formatters.**
3. **Modify the parsing functions to accept a configuration object instead of multiple arguments.**
4. **Ensure rule formatters use structured mappings rather than direct macro pattern names.**
5. **Implement signal handling with a clean API for cleanup hooks.**
6. **Refactor context binding into a plugin-based system.**

This addendum ensures that all previously missed details are covered, particularly for handling complex configurations systematically.

