# 1. **Collecting requirements:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;1.Upload images from a mobile client<br>
&nbsp;&nbsp;&nbsp;&nbsp;2.Allow users to follow other users<br>
&nbsp;&nbsp;&nbsp;&nbsp;3.Generate a news feed<br>
&nbsp;&nbsp;&nbsp;&nbsp;4.List the news feed<br>
# **2. Back of envelope calculation**
&nbsp;&nbsp;&nbsp;&nbsp; No of users =100 million users <br>
&nbsp;&nbsp;&nbsp;&nbsp;Total no of active users=10million users <br>
&nbsp;&nbsp;&nbsp;&nbsp;Each active users avg 10 photos per day <br>
&nbsp;&nbsp;&nbsp;&nbsp; Each photo- 5MB <br>
&nbsp;&nbsp;&nbsp;&nbsp;Total photo per day per user= 10*(5*10^6)=5*10^7 <br>
&nbsp;&nbsp;&nbsp;&nbsp;Total photo per day for active users= (1*10^7)*5*10^7=500*10^12=500TB  <br>
&nbsp;&nbsp;&nbsp;&nbsp;Storage for a month=500*10^12*30=15PB <br>
&nbsp;&nbsp;&nbsp;&nbsp;Storage for a year =15PB*12=180PB <br>
		
# **3. Data Model**
&emsp; 1.User -One user can follow many users <br>
&emsp; 2. Photo <br>
&emsp; 3. Follower-many followers can follow one user <br>
&emsp;&emsp;&emsp; -Many to many relationship b/w users <br>
&emsp;&emsp;&emsp; -An user can have many photos <br>
**Choice of DB :RDMS because of relationship**
		
**# Tables**<br>
&emsp;			1. User<br> 
&emsp;&emsp;			□ Id<br>
&emsp;&emsp;			□ Name<br>
&emsp;&emsp;			□ Email<br>
&emsp;&emsp;				□ Phone number<br>
&emsp;&emsp;				□ Location<br>
&emsp;&emsp;				□ title<br>
&emsp;			2. Photo (actual photo stored in S3 bucket)<br>
&emsp;&emsp;				□ Id(PK)<br>
&emsp;&emsp;				□ userId(FK referencing user)<br>
&emsp;&emsp;				□ Caption<br>
&emsp;&emsp;				□ Location<br>
&emsp;&emsp;				□ Link(object storage link)<br>
&emsp;			3. Followers<br>
&emsp;&emsp;			□ From FK userId<br>
&emsp;&emsp;				□ To FK userId<br>
	
# **4. Components**
&emsp;		○ Database which stores metadata<br>
&emsp;&emsp;			1. Read heavy application <br>
&emsp;&emsp;&emsp;&emsp;				□ Needs multiple replica of the Database -> higher scalability -> higher throughputs<br>
&emsp;		○ Object Storage<br>
&emsp;	○ Application Server<br>
&emsp;&emsp;			1. App server(Read)<br>
&emsp;&emsp;&emsp;&emsp;				□ Cache b/w app server and database frequently accessed data can be stored in memory cache(Redis ) write through cache<br>
&emsp;&emsp;			2 .App server(write)<br>
&emsp;		○ Load balancer which does both load balancer and routing

# **5.News Feed Generation **
![image](https://user-images.githubusercontent.com/88244041/204055737-0e5d08f4-9f3e-446a-b5ab-a71f592e94b3.png)

