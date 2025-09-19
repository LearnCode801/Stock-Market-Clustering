# Stock Market Clustering

---

Hello and welcome! I worked on this project where I extracted live stock market data from Yahoo Finance.

In this project, I found similarities among various companies using their stock market prices and then clustered them into different groups using the K-Means algorithm. Since this was an unsupervised machine learning problem, I used an unsupervised machine learning technique — the K-Means algorithm — to achieve this.

I used the Pandas Data Reader to extract live data from Yahoo Finance. I started by loading the necessary libraries for the project. Then, I created a dictionary that contained the companies from which I wanted to extract data.

I collected data from April 2015 to April 2020 and converted it into a Pandas DataFrame for further analysis and visualization.

Next, I performed data pre-processing to prepare it for analysis. I also plotted trends for Amazon and Apple stock prices and compared them with real-time data on Yahoo Finance to check for consistency.

I then plotted the trends of the opening and closing prices across different years. Since the stock prices of Amazon and Apple were on different scales, I normalized the data. First, I visualized the raw data, then normalized it, and visualized it again to make sure everything was on the same scale.

After that, I clustered the data using a BigPipeline, which combined the K-Means algorithm with a normalizer. I then reduced the dimensionality of the data from 1260 dimensions to just two dimensions, allowing me to visualize the clusters effectively.

Finally, I used decision boundaries to make the clusters even clearer and easier to interpret.

Overall, this was a wonderful project that helped me strengthen my skills in data collection, pre-processing, clustering, and visualization.

---
If you walk throught the code or see the result that I got please free to check out the **Stock_Market_Clustering_Using_Kmeans.ipynb** and "Stock_Market_Clustering_Using_Kmeans.pdf" files repectively .
