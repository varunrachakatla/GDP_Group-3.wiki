**Tools Used:**

* Back-end: NodeJS
* Front-end: React Native (iOS/Android)
* Database: MongoDB

**Services Used**
* Algolia : Search-as-a-service platform
* Google Maps API: Integrate Google's Place details 
* Stripe: Payment Integration

## Setting Up MongoDB Connection URL from MongoDB Atlas

1. **Sign in to MongoDB Atlas**: Go to the MongoDB Atlas website (https://www.mongodb.com/cloud/atlas) and sign in to your account.

2. **Select Project and Cluster**: If you haven't created a project and cluster yet, create one by following the on-screen instructions. Once you have a project and cluster set up, select the appropriate project and cluster from the dashboard.

3. **Navigate to Cluster Overview**: Click on the "Clusters" option in the left sidebar to view your clusters. Then click on your desired cluster to open its overview page.

4. **Click on Connect**: In the cluster overview page, you'll find a "Connect" button. Click on it to start the connection setup process.

5. **Choose a Connection Method**: MongoDB Atlas offers several connection methods. For most cases, you'll want to choose "Connect Your Application".

6. **Whitelist Your IP Address**: If you haven't already, you'll need to whitelist your IP address to allow your application to connect to the MongoDB cluster. Click on the "Add Your Current IP Address" button to automatically whitelist your current IP address. Alternatively, you can manually add an IP address or IP range.

7. **Create a MongoDB User**: Next, create a MongoDB user who will have access to your database. Enter a username and password for the new user. Make sure to remember these credentials as you'll need them to connect to your database.

8. **Get Connection String**: MongoDB Atlas will generate a connection string for you to use in your application. This connection string includes the necessary authentication details and other parameters to connect to your cluster. Click on the "Choose a connection method" button to view the connection string.

9. **Customize Connection String**: You can customize the connection string based on your requirements. For example, you can specify the database to connect to and other connection options.

10. **Copy Connection String**: Copy the connection string provided by MongoDB Atlas. It should look something like this:

    ```plaintext
    mongodb+srv://<username>:<password>@<cluster-url>/<database>?retryWrites=true&w=majority
    ```

11. **Use Connection String in Your Application**: Paste the copied connection string into your application's configuration file or environment variables. Replace `<username>`, `<password>`, `<cluster-url>`, and `<database>` with the appropriate values.

12. **Test Connection**: Once you've set up the connection string in your application, test the connection to ensure that your application can connect to the MongoDB cluster successfully.

That's it! You've successfully set up a MongoDB connection URL from MongoDB Atlas.


## Directions to set up a development environment:

**Go to the project repo:** [Project Repo](https://github.com/varunrachakatla/GDP_Group-3.git)
* Before beginning with the installation, make sure your system has java SDK 17 , node and cocoa pods installed. Please follow this link for more information [React Native Env](https://reactnative.dev/docs/environment-setup)
* _**Download and Extract Files:**_ Clone the repository and its contents to the desired location.
* _**Open Project in Visual Studio Code:**_ Launch Visual Studio Code and open the extracted project folder.
* _**Access VS Code Terminal:**_ <br>
•	Click on more Options on the top of the screen.<br>
•	navigate to Terminal.<br>
•	Select New Terminal to open a terminal in VScode.<br>
* _**Navigate to Client Directory:**_ In the terminal, type cd Storegrab and press Enter.
* _**Install Front-End Dependencies:**_ Run the command **npm install** in the terminal and press Enter. Wait for the installation to complete.
* _**Open New Terminal:**_ Click on **"+"** icon to open a new terminal in VS Code.
* _**Navigate to Back-End Directory:**_ In the new terminal, type **cd Backend** and press Enter.
* _**Install Server Dependencies:**_ Run the command **npm install** in the terminal and press Enter. 


## Directions to run the code for testing:

**Go to the project repo:** [Project Repo](https://github.com/varunrachakatla/GDP_Group-3.git)

* _**Download and Extract Files:**_ Clone the repository and its contents to the required location.
* _**Open Project in Visual Studio Code:**_ Launch Visual Studio Code and open the extracted project folder.
* _**Access VS Code Terminal:**_ <br>
•	Click on more Options on the top of the screen.<br>
•	navigate to Terminal.<br>
•	Select New Terminal to open a terminal in VScode.<br>
* _**Navigate to Server Directory:**_ In the terminal, type **cd Backend** and press Enter.
* _**Install Server Dependencies**_: Run the command npm install in the terminal and press Enter. Wait for the installation to complete.
* _**Start Server:**_ Run **npm start** in the terminal. You should see some warnings and the output: **"Connection to DB succeeded"**.
* _**Open New Terminal:**_ Click on **“+”** icon to open a new terminal in VS Code.
* _**Navigate to App Directory:**_ In the new terminal, type **cd Storegrab** and press Enter.
* _**Install App Dependencies:**_ Run the command **npm install** in the terminal and press Enter. 
* _**Start Metro Server:**_ Run the command **npm start** in the terminal. The application should run start a server which has options choose either for Android or iOS dev environment.
* _**Interact with Application:**_ Upon opening the application in the browser, you'll see options to login or signup. Upon successful login, it will redirect to the Home page where you can continue using or testing the application.