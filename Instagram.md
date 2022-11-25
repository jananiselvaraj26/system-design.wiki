


	• Collecting req
		○ Upload images from a mobile client
		○ Allow users to follow other users
		○ Generate a news feed
		○ List the news feed
	• Back of envelope calculation
		○ No of users =100 million users
		○ Total no of active users=10million users
		○ Each active users avg 10 photos per day 
		○ Each photo- 5MB
		○ Total photo per day per user= 10*(5*10^6)=5*10^7
		○ Total photo per day for active users= (1*10^7)*5*10^7=500*10^12=500TB 
		○ Storage for a month=500*10^12*30=15PB
		○ Storage for a year =15PB*12=180PB
		
	• Data model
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
