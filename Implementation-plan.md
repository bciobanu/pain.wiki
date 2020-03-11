# Client
Represents the mobile app designed for photographing, identifying and querying the server about a specific painting. It should also be able to display stored information about the found painting. The main points to be taken into consideration about the client are as follows:
- Rectangle detection (computer vision) will be handled client-side
- Prints painting information once acquired from the server
- Support only iOS devices
- Implemented in Swift
- Text to speech for accessibility

# Server
The main objective for the server is connecting the client application with the Machine Learning model. It should expose an easy to use API for the client-side and a way to interact with the model. Also it should expose an API for a small web application dedicated to partner museums.
- Implemented in Elixir
- Handles requests from the client and uses the model to detect the paiting
- Model retraining based on newly acquired data
- Hot swapping models
### Partners platfrom
- Minimalist web interface for partner museums to upload paitings' information

# Model
The Machine Learning component used for reverse image search in paintings database.
- Test hypotheses in Python
- Implement a service for querying and retraining the model
- Use Tensorflow to ease this process
- Our initial plan involves implementing and training an autoencoder based on CNNs for reverse image search