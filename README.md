# women_endurance
Built for Endurance: Where Women can Outperform Men
An Analysis of Ultramarathon Data
By: Kendall Lucas
Introduction
	Humans have a unique set of physical traits built for long-distance stamina. Early humans didn’t successfully hunt their prey by outrunning them with speed, they outran it with endurance. This effectively makes ultramarathon and extreme endurance races true to what humans are built to do. 
	Another extremely interesting aspect of ultramarathon running is females’ immense success in the sport. Along with some precision sports, like sport shooting and equestrian, females are often seen beating males in races, in turn, outright winning races. An example of this is Rachel Entriken, the three time winner (2024-2026) of the Cocodona 250, a 253-mile point-to-point ultramarathon across central and northern Arizona. This success can be attributed to efficient fat metabolism, fatigue-resistant muscle fibers, less muscle damage and inflammation, steadier pacing and strategy, pain tolerance and mental resilience, among other factors. Some previous analysis points to women outperforming men around 195 miles, while others say that the performance gap increases as the distance increases, but never points in the direction of female superiority. 
	Analyzing running data can be significantly easier than other sports, simply because of its numeric and individualized nature. The distance of the race is a number and the athlete’s performance is a number. 
	With these three aspects in mind, the question can be asked “At what distance, if any, do women outperform men in extreme distance running?”
Data
	The data utilized to attack this research question comes from “The big dataset of ultra-marathon running” off of Kaggle, a dataset that is well known in sports analytics and data science. This dataset contains 7 million race results from 1798-2022. Each row of the dataset is an individual race result, and the data contains 13 columns. Of these columns, the distance of the event, racer’s result time, and athlete’s gender were among the most important for this analysis. While the sheer amount of data is quite useful and impressive it even exists, two major limitations are the lack of data in regards to numerical features, and how female finish times only make up 19% of the rows. 
Data Cleaning 
	Before proceeding in the analysis, the dataset was cleaned and manipulated in multiple areas. These include:
Deleting rows where the race distance is zero
Deleting rows where the race was not a set distance or was not a race of continuous running
Deleting rows where the athlete gender was not known
Converting all race distances to miles
This makes testing the 195 mile benchmark more accessible
Converting all race result times to seconds
This makes for easier calculations and comparison of races (some take hours and some take multiple days)
By completing these steps, it is ensured that analysis can be completed, along with completed correctly without errors.
Exploratory Data Analysis
Number of Ultramarathon Finishers by Country

This figure shows the number of ultramarathon finishers per country. A major insight that can be gained from this visualization is the sheer amount of races completed  in the United States. Along with that, many races are finished in Europe, along with Japan. While this doesn’t directly correlate with the question of comparing female and male performances in the sport, it gives good context on where all of these events are taking place. Of course, many of these races take place in developed countries, where money and resources can be devoted to athletics in general. So, while there is lots of representation in the countries previously listed, it is quite possible that many people would become elite ultramarathon runners, but will never have the means to compete in the sport.
Distribution of Finish Times for Top 5 Most Completed Race Distances

	This figure shows the spread of finish times based on the distance of the race. This figure is profound in the way it shows how as the distance of the race increases, the variability of finishing time increases. This can be attributed to the fact that less people run races as they get longer. Also, the race is longer, so, naturally, it creates more opportunities for differences in performances. 
Methodology
Simple Linear Regression of Male and Female Results on Races 300 Miles and Below
This analysis began by plotting every race result with the distance of the race on the x-axis, and athlete finish time on the y-axis. Each point was colored based on the athlete’s gender. Then, a LOWESS curve was fitted on the female and male points separately to give a sense on the approximate function of each of the lines. That graph is below:

From these LOWESS curves, I moved forward with the assumption that the relationship between the distance of the race and finish time, to be linear. 
LOWESS Structure
Mathematically, LOWESS (Locally Weighted Scatterplot Smoothing) fits many small regressions around different points on the x-axis, giving more weight to nearby datapoints and less weight to distant ones. It then connects these estimates to make a smooth curve.

Before running the regression, the decision was made to only keep races with a distance of 300 miles and below. There are only 3964 races above 300 miles, and as seen in the LOWESS plot, races above this distance can greatly affect the curve. After these races were removed,  I ran the linear regression on the male and female points separately, with a goal to see if these regression lines crossed. I took the adequate steps to run this regression. Both regressions followed the equation of: 
y = β0+β1x
Where:
y =  finish time
β0 = y-intercept
β1= regression slope
x = race distance (miles)
The visualization of this regression is below: 

