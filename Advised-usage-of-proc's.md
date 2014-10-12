> WORK IN PROGRESS

In order for Excalibur to be completely customizable you can use a ruby proc to add your own logic. It is however something that you might want to test as well! Especially when you logic get's more complex it will be useful to use your decorator to delegate some of the responsibility there instead of relying on a proc that is run on render. This way you can test the functionality isolated of the overall functionality and separate concerns.

## Example: Photo album app.

### Case

You are building an app that has photo albums and you are presenting an album of photo's on a page that you can share via Facebook and Twitter. You will have to provide the images in an album and appoint the correct OpenGraph type and Twitter Card type for when the album is empty, has one image and has multiple images. It should also deal with the name and description properly in the title and meta tags that deal with it.

**So what is needed:**

* Title base on album name and user name set in title tag, OpenGraph meta tag and Twitter Card meta tag
* Description in the standard, OpenGraph and Twitter Card meta tags.
* Twitter handle of the user for Twitter Card.
* Twitter Card type
* Facebook OpenGraph type

### application models

To give you an idea how the application looks on the model side.

```ruby
class User < ActiveRecord::Base
  has_many :albums

  attr_accessor :name, :twitter_name
end
```

```ruby
class Album < ActiveRecord::Base
  has_many :photos
  belongs_to :user

  attr_accessor :name, :description
end
```

```ruby
class Photo < ActiveRecord::Base
  belongs_to :album

  attr_accessor :file
end
```

### Excalibur::Decorator

```ruby 
class Excalibur::AlbumDecorator < Excalibur::Decorator
  # access the title_body instance method for the decorator
  excalibur_set_title_content :body, proc { |obj| obj.title_body }

  # access an attribute of the object directly
  excalibur_set_description_content :body, proc { |obj| obj.description }

  # using the preset decorator instance method to render the title and 
  # description
  excalibur_set_meta_tag :name, 'twitter:title', proc { |obj| 
    obj.render_title 
  }
  excalibur_set_meta_tag :name, 'twitter:description', proc { |obj| 
    obj.render_description 
  }

  excalibur_set_meta_tag :property, 'og:title', proc { |obj| 
    obj.render_title 
  }
  excalibur_set_meta_tag :property, 'og:description', proc { |obj| 
    obj.render_description 
  }

  def title_body
    # you have access to view helper methods using the h variable. Use this 
    # to access things like I18n or any other text helpers you would like 
    # to use.
    h.t('excalibur.album.title', name: name, user_name: user.name)
  end
end
```
