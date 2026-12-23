# TrainingKit demo app

## Overview
This demo app demonstrates how to retrieve a list of workout sessions and run it on the training interface offered by TrainingKit.

## Getting started guide
The getting started guide is available as part of the TrainingKit documentation. More info [here](../README.md).

## Recommended weights (v36)

The **Recommended weights** button opens the bundled `demo_recommended_weights.json`
copied from the SDK source demo. The endpoint workout catalog and its preview/launch
flow remain available below it. The bundled workout does not use the endpoint schema.

On each launch, the app requests a device-bound TrainingKit JWT from the existing
session endpoint using the first catalog workout, then opens the bundled fixture
with that token. If the catalog is unavailable in memory, it is fetched again.
The endpoint must provide at least one workout and a valid token. Failures show an
error and allow retrying; no token is persisted or configured manually.
`DemoTrainingKitToken` and `DEMO_TRAININGKIT_TOKEN` are no longer used.
This JWT is separate from a Cloud access token; SDK token verification remains
enabled. Both token acquisition and media playback require network access.

Test the initial **18.5 kg / 12 reps** recommendation. Selecting **18 kg / 30 reps**
or **22 kg / 3 reps** shows the inclusive warning thresholds. Returning to
**20 kg / 10 reps** clears the warning; confirm it and check both subsequent squat
sets use **20 kg / 10 reps**. Scrolling alone should not change the prescriptions.
The fixture has no protected repetition-audio endpoint, so changed repetitions use
localized speech. Workout saving remains simulated by the demo.

## GraphQL Client Generation

We use **Apollo Android** to auto-generate models from .graphql files. Follow these steps to set it up:

### Configure Authentication
- Open or create the `local.properties` file in the `./TrainingKitSDK/` directory
- Add the following lines and replace the placeholders with the server URL and authorization key that were provided by our team:
```
GraphQLServerUrl=https://server.com/graphql
GraphQLAuthKey=your_auth_key_here
```
- **Never commit this file to version control!**

### Install the Apollo plugin
- Open the sample app in Android Studio.
- Go to the menu File -> Settings -> Plugins and search for the "Apollo GraphQL" plugin in the marketplace.

### Fetch schema
- Use the Apollo plugin to get the schema through Tools -> Apollo -> Download Schema.
- **[Alternative method]** If there is an issue with the Apollo plugin, you can download the schema manually with gradlew:
```./gradlew downloadServiceApolloSchemaFromIntrospection```
