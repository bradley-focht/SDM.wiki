Use case description (explaining technology) for normal user, going through entire process beginning to end utilizing every element of the system for the user (other roles exist, but this one is by far the most extensive)

**Title:** Complete Service Request and Fullfillment

- User navigates to SDM website
   - website uses pass-through authentication to authenticate user with AD credentials. These are the credentials the user logged into the computer with. IE11 and Firefox seem to be capable of this. If this option is not available, then the user must use his or her AD credentials. Either way, this is a function of an API

- User is automatically granted permissions within the system based on their account in AD. 

- User browses the Service Catalogue. 
   - These are pre-packaged bundles from the Service Portfolio that were defined by the Service Manager. The Service Manager has set these up within the system by making simple associations between services. For example, there would be a managed workspace that the user could select and within this, are options such as "New Computer", "New user account", "New Email". Each of those options were defined in the Service Portfolio individually, but are grouped into a package for the user, called a bundle.

- The user selects a Service Request from these predefined bundles, such as create a new user and also procure a new computer. This option requires the new user's name, and other information. These are defined things that were defined by the Service Owner role. 

- The user clicks submit. The SR is then sent to an approver. The user's approver was predefined by the Service Coordinator. This was done in the system by selecting a person from a list of people in AD and setting as the approver for the office, which is then stored in the database. This user's office (which is stored in AD) is then searched in the system for an approver for that office. In this way, the system stores the minimum amount about people as possible. 

- The approver get's an email (or something) and logs into the system. The Appprover has a message on the screen that says the SR is awaiting approval. The Approver may make changes to it. 

- The approver approves it.

- The new user portion of the SR has a pre-created Powershell script that can automate creating users. This script was made by Domain Administrators and is external to SDM and it's creation is outside the scope of this system. The system is just preconfigured with knowledge of the script and a list of required parameters for the script. SDM then makes an asynchronous call via WCF from the server running the MVC web app to the server hosting the WCF service (In this case, the domain controller that is also hosting AD). The WCF application on the server hosts a Powershell application that executes the script and returns the results. The success of the script depends on the Domain Admins. 

- To procure a new computer, the system would send a message to the IT department's ticketing system. In this case, the system will simply make an entry in the database of the required computer, requestor's name, and status as unfulfilled. 

- The system will return a message to the approver and to the requestor that the user account was created successfully (or unsuccessfully at which time they will have to call the service desk) and that the new computer is currently pending fulfillment. 
