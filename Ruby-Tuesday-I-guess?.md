# Welcome to the ruby-wiki wiki!

So far this is just service objects, but we'll get there...
 
## Service Objects

```ruby
controller CarsController < ApplicationController
  def index
    # ASSUMPTION: login handling w/ `@current_user`

    @current_user.cars.order(date_bought: :desc)
  end
end
```

### Persisence



### Data Fetching

### Data Transformation

