# Add members to a project
```js
const fulcrum = require('fulcrum-app');
const Client = fulcrum.Client;

const client = new Client('your-api-token');

const projectId = 'your-project-id';
const memberIds = ['your-first-member-id', 'your-second-member-id'];

client.memberships.change('project', projectId, 'add', memberIds)
  .then((member) => {
    console.log('success', member);
  })
  .catch((error) => {
    console.log(error.message);
  });
```