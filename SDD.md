# Smart Hostel Maintenance and Work Order Management System (e-HostelFix)

**BIK20303 Software Design | Group 3 | Section 1**
Prepared for: Dr. Nur Liyana binti Sulaiman

| Name | Matric Number |
|---|---|
| Adham Haikal bin Abul Khair | AI250291 |
| Arinah Husna binti Mohd Noor | AI250059 |
| Mohamad Shair bin Mimhat | AI250162 |
| Haliimatul'Izzaty binti Aswan | AI250105 |

The final report is kept in the `archive/` folder. This file is the living version of the design and is updated through branches and pull requests.

# Chapter 9

## 5.1 Authentication and User Management

```text
FUNCTION login(role, email, password)
    IF email is empty OR password is empty THEN show "Enter your email and password"
    ELSE IF email does not belong to the selected role THEN reject
    ELSE IF password is incorrect THEN reject
    ELSE open the dashboard for role
    END IF
END FUNCTION

FUNCTION signOut()
    clear current role
    show login page
END FUNCTION
```
