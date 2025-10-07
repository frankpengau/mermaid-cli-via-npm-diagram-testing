# Mermaid Code Snippet to Diagram Conversion Testing

AWS CLI Diagram: 
```mermaid
sequenceDiagram
    participant U as User
    participant A as AWS CLI
    participant STS as AWS STS
    participant AWS as AWS Account

    U->>A: Configure profile with source credentials (~/.aws/config)
    U->>A: Run "aws sts assume-role --role-arn <ARN> --role-session-name <SessionName>"
    A->>STS: Request temporary credentials
    STS-->>A: Return AccessKeyId, SecretAccessKey, SessionToken
    A-->>U: Store temporary credentials in environment or profile
    U->>A: Run "aws sts get-caller-identity"
    A->>STS: Verify caller identity using assumed role credentials
    STS-->>U: Return ARN, UserId, and AccountId (confirmation)
```

Azure CLI (az cli) Diagram:
```mermaid
sequenceDiagram
    participant U as User
    participant AZ as Azure CLI
    participant AAD as Azure AD
    participant AZR as Azure Subscription

    U->>AZ: Run "az login"
    AZ->>AAD: Open browser or device code for authentication
    AAD-->>AZ: Return access token(s)
    AZ-->>U: Store token in local session cache (~/.azure)
    U->>AZ: Run "az account show"
    AZ->>AZR: Retrieve subscription and identity info
    AZR-->>U: Display current subscription, tenant, and user details
```