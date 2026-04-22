# Ruby TDD Reference

## Frameworks

RSpec is the default for most Ruby and Rails projects. Minitest ships with Ruby and is preferred in projects that avoid extra dependencies or follow Rails' own test conventions. Check the Gemfile to confirm which is in use.

## RSpec

Test files live in spec/ and use a _spec.rb suffix. The top-level block is `RSpec.describe ClassName` or `RSpec.describe '#method_name'` for instance methods and `.method_name` for class methods. Individual examples use `it 'description'`. Nested contexts use `describe` or `context` to group related scenarios.

```ruby
# spec/models/order_spec.rb
require 'rails_helper'

RSpec.describe Order do
  describe '#total' do
    it 'returns zero for an empty order' do
      order = Order.new
      expect(order.total).to eq(0)
    end

    it 'sums the prices of all items' do
      order = Order.new
      order.add_item(price: 10)
      order.add_item(price: 5)
      expect(order.total).to eq(15)
    end
  end
end
```

Use `let` for lazily-evaluated test data and `let!` when the value must exist before the example runs. Use `subject` to refer to the object under test, especially with one-liner matchers. Use `before` blocks for shared setup within a describe or context group.

```ruby
let(:user) { User.new(email: 'test@example.com') }
let!(:product) { Product.create!(name: 'Widget', price: 9.99) }
subject(:order) { described_class.new(items: [item]) }

before do
  allow(PaymentGateway).to receive(:charge).and_return(true)
end
```

Running RSpec:

```
bundle exec rspec                                      # all tests
bundle exec rspec spec/models/order_spec.rb            # one file
bundle exec rspec spec/models/order_spec.rb:12         # one example by line
```

Recommended .rspec file:

```
--require spec_helper
--format documentation
--color
```

## Minitest

Test files live in test/ and use a _test.rb suffix. Test classes inherit from Minitest::Test. Each test is a method prefixed with test_. Setup runs before each test via a setup method.

```ruby
# test/models/order_test.rb
require 'test_helper'

class OrderTest < Minitest::Test
  def setup
    @order = Order.new
  end

  def test_total_is_zero_for_empty_order
    assert_equal 0, @order.total
  end

  def test_total_sums_item_prices
    @order.add_item(price: 10)
    @order.add_item(price: 5)
    assert_equal 15, @order.total
  end
end
```

Running Minitest:

```
bundle exec rake test
ruby -Itest test/models/order_test.rb
```

## RSpec Matchers

Equality: `eq` for value equality, `eql` for strict type-and-value equality, `equal` for object identity.

Truthiness: `be_truthy`, `be_falsey`, `be_nil`.

Collections: `include`, `match_array` (order-independent), `have_attributes`.

Exceptions: `raise_error(ErrorClass)`, `raise_error(ErrorClass, /message pattern/)`.

Change: `change(object, :method).by(n)`, `change(Model, :count).by(1)`.

```ruby
expect(result).to eq(42)
expect(array).to include('foo')
expect(array).to match_array(['a', 'b'])
expect { risky_call }.to raise_error(ArgumentError, /bad input/)
expect { order.add_item(item) }.to change(order, :total).by(10)
expect { Order.create! }.to change(Order, :count).by(1)
```

## Test Doubles and Mocking

Use `double` for a generic fake object. Use `instance_double` when you want RSpec to verify the double against the real class interface — this prevents stubs from drifting from the actual API.

```ruby
payment = double('Payment', amount: 100, paid?: true)
mailer = instance_double(UserMailer)

allow(mailer).to receive(:welcome).and_return(true)
expect(mailer).to have_received(:welcome).with(user)
```

Use `spy` when you want to record calls for later assertion without setting up explicit stubs upfront.

Mock only at system boundaries: external HTTP APIs, email delivery, payment processors, and file system operations. Do not mock your own domain objects — use real instances so the tests exercise real logic.

## Rails-specific Patterns

Prefer request specs over controller specs. Request specs exercise the full stack from routing through the response and are closer to real usage.

```ruby
# spec/requests/orders_spec.rb
RSpec.describe 'Orders', type: :request do
  describe 'POST /orders' do
    it 'creates an order and redirects' do
      expect {
        post orders_path, params: { order: { item_id: item.id } }
      }.to change(Order, :count).by(1)
      expect(response).to redirect_to(order_path(Order.last))
    end
  end
end
```

Model validation specs can use shoulda-matchers for concise one-liners:

```ruby
RSpec.describe User, type: :model do
  it { is_expected.to validate_presence_of(:email) }
  it { is_expected.to validate_uniqueness_of(:email) }
  it { is_expected.to belong_to(:account) }
end
```

When using Factory Bot, define factories in spec/factories/ and use `create` for persisted records and `build` for in-memory instances. Avoid overusing `create` — it hits the database and slows suites.

```ruby
let(:user) { create(:user) }
let(:guest) { build(:user, role: :guest) }
```

## File Structure

```
project/
  lib/
    order.rb
  spec/
    spec_helper.rb
    rails_helper.rb
    support/
      shared_examples/
    models/
      order_spec.rb
    requests/
      orders_spec.rb
    services/
      checkout_service_spec.rb
```

For non-Rails projects, replace rails_helper with spec_helper and remove the requests layer.
