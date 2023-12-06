This article describes how you can configure the Just-in-Time Access to publish notifications to a [Pub/Sub topic](https://cloud.google.com/pubsub/docs/create-topic) when one of the following events occur:

1. A user activates a role binding that permits self-approval
1. A user requests approval for activating a role binding that requires [multi-party approval](Multi-Party-Approval)
1. A user approves an activation request

## Create a Pub/Sub topic

Create a Pub/Sub topic that JIT Access can publish messages to. The topic must be in the same project as the JIT Access application.

1.  Set an environment variable to contain your project ID:

    ```
    gcloud config set project PROJECT_ID
    ```

    Replace `PROJECT_ID` with the ID of your project.

1.  Enable the Pub/Sub API:

    ```
    gcloud services enable pubsub.googleapis.com
    ```
    
1.  Initialize an environment variable for the Pub/Sub topic name:

    ```
    PUBSUB_TOPIC=TOPIC
    ```

    Replace <code>TOPIC</code> with a topic name, for example <code>jitaccess-events</code>.

1.  Create the Pub/Sub topic:

    ```
    gcloud pubsub topics create $PUBSUB_TOPIC
    ```
1.  Grant the **Pub/Sub Publisher** role (`roles/pubsub.publisher`) to the application's service account:

    ```
    SERVICE_ACCOUNT=$(gcloud run services describe jitaccess --format "value(spec.template.spec.serviceAccountName)")
    gcloud pubsub topics add-iam-policy-binding $PUBSUB_TOPIC \
      --member="serviceAccount:$SERVICE_ACCOUNT" \
      --role="roles/pubsub.publisher"
    ```

   Replace <code>TOPIC</code> with the name of the topic you created previously.

## Configure JIT Access