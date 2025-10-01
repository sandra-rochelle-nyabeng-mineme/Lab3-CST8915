# Lab3 - CST8915 Full-stack Cloud-native Development: Deploying the Algonquin Pet Store on Azure

### sandra rochelle nyabeng mineme 
### 041268641

youtube link : https://youtu.be/oXqMm56FTRY
link to :
- product service : https://github.com/sandra-rochelle-nyabeng-mineme/product-service-lab3
- order service:https://github.com/sandra-rochelle-nyabeng-mineme/order-service-lab2
- Store front :https://github.com/sandra-rochelle-nyabeng-mineme/storefront-lab2

## What challenges did you encounter when configuring environment variables in the GitHub Actions workflow?
not applicable.
## How does deploying microservices on Azure Web App Service differ from running them locally?

When running locally, each service is executed in your developement environment without strict security or network constraints.
Deploying on Azure introduces new considerations like isolated environment with its own configuration, port and networking rules.

## Why is it important to use environment variables for configurations in a cloud environment?
Environment variables allow you to separate configuration from code, making your application more secure and flexible. They prevent sensitive information like API keys, database URLs, or service credentials from being hardcoded in the source code.
