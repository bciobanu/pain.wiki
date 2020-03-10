# Client
- Support only iOS devices
- Implemented in Swift
- Rectangle detection (computer vision) will be handled client-side
- Prints painting information once acquired from the server
- Text to speech for accessibility

# Server
- Implemented in Elixir
- Handles requests from the client and uses the model to detect the paiting
- Model retraining based on newly acquired data
- Hot swapping models
### Partners platfrom
- Minimalist web interface for partner museums to upload paitings' information

# Model
- Test hypotheses in Python
- Implement a service for querying and retraining the model
- Use Tensorflow to ease this process
- Our initial plan involves implementing and training an autoencoder based on CNNs for reverse image search