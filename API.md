## Add a new election, named :election
     POST /election/:election
## Score an election by :rule
     GET /election/:election/score/:rule
## Add a vote for to an election :election user :user
     POST /election/:election/user/:user/vote
     ["a","b","c"]
## Add the names of the alternatives for an election
     POST /election/:election/alternatives
     ["a","b","c"]
## Add a user
     POST /user/:user
     {
      name:name,
      groups:[],
      otherStuff:{}
     }

## Remove a user
    DELETE /user/:user
## Update a user
    PUT /user/:user
## Get user info
    GET /user/:user





