You can follow this as an example while writing PR Description.
 <hr>

TODO:
- [x] Test cases
- [ ] Documentation

<h3>Settings:</h3>
Checkout deiffrent new settings for Overtime.

![Screenshot 2021-06-15 at 3 13 24 PM](https://user-images.githubusercontent.com/32095923/122033117-dc2fde80-cded-11eb-80cc-85d0a2ac2698.png)

<h3>Master Document Type:</h3>

**Overtime Type:**
Users can define multiple parameters like Multipliers, Salary components contributing towards overtime Amount, etc.

![Screenshot 2021-06-15 at 2 58 00 PM](https://user-images.githubusercontent.com/32095923/122029090-3c248600-cdea-11eb-8911-8658ee8a8534.png)

<h3>Transactional Document Type:</h3>

**Overtime Slip(Based on timesheet):**

![image](https://user-images.githubusercontent.com/32095923/122029832-dab0e700-cdea-11eb-8485-5d8a59806746.png)


**Overtime Slip(Based on Attendance):**

![image](https://user-images.githubusercontent.com/32095923/122030326-4f842100-cdeb-11eb-89a8-2505a6f6282c.png)

**Salary Slip:**
Automated to calculate overtime Allowance Based on overtime Slip generated, which will be reflected In Earnings table with references. 

![Screenshot 2021-06-15 at 3 10 37 PM](https://user-images.githubusercontent.com/32095923/122031157-11d3c800-cdec-11eb-8af3-d2c8ad80d71b.png)

**Timesheet:**
You can define Overtime Duration In Time logs in Timesheet 

![image](https://user-images.githubusercontent.com/32095923/122031874-bbb35480-cdec-11eb-86d9-96229e2f40d3.png)


**Attendance:**
Defined Multiple parameters to capture Overtime duration.

![image](https://user-images.githubusercontent.com/32095923/122031740-9888a500-cdec-11eb-865b-2a97b48ae2da.png)


**Shift Type:**
Added Dependent Feilds like Standard Working Time and Allow overtime to automate it through Biometric.

![image](https://user-images.githubusercontent.com/32095923/122033302-06819c00-cdee-11eb-9c94-84df077568e6.png)

<h3>Workflow:</h3> 

- Overtype Creation:
    - HR Manager/User need To define Overtime Type, which can be applicable for Department, Employee, Employee Grade.
    - he/she now select Applicable Salary Components which will contribute towards overtime calculation, and define Multipliers.
   - Save the documents
  
- **Workflow if overtime calculation is based on Timesheet**
   - User will create Timesheet. In Time logs, He will check Is Applicable for Overtime.
   - When checked System Will automatically Fetch Overtime based on the defined Overtime Type.
   - Use need to define, Overtime duration and date. 
   
- **Workflow if overtime calculation is based on Attendance**:
   - Through Biometric Integration and employee check-in.
       - Employee Check-ins Will be automatically Fetch From Biometric Device.
       - System is automated to create Employee Checkin in your ERPNext instance.
       - Based on Employee Check-ins Scheduler will create Attendance and will also calculate Overtime duration.
    - If Shift Management is not being used in your instance you can also Define Overtime Duration manually.

- After the Creation of Attendance/Timesheet. HR Manager/user will create Overtime slip during Payroll.
    -  HR User will Select Employee Based on that System Will Automatic fetch All details like Payroll Frequency, Overtime details.
    - These Overtime Slip will automatic Fetched and the amount will be calculated in the salary slip during payroll.