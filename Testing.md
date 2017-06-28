The following steps were done to test the project model requirements:-

i)A user related to another user can be tested by going to the activity page after logging in. Here the user has the option to search for other users by their username. If the user exists he has the option of following or unfollowing the user and in doing so show creates the relationship between the two users which will show up in their respective Following/ Followers tabs.

ii)A user searches for list of domain objects that match a criteria- the search function is available for both anonymous as well as logged in users and the link is present on the nav at the top. On selecting it you are redirected to a search page which uses 2 apis for fetching the search information. One fetches all the artists that have names matching the search text. On clicking the artist by name the information specific to that artist gets populated on the right.

iii) A user can view events information by clicking on it from the search list. On clicking it , it becomes an event object. And stores the information fetched by the third party api.

iv)A user can see all the events that he is attending that are coming up in his Activity Page.

v)A user can see all the users he is following and those that are following him on his activity page. He can also view newsfeed of the latest incident with any of the users he is following.

vi)A user can like a post that any artist has posted, including his own.

vii)An event can have many posts attached to it.

viii) Admin can create many users on his admin users page.

ix)He can lists the users there are well.

x) Admin can perform all CRUD related operations on the admin users page.