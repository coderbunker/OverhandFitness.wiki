## Project Description

### General
Data Classification and Machine Learning for OverHand Fitness

### Algorithm
- Figure how to scale/transform the data for use: difficult to identify unique instances of movements. Try a rough solution: identify the peak of each movement, and use it as the mid-point of the range of a single pattern. The size of the range to be a function of the total length of the series and the number of repetitions. After this is done, standardize the size of the patterns. After discussion, no need for videos to identify patterns manually.
- Mix movements with patterns corresponding to other movements and other noise to serve as negative instances to train the model.
- Simplify with PCA? Difficult as we have only 9 features.
- Focus on upper-body movements first as the trackers data is more accurate for those.
- Better to identify individual movements before recognizing entire patterns?
- Discussion on what makes a bad movement. Identified as the number of movements (it is suspect when there are too many) + max acceleration for each movement.
- Use an entire stream as a unit of classification?

### Database
- Solution proposed: use Heroku as a platform to communicate between live data + python script to transform it + postgresql database to store the transformed data + other python script for the algorithm.
- Comment on the current solution: to deal with the data from sensors we'll probably need a stream processing system (enterprise level data processing)
