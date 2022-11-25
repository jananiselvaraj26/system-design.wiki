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
		
# **3. Data model**<br>
		○ User -One user can follow many users
		○ Photo
		○ Follower-many followers can follow one user
		Many to many relationship b/w users
		An user can have many photos
		Choice of DB :RDMS because of relationship
		
		○ Tables
			1. User 
				□ Id
				□ Name
				□ Email
				□ Phone number
				□ Location
				□ title
			2. Photo (actual photo stored in S3 bucket)
				□ Id(PK)
				□ userId(FK referencing user)
				□ Caption
				□ Location
				□ Link(object storage link)
			3. Followers
				□ From FK userId
				□ To FK userId
	
	• Components
		○ Database which stores metadata
			1. Read heavy application 
				□ Needs multiple replica of the Database -> higher scalability -> higher throughputs
		○ Object Storage
		○ Application Server
			1. App server(Read)
				□ Cache b/w app server and database frequently accessed data can be stored in memory cache(Redis ) write through cache
			2 .App server(write)
		○ Load balancer which does both load balancer and routing
