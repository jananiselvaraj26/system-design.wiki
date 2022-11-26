|Steps|Instagram & Facebook|Ecommerce|Parking lot|
|----|-----|-----|-----|
|**1.Collecting Requirements**|1. Upload images from mobile client<br>2.Generate news Feed<br>3.Allow users to follow users<br>4.Create Post<br>||||
|**2.Functional Requirements**||||
|**3.Non Requirements**|1.Read Heavy <br>2.High Availability <br>3.Minimum latency <br>4.Eventual Consistency(CAP theorem) <br>5.Highly reliable (Photos and videos uploaded could not be lost)<br>|||
|**4.Back of Envelope Requirements**|Total Users 10M <br>Daily Active Users(DAU) 1M<br>Average two posts per day per user = 1M * 2 =2M posts/day <br>Each Posts can have average on 5 photos , So 2M * 5=10M photos/day <br>Each photos can hold average size 100KB = 10M X 100KB=1000GB=1TB <br> Total storage for 1 year= 1TB * 365 =365TB <br>|||
|**5.Choice of DB**|As there is relationship between user and posts and photos **RDMS(SQL)** is the best choice when Entities are related|||
|**6.Data Model**|**Components**<br>&emsp; 1.User<br> &emsp;&emsp; 1.1userId<br>&emsp;&emsp; 1.2 Name <br> &emsp;&emsp; 1.3 Email <br> &emsp;&emsp; 1.4 Phone number <br> &emsp;&emsp; 1.5 Location <br> &emsp; 2.Photo<br>&emsp;&emsp;2.1 Id(PK)<br>&emsp;&emsp; 2.2 userId(FK referencing user)<br> &emsp;&emsp; 2.3 Caption<br>&emsp;&emsp; 2.4 Location<br> &emsp;&emsp;2.5 Link(object storage link)<br> &emsp; 3.Followers &emsp;|||
|**7.Data size calculation**||||
|**8.HighLevel**||||
|**9.Entire Design**||||