From here the equations for each regression were found:
Men: y = 1307.94x - 19940
Women: y = 1253.53x - 14160
Using these two equations, I found the intersection to occur at 124.47 miles. This essentially means that the female predicted time becomes lower when the race distance surpasses 124.47 miles. 
However, there are multiple limitations to this analysis. The data shows signs of heteroskedasticity, or having residuals of non-constant variance. Along with this, the residuals are not normally distributed. Lastly, we can assume that observations are not independent, because there are multiple points that include the same runner or the same race course. So, these results cannot be completely accepted.
Mapping the Performance Gap
For this method, I wanted to see how the median times for females and males compared for each race. To do this, I calculated the performance gap between the median female time and median male time, and see how this calculation changes as the distance of the race increases. The performance gap can be calculated using the formula:
					
     (female time - male time)
Gap  =   —-------------------------------------------
						     male time
Like the previous method, I limited this analysis to races under 300 miles. With this, the plot of the performance gap and the LOWESS curve partially zoomed in:

From this we can see how the performance gap never crosses zero, indicating that the trend of the median female times is never faster than the male’s median times. 
	However, two significant insights are also gained from this method. The first, is that we do see that in some individual races, the performance gap falls below zero, indicating the median female performance is faster. Of course, all of these occurrences are indicated by the grey dots beneath the horizontal line at zero. The second, is that the point where the LOWESS curve gets closest to zero is at the 300 mile point. Here the LOWESS points to the performance gap being approximately 1.1%. Both these findings point in the direction of immense female success in these races, with a potential to outperform their male counterparts.	
	Despite this, the analysis does come with a fair share of limitations. One of which is the fact that this method is not a statistical model. It is simply mapping a trend that can’t be statistically verified. Secondly, this method greatly condenses the data. It only maps out races that have more than one female and male finisher, and on top of that, it chooses the median finish time of those. This can result in the covering of variation in the data, causing the data to lose its full state. 
Simple Linear Regression on Races with 20+ female finishers
	With the last method, the process remains quite similar to the previous simple linear regression. Of course here the difference is the data used for the regression was only done on races with over 20 female finishers. Another way the data was condensed to run this regression, was only including races at 180 miles or below. This was done as the data of races with 20+ female finishers and with a distance above 180 miles was very limited but also greatly influenced the regression line. Again, separate regression lines were made for males and females, and the same steps were used as the previous regression method. This was done to see if there would be an intersection point of the regression lines. Both regressions followed the equation of: 
y = β0+β1x
Where:
y = finish time
β0 = y-intercept
β1= regression slope
x = race distance (miles)
The visualization of this regression is below: 

From here the equations for each regression were found:
Men: ŷ = 1199.331168.61x -15050
Women: ŷ = 1168.61x - 10430
Using these two equations, I found the intersection to occur at 150.17 miles. Again, this indicates that female predicted times become faster for race distances after 150.17 miles. 
	This analysis retains the same limitations. Non-constant variance of residuals, non-independent observations, and non-normally distributed residuals are still present. However, this method takes care of any errors that could happen due to keeping in races where there were only male finishers. By including both male and female finishers in races with at least 20 female racers, this method allows for a more meaningful comparison between the two groups by reducing the influence of races with very few female finishers.
Conclusion
	In conclusion, these methods cannot be fully and blindly accepted, due to their limitations and lack of statistical basis. Despite this, it is still valuable to see in what direction these tests point. With this analysis, it cannot be confidently said that there is a point where women outperform men, but reversely, these findings don’t point to the opposite conclusion either.
	Perhaps the most important takeaway is what can be done next to continue the analysis. Even though the dataset is 7 million rows, more data is needed for races over 100, 200, and even 300 miles. Also, other numerical features could add to the robustness of the model. With these features, modeling could even be taken in a different direction, including prediction models, and seeing what threshold is met to predict female performance above male performance. 
	Overall, while this analysis doesn’t  provide a definitive answer to whether women can outperform men in ultramarathon distances, it highlights the relationship between race distance and the gender performance gap. More importantly, it provides a foundation for future research and demonstrates the need for more focus on women’s athletic performances. 

