# Sample non-rails application

```ruby
require 'telegram/bot'

TOKEN = 'secret:token'

class WebhooksController < Telegram::Bot::UpdatesController
  def start(*)
    respond_with :message, text: 'Hello!'
  end
end

bot = Telegram::Bot::Client.new(TOKEN)

# poller-mode
require 'logger'
logger = Logger.new(STDOUT)
poller = Telegram::Bot::UpdatesPoller.new(bot, WebhooksController, logger: logger)
poller.start

# OR
# rack-app. Better use some router and mount on some secret endpoint.
run Telegram::Bot::Middleware.new(bot, WebhooksController)
```