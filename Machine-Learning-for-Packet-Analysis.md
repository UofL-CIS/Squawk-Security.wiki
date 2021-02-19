I wanted to make note of a potential avenue for packet analysis being Machine Learning. By using [Microsoft's ML.NET Library](https://docs.microsoft.com/en-us/dotnet/machine-learning/) it is possible to train a functional ML model given you have a the time, normalized data, and processing power to train one. I've done this before when working on text sentiment projects, with rather good results.

# The process

Once you have a normalized dataset, and an input source you'd like to evaluate, you need to provide relevant features in, in order to predict one of the features as output. At least, this is my rudimentary understanding. [In this screenshot, notice the "Column to predict" is the target](https://i.imgur.com/9p4Jsge.png) with a given csv file input.

# Training Data

https://www.unb.ca/cic/datasets/ids-2018.html
> CICIDS2017 dataset contains benign and the most up-to-date common attacks, which resembles the true real-world data (PCAPs). It also includes the results of the network traffic analysis using CICFlowMeter with labeled flows based on the time stamp, source, and destination IPs, source and destination ports, protocols and attack (CSV files). Also available is the extracted features definition. 