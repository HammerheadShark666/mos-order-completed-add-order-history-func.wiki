### Azure Function - Add Order History (**mos-order-completed-add-order-history-func**)

The **mos-order-completed-add-order-history-func** is a service bus triggered Azure function.  

When an order is set to completed, the order details are placed onto the Service Bus (**sbns-microservices-order-system**) queue **sbq-order-completed**. The **mos-order-completed-add-order-history-func** picks up the message from the queue and saves it to the database as the order history.  

Then the order id is placed onto the Service Bus (**sbns-microservices-order-system**) queue (**sbq-order-history-added**).  Another function 
[mos-order-history-added-delete-order-func](https://github.com/HammerheadShark666/mos-order-history-added-delete-order-func) then picks up 
the message from the queue and deletes the Order record. 
 
&nbsp;  
 
 
<img src="https://github.com/user-attachments/assets/228cde87-381d-4860-aa38-0de158b3b9fe" width="30%"/>  

The Add Order History function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.

The workflow that carries out the CI/CD also executes unit tests on the deployed function.

### Managed Identity

A managed identity has been setup to provide access to resources from the function.

#### Service Bus

<img src="https://github.com/user-attachments/assets/e8534bc9-5fd6-4b7f-9a0c-17b3711e5edc" width="60%"/>  

#### Sql Server

<img src="https://github.com/user-attachments/assets/cb8e9364-a4b3-4db9-bd8c-2b10ef3140c0" width="60%"/>  


### Code

The code for **mos-order-completed-add-order-history-func** can be found at [code](https://github.com/HammerheadShark666/mos-order-completed-add-order-history-func)
