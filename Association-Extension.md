The `Subroutine::AssociationFields` module provides an interface for loading ActiveRecord instances easily.

```ruby
require "subroutine/association_fields"

class UserUpdateOp < ::Subroutine::Op
  include ::Subroutine::AssociationFields

  association :user

  with_options groups: "update" do
    string :first_name 
    string :last_name
  end

  protected

  def perform
    user.update_attributes(update_params)
  end
end
```

```ruby
require "subroutine/association_fields"

class RecordTouchOp < ::Subroutine::Op
  include ::Subroutine::AssociationFields

  association :record, polymorphic: true

  protected

  def perform
    record.touch
  end
end
```
