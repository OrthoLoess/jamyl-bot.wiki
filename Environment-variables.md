The .env file is used to set any settings which shouldn't be commited to source control, either because they are specific to a particular environment (e.g. database settings) or because they need to be kept secret (e.g. slack API tokens).

For best performance, these can be set as environment variables in other ways, this depends on your server setup. If you use Laravel's config caching, the performance difference should be somewhere between negligible and none.

Most are fairly simple to understand, and the defaults that are present in teh example should be ok for a development environment. The file drivers for cache adn sessions are not particularly suited to a production environment however.
If you can set up redis on your server, that is a good choice for both, otherwise database can work well enough, see the laravel docs for more details (settings other than file or redis will require further setup).

The pheal cache setting must be either database or redis. If it is set to database, you will need to create the table.

EVE_CLIENT_ID, EVE_CLIENT_SECRET and EVE_REDIRECT are the settings from eve SSO. The app is set to respond to redirects sent to yourdomain.com/callback

For communicating with slack, 3 things are needed. You will need to have a slack account that is used for access control. This account needs to be an admin on slack and will need to be in every private groups that is controlled by the program. It must be a full user, not a bot. SLACK_API_TOKEN is this users api token from [the slack api website](https://api.slack.com/web).The SLACK_POST_URL is for an incoming webhook integration. This should be set up by the user who's api token is being used (so that it can post to all channels that user is in).

The SLACK_ADMIN_TOKEN is a little more complicated. It is the token that is used by the slack admin pages when using the API. To find it, you can use the dev tools in your browser to look at requests while doing something like sending a slack invite, or disabling a user, or you can find it in the source of the admin pages (look through the javascript that is sent inline).

The next block of 3 tokens are given by the slash commands webhook. The one you are most likely to want is /ping, which should point to yourdomain.com/sendping. Once this is set up in slack admin, it will give you a token, which should be put into PING_TOKEN.

Other commands:
- `/register` points to yourdomain.com/registerslack - This can be used by a new user to skip waiting for the cron job to notice that they have registered.
- `/portrait` points to yourdomain.com/portrait - This returns the user's eve character portrait, potentially useful for setting avatars.

The final setting is SLACK_DOMAIN. This needs to be the domain actually serving the slack bot. I use a slack. subdomain, so this setting would be slack.yourdomain.com
