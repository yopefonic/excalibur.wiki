> WORK IN PROGRESS

Sometimes you have a page with the same object but that is presented in a different way. For instance you might have a user profile with different areas and you might want to set the title of the page slightly different.

## Example: User profile with tabs

### Case

A user page has a general tab and a tab with personal details of the user. The title needs to change between these pages. where the on the general page it should say: 

> my_site | user: [user_name]

on the details page is should be: 

> my_site | user: [user_name]'s details

### User

```ruby
class User < ActiveRecord::Base
  attri_accessor :name
end
```

### Excalibur::Decorator

```ruby
class Excalibur::UserDecorator < Excalibur::Decorator
  excalibur_set_title_content :prefix, 'my_site | '
  excalibur_set_title_content :body, proc { |obj| obj.title_body }
  excalibur_set_title_content :suffix, proc { |obj| obj.title_suffix }
end
```