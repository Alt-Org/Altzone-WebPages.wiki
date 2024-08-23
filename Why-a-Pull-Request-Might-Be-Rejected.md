# Overview

Submitting a pull request (PR) is an important part of our development process. However, not every PR is accepted immediately. Below are common reasons why a pull request might be rejected, along with guidelines to help you avoid these issues.

## 1. Project Structure Integrity

### Avoid Disrupting the Project Structure

A PR might be rejected if it disrupts the existing project structure. Maintaining a consistent and organized structure is essential for the scalability and maintainability of the project. When making changes, ensure that:

- The directory and file structure remains logical and consistent with the rest of the project.
- Existing patterns and conventions are followed.
- New files or directories are added only when necessary and fit within the current organization.

If your changes require significant restructuring, it’s important to discuss this with the team before proceeding.

## 2. Lack of Documentation

### Write JSDocs with Code Examples

Proper documentation is crucial for ensuring that your code is understandable and maintainable by others. All functions, classes, and complex logic should be accompanied by **JSDoc** comments. These comments should include:

- A description of the function or class.
- Details about parameters and return values.
- Examples of how to use the code.

While thorough documentation is currently recommended rather than required, following this practice will improve the clarity of your code and ease future maintenance.

### Future Requirement: Document Components with Storybook

In the near future, documenting UI components using **Storybook** will become mandatory. Storybook provides visual documentation, making it easier to understand the behavior and appearance of components. Although this is not a current requirement, becoming familiar with Storybook and planning how to document your components will help you stay prepared.

## 3. Testing (Future Requirement)

### Start Writing Tests Now

Testing is not yet a strict requirement, but it is highly recommended to begin writing tests for any new or modified components. Testing ensures that:

- The component's key functionality and edge cases are covered.
- The component behaves as expected under various scenarios.

Adopting a testing strategy now will help align with future requirements and ensure your code is robust and reliable.

## Summary

To increase the likelihood of your PR being accepted, adhere to the following guidelines:

1. **Preserve the project structure**: Avoid making changes that disrupt the existing organization.
2. **Provide thorough documentation**: Use JSDoc for all code and if it possible document components with Storybook(it will be required in the near future).
3. **Start writing tests**: While not mandatory now, writing tests is recommended and will soon become a requirement.

By following these practices, you contribute to a more maintainable and scalable codebase, and your pull requests will be more likely to be accepted.
