# Welcome to Jinx

Jinx is a rewards based data labelling project handled by a group of computer science students from the University of the Witwatersrand. 

## About the system

Jinx simplifies the process of training a model for ML engineers by providing a platform on which data can be labelled. At this time, the program focuses on labelling image data only.

When a user lands on the jinx page, they may register a new user account, or should they already have an account, login. We have implemented auth that prevents users from accessing pages they should not have access to. This is achieved using a JWT (JSON Web Token) stored in cache, which identifies the user. 

Once logged in the user is directed to a dashboard where they may create jobs, accept and label jobs that other people have created, quit jobs that they have accepted and view results for jobs that they have authored. 

A reward amount will be allocated to the user on completion of a job to encourage users to complete more jobs. In order to ensure the quality of the labelling is of a sufficient standard, we have also implemented a user ranking calculated as follows:

```
UserRating = 0 
For each completed job:
    For each image:
        Total = 0
        For each label selected:
            Total +=  (#times my label was selected)/(#times most popular label was selected)
        UserRating += (total)/(#labels I selected)
UserRating = (UserRating)/(#jobs user has completed)
```

Finally, on the results page, a user may download a CSV of the results for their machine learning project.

