# Several ways to specify permissions through policy

## Resources `:Function`, etc

`Policies` can use the following
- [SAM policy templates](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-policy-templates.html) that you can reuse.
- Custom policy
```yaml
- PolicyName: your-custom-name
  PolicyDocument:
    Version: '2012-10-17'
    Statement:
      - Effect: Allow
        Action:
          - lambda:InvokeFunction
        Resource: !Ref lambdaArn
      - Effect: Allow
        Action:
          - sqs:SendMessage
        Resource: !Ref queueArn
```
- Custom statement
```yaml
- Statement:
  - Sid: AllowPublishLogs
    Effect: Allow
    Action:
      - logs:CreateLogDelivery
    Resource: "*"
```

Or you can use `Role`, but then `Policies` will be ignored.

## IAM Assume Role `:Role`

`ManagedPolicyArns` can use
- see [AWS managed policies](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) related to lambda: `AWSLambdaBasicExecutionRole`, etc.

`Policies` -
- Can NOT use SAM policy templates.
- Custom policy
- Custom statement (inline policy)