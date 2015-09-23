
#testing

After having a look at the pusher fake example here is one approach we can take to testing pusher.

Gemfile we need under test: gem "pusher-fake"

requires a file called spec/support/pusher-fake.rb
this contains:
```
require "pusher-fake/support/rspec"
```

pushers faker example has an helper method for the tests to connect to pusher.

https://github.com/tristandunn/pusher-fake-example/blob/master/spec/support/helpers/connect.rb


#Creating Forms

interesting way to use pusher to create li elements in a ul

We could use this same make method to make the multiple choice answers appear.

```
    Chat = Pusher.instance.subscribe("chat");
    Chat.bind("message", function(message) {
      var list = document.getElementsByTagName("ul")[0],
          item = document.createElement("li"),
          text = document.createTextNode(message.body);
      item.appendChild(text);
      list.appendChild(item);
    });
```
