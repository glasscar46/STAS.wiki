### User Manual for the Annotation Management System

This user manual provides an overview of how to navigate and interact with the **Annotation Management System**. The system allows users to manage annotation processes, validate annotations, upload datasets, and more. This guide is structured to support all types of users, whether they are annotators, administrators, or others.

---

### 1. **Login and User Authentication**
   The system uses JWT-based authentication to ensure secure login. Users must log in with their username and password.

#### Steps for logging in:
1. Open the app, and navigate to the "Login" page.
2. Enter your **username** and **password** in the input fields.
3. Click the **Login** button.

If the credentials are valid, you will be logged in and redirected to the main interface. If invalid, you will see an error message.

#### Registering a New User:
1. On the "Login" page, choose the **Register** option.
2. Enter your **username**, **password**, and **confirm password**.
3. Click **Register** to create a new account.

> **Note:** Ensure that passwords match before registering.

---

### 2. **Managing the Annotation Process**
   This section provides control over the iterative annotation process. Administrators or authorized users can start a new iteration or view the current iteration's details.

#### Steps to Start a New Iteration:
1. In the "Manage Process" section, check if an iteration is already running.
2. If no iteration is in progress, click **Start Iterative Process**.
3. Wait for the process to initialize. This may take some time based on the system configuration and dataset.

#### View Iteration Details:
1. Navigate to the "Manage Process" section.
2. If an iteration is running, it will display information such as:
   - Iteration position
   - Model ID
   - Start and end time (if available)
   - Status of the iteration
   - Number of samples processed

---

### 3. **Annotation Validation**
   As an annotator, you can review and validate annotations during the iterative process.

#### Steps for validating annotations:
1. Navigate to the "Annotation Validation" section.
2. Review the provided sample text and its annotations (e.g., sequence labels or classification labels).
3. Choose whether to **Accept** or **Reject** the annotation by clicking the respective button.
4. After submitting your decision, you will see a success or error message.

> **Note:** Annotations will be automatically marked as "Accepted" or "Rejected" based on your input.

---

### 4. **Uploading a Dataset**
   Users can upload CSV or JSON datasets, either as annotated or unannotated, to the system.

#### Steps to upload a dataset:
1. Navigate to the "Upload Dataset" section.
2. Choose the file type (CSV or JSON) by clicking the **Upload File** button.
3. Select the dataset file from your local machine.

   - If the dataset is **annotated**, click **Upload Annotated Dataset**.
   - If the dataset is **unannotated**, click **Upload Dataset**.

4. Wait for the upload process to complete. You will receive a success message if the upload was successful.

> **Note:** Ensure the dataset file is in the correct format (CSV or JSON).

---

### 5. **Logging Out**
   Users can log out at any time.

#### Steps for logging out:
1. Navigate to the "Logout" page.
2. Click the **Logout** button.

Once logged out, you will be redirected to the login page.

---

### Error Handling

- **Invalid credentials**: If the login fails, ensure that your username and password are correct.
- **Dataset upload errors**: Ensure that the dataset is in the correct format (CSV or JSON). Check for any syntax issues in the file.
- **Failed annotation validation**: If an annotation submission fails, try again or contact the administrator for support.

---

### Key Features:
- **JWT-based Authentication**: Secure login and session management.
- **Annotation Validation**: Review and validate annotations for accuracy.
- **Dataset Upload**: Upload CSV or JSON datasets for processing.
- **Iterative Process Management**: Start and monitor the annotation process.
- **Error Handling**: Alerts and messages to guide users when something goes wrong.
