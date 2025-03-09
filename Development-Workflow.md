# 🚀 Development Workflow  

## 🌿 Branching Strategy  

We follow a structured **Git branching strategy** to ensure code quality and maintainability. The `main` branch is the **primary** branch, and all feature development or bug fixes must be done in separate branches before merging via Pull Requests.  

### 🛠 Feature Development  
When developing a new feature, create a branch from `main` using the following naming convention:  

```
feature/{ticket number}-{short-feature-name}
```

✅ **Examples:**  
- `feature/1234-user-authentication`  
- `feature/5678-task-dashboard`  

### 🐞 Bug Fixes  
When fixing a bug, create a branch from `main` using the following naming convention:  

```
bugfix/{ticket number}-{short-bug-description}
```

✅ **Examples:**  
- `bugfix/9876-fix-login-error`  
- `bugfix/5432-fix-task-status-update`  

---

## 🔄 Pull Request (PR) Workflow  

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

---

📌 **Note:** Always follow this branching strategy and PR process to maintain a clean and organized codebase. 🚀  
