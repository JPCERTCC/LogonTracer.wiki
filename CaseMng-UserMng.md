**1. [User Management](#user-management)**  
**2. [Case Management](#case-management)**  

LogonTracer has the function to manage logs for each incident(Case Management) and the function to limit users who can access incident logs(User Management).  
Case Management is available in **Neo4j Enterprise Edition**. For Neo4j Enterprise Edition, please refer to [Neo4j Web](https://neo4j.com/licensing/).

# User Management
  LogonTracer has the following User Management functions:

  * Add User: User added function
    - Check `Administration role` to create an administrator
    - Administrator can use User Management and Case Management functions
  * Delete User: User deletion and suspend function
    - This feature can delete, suspend or activate users

  ![User Management](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/user-manage.png)  

# Case Management
  LogonTracer has the following Case Management functions:

  * Add New Case: Function to create a new case
  * Delete Case: Function to delete cases
  * Add Access to Case: Function to link users who access cases
  * Delete Access to Case: Function to delete access privilege to the case for user

  ![Case Management](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/case-manage.png)  

## How to Use Case Management

  When investigating multiple incidents, you want to separate log management for each incident. LogonTracer can manage logs for each incident case.  
  The following steps are only used for administrator.

### 1. Create a new case

  Create a new case from `Add New Case`.

  ![Add New Case](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/add-new-case.png)  

  After creating a new case, it will be displayed that you are using the created case as follows.

  ![Case Info Bar](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/add-new-case-bar.png)

  By default it uses the `Default` case. The `Default` case is accessible to all users.

### 2. Create a new user

Create a new user from `Add User`.

![Add User](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/signup.png)  

Check `Administration role` to create an administrator.

### 3. Access case settings

  From `Add Access to Case`, link users to access the case.

  ![Add Access to Case](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/casemng.png)  

  If you want to change the access case settings, you can do it from `Delete Access to Case`.

  ![Delete Access to Case](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/delcasemng.png)  

### 4. Delete a case

  When not using the case, delete it from `Delete Case`.

  ![Delete Case](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/delcase.png)  