##Sinatra Messages Lecture

First thing, read the README. Second, get a high level overview of what your app is trying to do. Avi talks about keeping a model in your head of what you are building. I think this is really important, no matter how small or big your app. Think about how the user is going to use it, what the end goal of your app is. It's easy to get lost in the fine details of code and lose perspective on bigger picture. When thinking about the response cycle, start at the url endpoint and work your way back from there. 

Overview: In our console, we want to be able to run `ruby bin/post_message.rb` to submit a POST request. This POST request will look for our `POST` action in `app.rb`. The `POST` action will then create a message using the params that we entered in our console. When we refresh the page, we submit a `GET` request and display our message. Our messages also need to persist, so that when you go through another request cycle, all of the messages are still there.

Let's open up `app.rb`, which is our controller. 
####Question: What lives inside our controllers? (Actions)


###Build POST route using params that we input from our console

```ruby
post '/' do
    Message.create(
      to: params[:to],
      from: params[:from],
      content: params[:content]
    )
  end
```

Ok great, so we know have a way to create a message, let's update our database schema to handle the request.

```ruby
class CreateMessages < ActiveRecord::Migration
  def change
    create_table :messages do |t|
      t.string :from
      t.string :to
      t.text :content
      t.timestamps
    end
  end
end
```

####Question: In order to put our database changes into play, what do we need to do next? (Migrate the db)

We now have a way to submit a POST, and somewhere to store it. 
####Question: What will happen if we submit a POST right now? 
In order to view it on our screen, we have to build out our view, so let's do that. Iterate over `@messages`, which can access since it's in our controller. The controller is talking to the db, providing us with the info to display.

```ruby
<div id="message-stream">
  <% @messages.each do |message| %>
    <div class="message">
      <div class="to">
       To: <%= message.to %>
      </div>
      <div class="from">
        From: <%= message.from %>
      </div>
      <div class="content">
        <%= message.content %>
      </div>
      <div class="time">
        <%= message.created_at %>
      </div>
    </div>
  <% end %>
</div>
```
