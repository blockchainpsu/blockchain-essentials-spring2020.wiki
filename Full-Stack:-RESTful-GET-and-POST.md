## Introduction

Time to connect our server to the client. We're going to create suggestions with our Suggestion Form, add them to the database, and display all suggestions with our List (previously left basically-untouched). 

## Quick Theory

![Information Flow](https://github.com/blockchainpsu/blockchain-essentials-spring2020/blob/master/part1/websequencediagram.png)

This is a basic diagram explaining how our information goes from layer to layer.

GET methods start out with a request from the client for data. That request goes to our Node server, where it redirects the query to the database. The database exposes the data through the URL and sends it back to the server, where the server then sends the JSON of data to the original client as a response.

POST methods start as HTTP requests with certain arguments (in this case, the subject and body of the suggestion we want to add to the database) and sends it to the server. The server interprets the POST method as a desire to add it to the database, does so, and then returns a response: 200 if successful, and 404 if not.

## Suggestion Form

We'll start with a POST method to add a suggestion to the database. This isn't terribly difficult; we just need a couple changes to our `handleSubmit` function.

### Imports

A familiar section. We need to install axios to help make API calls and GET/POST methods in general, so let's go ahead and install that by running `npm install axios` in the `src` directory.

Then, in `src/components/SuggestionForm.js`, add the import to the top of the file.

```javascript
import axios from 'axios'
```

### Creating a POST Method

We modify `handleSubmit` like so:

```javascript
const SuggestionForm = () => {
  const [ subject, setSubject ] = useState("")
  const [ body, setBody ] = useState("")
  const [ showNotif, setShowNotif ] = useState(false) 

  const handleSubmit = (e) => {
    e.preventDefault()
    console.log(subject)
    console.log(body)

    // create a new suggestion and add to database
    const newSuggestion = {
      subject: subject,
      body: body
    }
    console.log(newSuggestion)
    axios.post('http://127.0.0.1:3001/suggestions/add', newSuggestion)
      .then(res => console.log(res.data));
		
    setSubject('')
    setBody('')
    setShowNotif(true)
  }
  // ...
}
```

Consider the lines that we've just recently added. We first make a JavaScript Object that contains the information we want to add to our database. Then, we create a POST method with axios and send it to our route for POST methods defined in `server.js`. If that succeeds, we'll print the response data to make sure it matches what we sent. Everything else we did, we keep the same.

## Heavy-Listing

TBD