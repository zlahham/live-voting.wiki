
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

## Test environment switching in the view

The way they determine which environment they are in is a bit strange. This is because it's in the erb of the index.html.erb. They've put code for the test environment in the production code. 

```   
 <% if defined?(PusherFake) %>
      Pusher.instance = <%== PusherFake.javascript %>;
    <% else %>
      // Other environments, such as production.
    <% end %>

```

What I am understanding it does is gets PusherFake to run if in the test environment. Feels a bit dirty as the line above is some javascript to get the window listening. The same thing that $(document).ready does with jquery

```
 window.addEventListener("DOMContentLoaded", function() {
```

not a fan of JS in the erb. But if no other way willing to take a look.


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

### New Bamboo Pusher integration blog post
https://www.new-bamboo.co.uk/blog/2010/05/21/integrating-pusher-into-a-complex-app-in-one-day/