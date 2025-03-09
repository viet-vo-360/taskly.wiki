# 🌿 Branching Strategy  

We follow a structured **Git branching strategy** to ensure code quality and maintainability. The `main` branch is the **primary** branch, and all feature development or bug fixes must be done in separate branches before merging via Pull Requests.  

## 🛠 Feature Development  
When developing a new feature, create a branch from `main` using the following naming convention:  

```
feature/{ticket number}-{short-feature-name}
```

✅ **Examples:**  
- `feature/1234-user-authentication`  
- `feature/5678-task-dashboard`  

## 🐞 Bug Fixes  
When fixing a bug, create a branch from `main` using the following naming convention:  

```
bugfix/{ticket number}-{short-bug-description}
```

✅ **Examples:**  
- `bugfix/9876-fix-login-error`  
- `bugfix/5432-fix-task-status-update`  

##  💬 Commit Message Format
All commits must follow the standardized format: 

`{id}: {Message}`

### **Rules:**  
- `{id}`: The ticket number related to the change.  
- `{Message}`: A short, descriptive summary of the change.  
- The message should be concise but informative.  

### **Examples:**  

✅ **Valid commits:**  
- `1023: Add User Registration API`  
- `1056: Fix Null Reference Exception In Auth Service`  
- `1078: Update Unit Tests For User Controller`  
- `1099: Refactor Database Migration Scripts`  
- `1120: Optimize Performance In Dashboard`  

❌ **Invalid commits:**  
- `1023 - Add user registration API` (wrong separator)  
- `#1056: fixed issue` (incorrect casing & unnecessary `#`)  
- `update database schema` (missing ticket ID)  
- `1023:Add User Registration API` (missing space after `:`)
---

# 🔄 Pull Request (PR) Workflow  

All changes must go through a **Pull Request (PR)** before being merged into `main`. The process is as follows:  

1. **Create a branch** using the correct naming convention.  
2. **Make changes** and commit them with clear commit messages.  
3. **Push the branch** to the remote repository.  
4. **Open a Pull Request** to merge the branch into `main`.  
5. **Request reviews** from at least one team member.  
6. **Merge the PR** after approval and successful CI/CD checks.  

✅ **Example PR Titles:**  
- 🔹 **Feature:** 1234 - Implement User Authentication (`feature/1234-user-authentication`)  
- 🔹 **Bugfix:** 9876 - Fix login error (`bugfix/9876-fix-login-error`)  

## 📄 Pull Request Checklist  

```
**Summary**
<!-- Provide a brief description of the changes in this PR. What feature or bug does it address? -->  

**Related Ticket**
- Ticket: [#TICKET_NUMBER](LINK_TO_TICKET)  

**PR Requirements**
Before requesting a review, ensure the following:  

- [ ] **Synced with the latest `main` branch** (`git pull origin main && git merge main`)  
- [ ] **No TODO comments** left in the code  
- [ ] **All unit tests are updated** and cover new changes  
- [ ] **Code changes have been demoed to the reviewer**  
- [ ] **This PR is linked to a corresponding ticket**  

**Screenshots (if applicable)**  
<!-- Add screenshots or GIFs to demonstrate UI changes -->  

**Notes for Reviewers** 
<!-- Mention anything reviewers should be aware of -->   
```
---

📌 **Note:** Always follow this branching strategy and PR process to maintain a clean and organized codebase. 🚀  
