# Installation Guide

### **_Prerequisites_**:  
* Git (optional)
* MySQL Database
* npm 

### **_Steps_**

1- **Clone the Repository**  
Begin by cloning the [This](https://github.com/AmroSousOrg/communi-craft) repository to your local machine. Open your terminal or command prompt and run the following command:
```bash
git clone https://github.com/AmroSousOrg/communi-craft.git
```
or download it as zip file.

2- **Install Dependencies**
Navigate into the project directory and install all dependencies using npm:
```bash
cd communi-craft
npm install
```

3- **Database Setup**   
Create a MySQL database with an appropriate name and ensure that you have the necessary privileges to access it.

4- **Configuration**  
Create a `.env` file in the root directory of your project and add your database connection configuration. Replace the placeholder values with your actual database credentials:
```bash
# .env

DB_HOST=localhost
DB_USER=<your_database_user>
DB_PASS=<your_database_password>
DB_NAME=<your_database_name>

PORT=<server_port>
```  
Don't worry about making tables and associations, because we used `sequelize` ORM, when you run the server it will make tables and associations.

5- **Run the Server**   
you can now start the server by running: 
```bash
npm start
```

6- **Development Access Tokens**  
For development purposes, you can generate access tokens using the `auth-react-sample` module.   
Run the following command to set up authentication:  
```bash
npm run auth
```

### Note   
You can customize the npm commands in the `package.json` file according to your preferences.
Running `npm start` will launch the server in development mode using `nodemon`, which automatically restarts the server when changes are detected in your code.