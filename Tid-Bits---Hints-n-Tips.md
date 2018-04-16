# Intro
This page is just for code snippets which do useful things.

## Display Posts in Reverse Order
In Posts Controller, add the command `order` to the `index` function and state, within a string, the column that you want to order by and the direction. 

So, to show all posts in the Posts index page, from newest to oldest, we append the method `.order('created_at DESC')` to our existing line of code which shows all posts. 

```Ruby
# /app/controllers/posts_controller.rb

  def index
    @posts = Post.all.order('created_at DESC')
  end
```

**created_at** is the name of the column in the database that we are choosing to order by. 

## Enable New Lines / Return Carriages In Posts
When posts are submitted to the database, new lines are preserved in the database but just not shown in the HTML page. To see this, submit a posts which includes new lines and then check the Posts table in the db. You'll see in the **message** column that there are `\r`s which represent where new lines have been inserted.

To enable the HTML to show these new lines, we use the `simple_format()` method on embedded ruby code which displays the posts within the Posts views file:

```html
# /app/views/posts/index.html.erb

<% @posts.each_with_index do |post, idx| %>
  <div id="post_div_<%=idx%>" class='news_deck'>
    <p id="post_body_<%=idx%>"><%= simple_format(post.message) %></p>
    <p id="post_user_<%=idx%>"><%= post.user.email %></p>
    <br>
    .
    .
    .
  </div>
<% end %>
```