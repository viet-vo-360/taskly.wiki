# 🎟️ Ticket Workflow  

All features and bug fixes must go through **tickets**, which are created in the **Task Issues** section of the project. This ensures proper tracking, organization, and accountability in development.  

---

## 📌 Ticket Types  

There are **two types of tickets**:  

- **🛠 Feature** – A new functionality or improvement to the system.  
- **🐞 Bugfix** – A fix for an existing issue or broken functionality.  

---

## 🔄 Ticket Lifecycle  

Each ticket moves through different **statuses** during development:  

1. **🆕 New** – The ticket has been created but not yet assigned to a developer.  
2. **⚙️ In Progress** – A developer is actively working on the ticket.  
3. **🔍 Under Review** – The work is completed, and the changes are being reviewed in a Pull Request.  
4. **✅ Closed** – The ticket is approved, merged, and deployed.  

---

## 🎯 Acceptance Criteria (AC)  

Each ticket must include **Acceptance Criteria (AC)** to define when the work is considered **Done**.  

### **📌 What is Acceptance Criteria?**  
Acceptance Criteria are specific, clear conditions that must be met for the feature or bug fix to be considered complete. They help ensure quality, reduce ambiguity, and provide clear guidelines for testing.  

### **✅ Example of AC for a Feature Ticket**  
**Ticket:** `feature/1234-user-authentication`  
**Acceptance Criteria:**  
- [ ] Users must be able to sign up using an email and password.  
- [ ] Passwords must be encrypted using industry standards.  
- [ ] Users should receive a confirmation email upon registration.  

### **✅ Example of AC for a Bugfix Ticket**  
**Ticket:** `bugfix/9876-fix-login-error`  
**Acceptance Criteria:**  
- [ ] Users should not see a 500 error when logging in.  
- [ ] The error message should clearly state the problem (e.g., "Incorrect password").  
- [ ] The login process should take no longer than 2 seconds.  

---

## 🔗 Related Workflows  

- [🚀 Development Workflow](./Development-Workflow)  

📌 **Note:** Always follow this process to keep tickets organized and ensure smooth development. 🚀  
