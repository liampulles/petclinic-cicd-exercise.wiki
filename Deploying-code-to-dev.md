We have a dev endpoint for our code, which runs the `lpulles/petclinic:dev` container. This is managed by Azure container instances. We do not have automated deployments at the moment.

In order to redeploy the image, (e.g. when it has been updated) you will need to:

1. Go to the dev page:
https://portal.azure.com/#@petil.onmicrosoft.com/resource/subscriptions/aee2bfb2-259d-436e-99bd-9499b2fbfdc9/resourceGroups/petclinic-cicd-exercise-2021/providers/Microsoft.ContainerInstance/containerGroups/dev/overview
1. Click the Restart button
1. Wait; Refresh until the status is "Running"
1. Check the dev UI for sanity.