
### Add a new election, named :election

     POST /election/:election

### Score an election by :rule

     GET /election/:election/score/:rule

**Response**

    {
        rank: {
            "a": 1,
            "b": 2,
            "c": 3,
            "d": 4
         },
        additionalInfo: {
            ...
        }
     }

### Add a vote for to an election :election user :user

     POST /election/:election/user/:user/vote

**Request**

    ["a","b","c"]

### Add the names of the alternatives for an election

     POST /election/:election/alternatives

**Request**

     ["a","b","c"]

### Add a user
     POST /user/:user

**Request**
    
    {
        name:name,
        groups:[],
        otherStuff:{}
    }

### Remove a user
    DELETE /user/:user
### Update a user
    PUT /user/:user
### Get user info
    GET /user/:user





