# Starting with GitUserDetailsFinder



## How to Use

### No Authentication : 

All you have to do is provide ORG_NAME, REPO_NAME, UserType (It can be **FORKS**, **SUBSCRIBERS**, **STARGAZERS**). 

    List<UserDetail> userDetailList = GitUsersDetails.getUserDetails(ORG_NAME, REPO_NAME, UserType.SUBSCRIBERS);

**NOTE :**
This project is using github API. Without authentication, 60 calls can be made to github API. SO, if you have small number of users (_less than 60_) it can be used.


### Basic Authentication :

All you have to do is provide ORG_NAME, REPO_NAME, UserType (It can be **FORKS**, **SUBSCRIBERS**, **STARGAZERS**), userName, password. 

    List<UserDetail> userDetailList = GitUsersDetails.getUserDetails(ORG_NAME, REPO_NAME, UserType.SUBSCRIBERS, userName, password);

Provide username, password **of any repository** just to authenticate github API. 

**NOTE :**
With authentication, 5000 calls can be made to github API. SO, if you have decent number of users (_less than 5000_) it can be used.

Check [test case](https://github.com/devender-yadav/GitUserDetailsFinder/blob/master/src/test/java/com/dev/UserDetailsTest.java) for more details.    



## TODO

1. Token Based Authentication
2. oauth