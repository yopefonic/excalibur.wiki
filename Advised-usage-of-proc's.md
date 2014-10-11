> WORK IN PROGRESS

In order for Excalibur to be completely customizable you can use a ruby proc to add your own logic. It is however something that you might want to test as well! Especially when you logic get's more complex it will be useful to use your decorator to delegate some of the responsibility there instead of relying on a proc that is run on render. This way you can test the functionality isolated of the overall functionality and separate concerns.

## Example: Photo album app.

### case

You are building an app that has photo albums and you are presenting an album of photo's on a page that you can share via Facebook and Twitter. You will have to provide the images in an album and appoint the correct OpenGraph type and Twitter Card type for when the album is empty, has one image and has multiple images

### application models

To give you an idea how the application looks on the model side.

```ruby
class Album < ActiveRecord::Base
  has_many :photos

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
  
end
```
