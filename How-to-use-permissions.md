In this article you will learn how to use **Faalis** permissions. The **Faalis** permissions are really simple and most of the time you don't need to be worry about them.

## Model permissions
By default all the models of a Rails application inherit from `ActiveRecord::Base`. **Faalis** added a [Concern](http://api.rubyonrails.org/classes/ActiveSupport/Concern.html) to `ActiveRecord::Base` to apply permission system on every model. `Faalis::Permissions` is that Concern.
`Faalis::Permissions` add default permissions to any model or object which include it. Default permissions are `read`, `create`, `update`, `destroy` (**Faalis** uses [cancan](https://github.com/ryanb/cancan)).

### Change permissions
TODO

## Objects permissions
In your application you may come to a situation which you need to apply permissions on an object, a non-model object (For example if you need to add a non-model dashboard module to dashboard). In this case you just need to include `Faalis::Permissions` in your class and add your class to `models_with_permission` variable in `config/initializers/faalis.rb` like:

```ruby
config.models_with_permission = ["Faalis::Permissions::Auth",
                                 "Permissions::Others",
                                 "Permissions::Places"]

```