# #present

## Overriding initialize
If you have overridden the initialize method to accept extra arguments, you will need to add some extra arguments to the #present method.

Lets say we have created this presenter:
```ruby
class UserPresenter < ApplicationPresenter
end
```