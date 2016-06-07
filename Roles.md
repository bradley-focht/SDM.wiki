Each role can do the actions of the role above, but not the actions of a role below
- **System User Roles**

- User 
  - can view the Service Catalogue
-Requestor 
  - can start a new service request
  - can submit a service request for approval
  - can execute some SR fulfillment scripts (i.e. execute Powershell scripts marked as allowable at this level)
- Approver
  - can approve SRs that were submitted to him or her
  - can execute all SR fulfillments
- Service Level Coordinator
  - can assign Approvers within the Ministry (or division)
- Administrator 
  - can assign Service Level Coordinators

- **System Managers/Exec type people**
- Service Viewer (need a better name)
 - can view the entire Service Portfolio
- Service Owner
  - can update or edit any Service that he or she is assigned permission to
- Service Manager
 - can create new services
 - can assign Service Owners
 - can edit the Service Pipeline
- Administrator
 - can assign Service Manager
 - can edit other things in the database
 
