This project will serve as a platform for fans to search, follow and be updated on the events that their favourite artists have lined up. Along with following the artist and their releases, the fans can also receive personalised messages and special backstage footage that the artists can share on their pages. By fetching the event information through third party APIs this web application can be used to always be informed about when your favourite artists and bands are in your city. This also gives you the opportunity to discover new upcoming artists. 

Domain Objects - Songs, Artists' posts and fans' comments or reviews.
Human Users - Fans, Artists and event managers.

Goals- 



a) Fans -    
1. Find out the latest about their favourite artists and upcoming concerts.   
           2. Search for events happening around them.  
           3. Share comments and reviews on artist's music.  

b) Artists -   
1. Promote their latest music and music videos.  
             2. View information about other musicians they'd like to collaborate with.  
             3. Update special information about concerts (eg backstage photos).  

c) Event Managers   -
 1. Promote their events through posts.  
                    2. Scan for new artists' to showcase at their events.  
                    3. Reach out to the fans of the artists.  

User Relations
a) Fans   -
 1. Follow artists  
          2. Message other fans  

b) Artists -  
 1. Follow other artists  
             2. Message other artists and managers.  

c) Event Managers -  
 1. Follow artists.    
                    2. Message artists and fans.  

Domain Object Relations  
a) Fans   -  
 1. Like artist's posts.  
          2. Comment on posts.  
          3. Attend event.  

b) Artists-  
 1. Create posts on his page.  
             2. Be linked to an event.  

c) Event Manager -  
 1. Create event.  
                   2. Create posts.  


Domain Object with Domain Object Relations  
a) A post can have many comments or likes and can belong to an event or user's page.  
b) An event can have many posts.  
c) A list 'Attending' can contain many events.  
d) A list of 'Favourites' can contain many songs.  


      