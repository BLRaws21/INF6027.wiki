**Welcome to the INF6027 wiki!**

In this rapidly changing economy, youth face unexpected challenges in finding employment and accessing education and training. This project aims to analyse the change in NEET rates throughout the past 10 years and the impact of sex on these rates. According to sources in the literature, this phenomenon is regarded as a modern and relevant issue.

**Research Questions:**

* How have NEET rates for those aged 16-24 in the UK (United Kingdom) improved or worsened between 2014 and 2024?

* Is the disparity of NEET rates of men and women aged 16-24 widening or closing in the UK?

* How will NEET rates change for people aged 16-24 two years from now, based on a time series using SARIMA (Seasonal Autoregressive Integrated Moving Average) in the UK?

**Key Findings:**

![6bb670ca-8b0f-4662-893d-fa01dc46b738](https://github.com/user-attachments/assets/744cd826-733e-4207-8917-22ed389e4b6e)
_<caption>Figure 4.4.3: Total NEET progression between 2014-2024</caption>_
<br><br>
* The results indicate NEET rates have substantially improved over the past ten years. Despite this, recent increases have erased all this progress, setting us back to the rates in 2014 (see Figure 4.4.3).

<caption>Table 3.9: Quantile Regression for the Median (50th Percentile)</caption><br><br>

![image](https://github.com/user-attachments/assets/0d22afda-9c72-4958-a682-652f9bd58724)

![image](https://github.com/user-attachments/assets/c6b2d5d6-92e5-4b7b-a5ff-8d034b5ab3a8)
<caption>Figure 4.4.4: Neet Rate Progression by Gender 2014-2024 (Quarterly)</caption>
<br><br>
* Gender is not associated with the Total NEET rate; it is estimated to increase by one for every female or male NEET (see Table 3.9). However, a gender disparity was found in the visualisation between males and females (Figure 4.4.4).
<br><br>

* The forecast suggests that NEET rates will likely increase within the next two years, potentially surpassing 1 million NEETs by the end of this period (see Figure 3.2).
<br><br>
![Forecast of Total NEETs](https://github.com/user-attachments/assets/ab942bc0-71be-4dc2-a54b-ba8f150b1ca1)
<caption>Figure 3.2: Forecast of Total NEETs 2002-2025</caption>

**R Code**


[INF6027 Code and Datasets.zip](https://github.com/user-attachments/files/18602678/INF6027.Code.and.Datasets.zip)

**How to Download and Use**

1. download the INF6027 ZIP file
2. Move and Unzip the file to a folder in a memorable place on your computer
3. Open R Studio and navigate to the unzipped version of the folder
4. Select the cog in the file explorer in the bottom right of R studio, and select "Set As Working Directory".
5. Install all packages (if you have not already)
6. Load these packages using the library() call function
7. Run the code from start to finish, but always remember to re-run the library function on packages whenever you restart R.

**See Also**
<br>
INF4000 Project Page
