>This page will show you how to access all the basic functions of the API: Viewing all current messages, creating a new message, retrieving a specific message, and deleting a message.

## API Functions

## Viewing All Current Messages
<ul>GET http://localhost:<port>/api/messages</ul>
<ul>** This will show all messages that are currently stored within the API, any messages outside of this will not be shown**</ul>


## Creating a New Message
<ul>{ <br>
  "senderId": "alice", <br>
  "receiverId": "bob", <br>
  "content": "Hello!" <br>
} </ul>
<ul> ** This will create the body of the message, as well as create the "To" and "From" ** </ul>

Example
<ul>POST http://localhost:<port>/api/messages <br>
Content-Type: application/json </ul>


## Retrieving a Specific Message
<ul> To retrieve a specific message, simply GET the message by the desired id</ul>

Example
<ul>GET /api/messages/{id}</ul>

## Deleting a Message
<ul> Similarly to retrieving a message, to delete a message simple Delete the message with the desired id</ul>

Example
<ul>DELETE /api/messages/{id}</ul>

