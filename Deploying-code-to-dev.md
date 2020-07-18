We have a dev endpoint for our code, which runs the `lpulles/petclinic:dev` container. This is managed by AWS Elastic Container Service. We do not have automated deployments at the moment.

In order to redeploy the image, (e.g. when it has been updated) you will need to:

1. Login to the AWS CLI for the project with your IAM user (use your first name lowercase as username and password): 
> https://us-east-1.signin.aws.amazon.com/oauth?SignatureVersion=4&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJMOATPLHVSJ563XQ&X-Amz-Date=2020-07-18T18%3A19%3A43.144Z&X-Amz-Signature=f65656ae849c6576904682a1ba815b475dcc37e57c8d01368aa59c788e0ac302&X-Amz-SignedHeaders=host&client_id=arn%3Aaws%3Aiam%3A%3A015428540659%3Auser%2Fhomepage&code_challenge=d5LEkwtkUzFzeSNy_7GcgQy3q7Xx4Jr15systeSHjLA&code_challenge_method=SHA-256&redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3Fstate%3DhashArgs%2523%26isauthcode%3Dtrue&response_type=code&state=hashArgs%23
2. Navigate to the Project update screen for the dev environment:
> https://us-east-2.console.aws.amazon.com/ecs/home?region=us-east-2#/clusters/petclinic/services/petclinic-dev/update
3. Enable the `Force new deployment` checkbox.
4. Click the `Skip to review` button.
5. Click the `Update Service` button.
6. Click the `View Service` button.
7. Refresh the page until the `Pending count` column only has 0s in it. Then you can close the page.