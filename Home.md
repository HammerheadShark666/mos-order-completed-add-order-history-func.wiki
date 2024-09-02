### Azure Function - Add Order History (**mos-order-completed-add-order-history-func**)

The **mos-order-completed-add-order-history-func** is a service bus triggered Azure function.  

When an order is set to completed, the order details are placed onto the Service Bus (**sbns-microservices-order-system**) queue  (**sbq-order-completed**). The **mos-order-completed-add-order-history-func** picks up the message from the queue and saves it to the database as the order history.  

Then the order id is placed onto the Service Bus (**sbns-microservices-order-system**) queue (**sbq-order-history-added**). 
 
&nbsp;  
 
 
![Add Order HistoryFunction](https://github.com/user-attachments/assets/228cde87-381d-4860-aa38-0de158b3b9fe)

The Add Order History function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.

The workflow that carries out the CI/CD also executes unit tests on the deployed function.

### Code

The code for **mos-order-completed-add-order-history-func** can be found at [code](https://github.com/HammerheadShark666/mos-order-completed-add-order-history-func)
