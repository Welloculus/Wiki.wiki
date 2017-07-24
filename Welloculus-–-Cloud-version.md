# Welloculus – Cloud version

Welloculus being Open Source IoT healthcare platform utilizes various Open Source third party frameworks / tools / technologies. However it can also be integrated with Cloud services. This section compares various components of Welloculus and their respective cloud services.

| Welloculus   | Welloculus On Cloud |
| ------------- | ------------- |
| IOT Gateway (Spring boot, Kura)  | AWS API gateway, Lambda function  |
| API Gateway  (Spring boot) | AWS API gateway, Lambda function  |
| UserPool (Spring Security) | AWS congnito  |
| Database - MongoDB | AWS DynamoBD  |
More to come… 

## AWS environment:
Welloculus cloud version recommends mostly AWS services to integrate with system. AWS service usage would require AWS account creation as a first step of execution.

Open https://aws.amazon.com/, and then choose Create an AWS Account. Follow the online instructions.

## IOT gateway:
For the welloculus inbuilt setup open https://github.com/Welloculus/IOTGateway and follow the instructions.

OR

Use the AWS IOT gateway https://aws.amazon.com/iot-platform/  sign In with the created account and follow the instructions.

## API gateway
For the welloculus inbuilt setup open https://github.com/Welloculus/APIGateway and follow the instructions.

OR

Use the AWS API gateway https://aws.amazon.com/api-gateway/ sign In with the created account and follow the instructions.

## Authentication
Welloculus has provided inbuilt solution with user authentication using spring boot authentication.

OR

Use the AWS Cognito service https://aws.amazon.com/cognito/ sign In with the created account and follow the instructions.

## Database
Welloculus has inbuilt setup provided MongoDB database (NoSQL).

OR

Use the AWS DynamoDB(NoSQL) https://aws.amazon.com/dynamodb/ sign In with the created account and follow the instructions.


