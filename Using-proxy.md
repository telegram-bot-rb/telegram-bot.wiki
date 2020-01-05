## SOCKS

It's only possible to setup SOCKS proxy for all TCP connections at once.

```ruby
# Gemfile
gem 'socksify', require: false

# config/initializers/socksify.rb
if ENV['SOCKS_SERVER']
  require 'socksify'
  TCPSocket.socks_server = ENV['SOCKS_SERVER']
  TCPSocket.socks_port = ENV['SOCKS_PORT']
  TCPSocket.socks_username = ENV['SOCKS_USERNAME']
  TCPSocket.socks_password = ENV['SOCKS_PASSWORD']
end
```

See [discussions](https://github.com/telegram-bot-rb/telegram-bot/issues/98) more details.