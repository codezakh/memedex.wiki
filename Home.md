Welcome to the memedex wiki!

## The Memedex pipeline
For multiple reasons, the app does not search the reddit api and re-extract text every time you search for memes. The database is prepopulated by a node.js job called memePipeline.js.

memePipeline uses environment variables to connect to mongoDB. Once it is connected, it pulls down the top posts from a given subreddit and requests OCR from the Microsoft Cognition API. The text and the reddit post are then aggregated and stored in the mememodels collection in Mongo. This is what gets served to the web application.