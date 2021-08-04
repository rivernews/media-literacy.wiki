# Several ways to specify permissions through policy

## Resources `:Function`, etc

`Policies` can use the following
- [SAM policy templates](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-policy-templates.html) that you can reuse.
- Custom statement
```yaml
- Statement:
  - Sid: AllowPublishLogs
    Effect: Allow
    Action:
      - logs:CreateLogDelivery
    Resource: "*"
```
- Can NOT use "Custom policy", see "IAM Assume Role" section.

Or you can use `Role`, but then `Policies` will be ignored.

## IAM Assume Role `:Role`

`ManagedPolicyArns` can use
- see [AWS managed policies](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) related to lambda: `AWSLambdaBasicExecutionRole`, etc.

`Policies` -
- Can NOT use SAM policy templates.
- Custom statement (inline policy) (NOT SURE)
- Custom policy
    - [Principle service list](https://gist.github.com/shortjared/4c1e3fe52bdfa47522cfe5b41e5d6f22)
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