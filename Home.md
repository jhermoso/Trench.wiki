# Trench architecture description.

This project includes a DDD framework, a series of different kernels, and some final application examples.

The map of the bounded contexts is quite simple.

![image](https://github.com/user-attachments/assets/25348dd9-26a9-4d2e-bf5e-5511c0092381)

There is only one bounded context (the framework) oriented to support the vertical layers like Dependency Injection, Inversion of Control, Security, Logging, Traceability, Monitoring,  Databases, etc. 

Every single bounded context is divided into a set of specific layers every one with a specific set of responsibilities.
![image](https://github.com/user-attachments/assets/b2c5a4bf-0384-4498-a757-c93897f17e92)


Over this bounded context, it is possible to add different kernels, a kernel is a set of basic concepts to solve a problem around a specific domain. For example: for the Machine Vision systems, the main concept to implement is the "Camera", nothing isn't more important than this concept, and solving this concept will solve naturally all the satellite concepts around industrial machine vision like image buffers, image capture, image process, or image transmission. 

Another sample will be the ERP kernel where some of the main concepts will be customer, bill, product, or service.

Once we have a technical framework and a business framework we will be able to develop final user applications (software products, modules suits, or simple artifacts)  around the specific domain that solves our kernel. 

![image](https://github.com/user-attachments/assets/16743a3c-5288-400c-9935-8d686b61455e)

In Visual Studio, the structure of every bounded context is always the same and is very systematic in every layer. Where the inheritance relationship 
between the layers of the different bounded contexts are always one-to-one between their layers.
For every layer, there is a common structure of projects and every project maintains always, the same organization. 
The naming rule of every project follows this rule:

    [Owner].[Bounded Context Level].[Layer].[type or intention]

Where the Owner is the company or product, the Bounded Context Level can be the framework, the kernel or the end user /product and the type or intention can be Data, contract, or responsibility of the code.

But the most interesting thing will be at the end of this process where will be possible to automate the generation of specific chatbots to create the end applications based on the kernels.