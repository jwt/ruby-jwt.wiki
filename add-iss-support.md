add iss support, usage (in rspec):

```ruby
example_payload = {"hello" => "world", "iss" => 'jwtiss'}
example_secret = 'secret'
example_jwt = 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJoZWxsbyI6IndvcmxkIiwiaXNzIjoiand0aXNzIn0.nTZkyYfpGUyKULaj45lXw_1gXXjHvGW4h5V7okHdUqQ'

JWT.decode(example_jwt, example_secret, true, {iss: 'jwtiss'})
```
or

```ruby
begin
  JWT.decode(example_jwt, "secret"t, true, {iss: 'jwtiss'})
rescue JWT::InvalidIssuerError
  # Invalid issuer
end
```