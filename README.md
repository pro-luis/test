const notifier = require('node-notifier');

notifier.notify({
  title: 'Hello!',
  message: 'This is a notification from Node.js.',
  sound: true,
  wait: false
});
