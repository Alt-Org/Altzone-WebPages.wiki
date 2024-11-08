# Creating a Pull Request

Completing a feature or fix in your development cycle means it's time to merge those changes through a pull request (PR). This guide provides a streamlined approach for creating a PR, ensuring consistency and efficiency.

## Methods for Creating a Pull Request

### **1. Using GitHub with a Template**
Leverage GitHub's predefined templates to maintain uniformity and structure in your pull request submissions.

   <img width="803" alt="image" src="https://github.com/user-attachments/assets/1b04bbe9-69df-4263-b795-b09b394977a5">

#### **1.1. Set the Branches**
Select `dev` as the base branch and choose your branch as the source branch. This setup ensures that your changes are merged into the right environment.

   <img width="792" alt="image" src="https://github.com/user-attachments/assets/7e053f6d-f3a3-4977-a98b-0a13745fd686">

#### **1.2. Provide Comprehensive Details**
Thoroughly document the changes in your PR to improve clarity and facilitate a smoother review process. While the template serves as a guide, it's advisable to fill out as much information as possible, even though not all fields are mandatory.

   <img width="362" alt="image" src="https://github.com/user-attachments/assets/64dccd99-56de-4053-976c-38884d12fc06">

### **2. Using Visual Studio Code**
For those who prefer working within their IDE, Visual Studio Code offers a **Pull Requests** extension that allows you to create, view, and manage PRs directly. The extension provides a similar experience to using the GitHub website, with the same fields and boxes to fill in, ensuring a consistent PR creation process.

   <img width="400" alt="image" src="https://github.com/user-attachments/assets/08c8dd1b-9201-4351-a316-577565fc6bb5">


## Crafting Your Pull Request Title, Description and Assignee

### **Assignee**
- At First make sure you remember to **Assign** pull request for yourself.

### **Title**
- Your PR title should adhere to your branch naming conventions and clearly summarize the purpose of the changes. This helps maintainers quickly understand what your PR addresses.

### **Description**
- **Issue Link:** Begin the description with `Fixes #issue_number` to automatically link and close the related issue upon merging.
- **Details:** Provide a concise summary of the changes, any context for the modifications, and highlight areas of interest or potential risks that reviewers should consider.


   <img width="500" alt="image" src="https://github.com/user-attachments/assets/2401c7ee-9f60-428c-b707-690bd63d08be">


# Final Steps

After submitting your pull request, you can move on to other tasks. However, ensure that the **CI tests** pass successfully before proceeding. It's also important to monitor the PR for any feedback or requested changes from reviewers and address them promptly. This proactive approach helps ensure that your changes are integrated smoothly into the codebase.

![CI test status image](https://github.com/user-attachments/assets/6aa31780-c1e2-4b9e-9e52-10dbd578c33f)

- Don’t forget to update your branch’s project **status** to **In Review**.

![Project status image](https://github.com/user-attachments/assets/b898b55f-d11a-47c5-a267-59d3bd2f4ce6)

---

# Handling requested changes
![image](https://github.com/user-attachments/assets/15f0b8b0-a96e-4974-aed5-71ad7894c189)

If your pull request receives feedback with requested changes, address these changes promptly to keep the review process moving smoothly. After making the necessary updates, re-request a review from the reviewer to ensure they are aware of the adjustments.

![image](https://github.com/user-attachments/assets/50c551c0-d383-4476-82fd-888c3efce140)

