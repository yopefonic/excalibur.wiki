> WORK IN PROGRESS

Sometimes you have a page with the same object but that is presented in a different way. For instance you might have a user profile with different areas and you might want to set the title of the page slightly different. Of course you could pass a new configuration into the ```entitle``` view method but that can be a hassle and put some logic into the view if you're not careful. 

You can pass options to the decorator when you entitle an object. The second parameter takes an options hash that can include ```:config``` for a full config but also ```:context``` with a hash. This can be anything that you would like so you can use it to switch between the different titles without actually having to create a whole new configuration.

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
  excalibur_set_title_content :body, proc { |obj| "user: #{obj.name}" }
  excalibur_set_title_content :suffix, proc { |obj| obj.title_suffix }

  # @context gives you access to the context passed into the options 
  # during entitle. It is also available as obj.context
  def title_suffix
    if @context[:title_type] == :details
      "'s details"
    else
      ''
    end
  end
end
```

### In the view's

for the normal user page view:

```erb
<% entitle @user %>
```

for the details page view:

```erb
<% entitle @user, context: { title_type: :details } %>
```

## Explanation

The context is ideal when you have the same object and you would like to present it in slightly different ways. The example limits to use in the title but of course you could also apply this to any meta tags or the description.