# #present

## Overriding initialize
If you have overridden the initialize method to accept extra arguments, you will need to add some extra arguments to the #present method.

Lets say we have created this presenter:
```ruby
class UserPresenter < ApplicationPresenter
  def initialize(user, first_name, last_name, blog_posts)
    attr_reader :first_name, :last_name, :blog_posts

    @first_name = first_name
    @last_name  = last_name
    @blog_posts = blog_posts

    super(user)
  end
end
```

calling:
```ruby
present @user
```
Will result in an argument error


### Solution for a single object
If you're calling #present on a single object, simply add the extra arguments to the end of the arguments list:
```ruby
present @user, @user.first_name, @user.last_name, @user.blog_posts
```

### Solution for a collection
If you need to pass arguments into a collection you will need to pass in a block.
```ruby
# List your arguments in the correct order in the returned array
present User.all do |user|
  [
    user.first_name,
    user.last_name,
    user.blog_posts
  ]
end
```
The block must always return an array.

You can also pass any generic arguments along with a block:
```ruby
present User.all, 'foo', 'bar' do |user|
  [user.blog_posts]
end
```
Just make sure to always add the arguments in order.