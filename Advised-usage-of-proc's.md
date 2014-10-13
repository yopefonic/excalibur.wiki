In order for Excalibur to be completely customizable you can use a ruby proc to add your own logic. It is however something that you might want to test as well! Especially when you logic get's more complex it will be useful to use your decorator to delegate some of the responsibility there instead of relying on a proc that is run on render. This way you can test the functionality isolated of the overall functionality and separate concerns.

## Example: Photo album app.

### Case

You are building an app that has photo albums and you are presenting an album of photo's on a page that you can share via Facebook and Twitter. You will have to provide the images in an album and appoint the correct OpenGraph type and Twitter Card type for when the album is empty, has one image and has multiple images. It should also deal with the name and description properly in the title and meta tags that deal with it.

**So what is needed:**

* Title base on album name and user name set in title tag, OpenGraph meta tag and Twitter Card meta tag
* Description in the standard, OpenGraph and Twitter Card meta tags.
* Twitter handle of the user for Twitter Card.
* Twitter Card type
* Twitter Card image tags based on what type of card
* Facebook OpenGraph type
* Facebook OpenGraph image(s)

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

  attr_accessor :file_url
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
  excalibur_set_meta_tag :name, 'twitter:title', proc { |obj| obj.render_title }
  excalibur_set_meta_tag :name, 'twitter:description', proc { |obj| obj.render_description }
  excalibur_set_meta_tag :name, 'twitter:creator', proc { |obj| obj.user.twitter_name }
  # twitter type will change if the album has none, 1 or more images. 
  # This logic is a little more complex so putting it in a method makes 
  # sense.
  excalibur_set_meta_tag :name, 'twitter:card', proc { |obj| obj.twitter_type }
  # based on the type we will either need one of these image tags, or
  # none. The methods calls will return the url or nil depending on what 
  # type the twitter card is. A return of nil will not render a meta tag.
  excalibur_set_meta_tag :name, 'twitter:image', proc { |obj| obj.twitter_single_url }
  excalibur_set_meta_tag :name, 'twitter:image0', proc { |obj| obj.twitter_gallery_image(0) }
  excalibur_set_meta_tag :name, 'twitter:image1', proc { |obj| obj.twitter_gallery_image(1) }
  excalibur_set_meta_tag :name, 'twitter:image2', proc { |obj| obj.twitter_gallery_image(2) }
  excalibur_set_meta_tag :name, 'twitter:image3', proc { |obj| obj.twitter_gallery_image(3) }

  excalibur_set_meta_tag :property, 'og:title', proc { |obj| obj.render_title }
  excalibur_set_meta_tag :property, 'og:description', proc { |obj| obj.render_description }
  # facebook does not have a type for galley
  excalibur_set_meta_tag :property, 'og:type', 'other'
  # facebook can take multiple og:image tags
  excalibur_set_meta_tag :property, 'og:image', proc { |obj| obj.image_urls }

  def title_body
    # you have access to view helper methods using the h variable. Use this 
    # to access things like I18n or any other text helpers you would like 
    # to use.
    h.t('excalibur.album.title', name: name, user_name: user.name)
  end

  # code that you can use multiple times for different tags can be best put 
  # in a method so you're not repeating yourself.
  def image_urls(limit = 4)
    photos.limit(limit).map { |p| p.file_url }
  end

  # more complex logic can be tested more easily and without testing the 
  #  function of configurations by creating a method for it instead of 
  # putting it in a proc
  def twitter_type
    case photos.count
    when 0 then 'summary'
    when 1 then 'photo'
    else        'gallery'
    end
  end

  # if a value is returned with nil it will not be rendered.
  def twitter_gallery_image(id)
    image_urls[id] if twitter_type == 'gallery'
  end

  def twitter_single_url
    image_urls.first if twitter_type == 'photo'
  end
end
```

## Explanation

As you can see in the example above by using the strengths of your decorator you can house complex logic, re-use code and make it more testable. By using your decorator correctly you can make your code more readable even when the code is more complex. Use functions of your decorator in such a way that you can re-use your code as meta tags for multiple platform often require you to provide them with the same information. And last but not least, don't forget to write some tests for it and test it without having to render it on the page.

The proc is a powerful tool but can be a handful when dealing with it the wrong way. So be careful and make sure you separate concerns nicely ;-).