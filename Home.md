In our product elCinema V3 we are doing SSO with the same way in the [official documentation](https://meta.discourse.org/t/official-single-sign-on-for-discourse/13045) but with small changes:

1. In this documentation the initiation of the process should be done from the forum By clicking "Login" from **discourse** which should go to the "sso_url" in **elCinemaV3** with a "signed payload".
2. That payload is generated in **discourse** in this API "/session/sso" and then redirect us to the "sso_url"

Our Scenario is a little bit different as we need this all done in the **core** server side after our normal user login from the **elCinemaV3** and don't need to go to the forum to login so we need to initiate the same scenario that done when clicking on the login button in the forum.

You will find all our code in the core in `users_controller.rb` under `forumsso` API [here](https://github.com/damlag/elcinema-core/blob/master/app/controllers/api/users_controller.rb)

**We did this through the following steps:**

We create a [plugin "elcinema_sso"](https://github.com/MustafaZain/elcinema-sso) in **discourse** that clone the "/session/sso" API which generates the (PAYLOAD and SIGNATURE).

So, that plugin creates an API "/session/elcinema_soo" which do the same behavior in the original API but rather than redirection to the "sso_url" with the generated parameters, we change that behavior to return the URL as a json reply.

```
    if SiteSetting.enable_sso
      @url = DiscourseSingleSignOn.generate_url(params[:return_path])
      render :json => data = { url: @url }, :status => '200'
    else
      render nothing: true, status: 404
    end
```

You can find this code [here](https://github.com/MustafaZain/elcinema-sso/blob/master/plugin.rb#L18)


***


And in [app/controllers/api/users_controller.rb#forum_sso](https://github.com/damlag/elcinema-core/blob/master/app/controllers/api/users_controller.rb#L51), we extracted the Payload "query".

```
query = URI.parse(JSON.parse(Faraday.get("#{ENV["FORUM_API_URL"]}session/elcinema_sso?return_path=/").body)["url"]).query
```

No we have the same parameters that the user goes to the "sso_url" _which is in our side_, So we continue the behavior of the original documentation to create the sso object which contains the user data that just signed in now in elCinemaV3.

```
      user = User.find(params[:id])
      secret = ENV["FORUM_SSO_SECRET"]
      sso = Discourse::SingleSignOn.parse(query, secret)
      sso.email = user.email
      sso.name = user.name
      sso.username = user.username
      sso.external_id = user.id
      sso.avatar_url = user.avatar
      sso.sso_secret = secret
```


***


Now in the official documentation the user should redirect back to the forum which is natural if the user is coming from which they said to be done as the following:
```
redirect_to sso.to_url("http://l.discourse/session/sso_login")
```

And the user redirect back to the forum to set the cookies.

_But wait, We said before we need to do everything in the behind while user is logging in (server side) and don't need to redirect the user to the forum **and** we can't set the cookies that the forum must generate by itself in the server side **So,** this part must be done in the client side_

**So our solution was to get that cookies and set it manually during setting our normal session while user is logging in.**

So that needs a change in **discourse**, that's why we do [another API in our plugin](https://github.com/MustafaZain/elcinema-sso/blob/master/plugin.rb#L18) called `session/elcinema_sso_login` which is a clone of the original API `session/sso_login` inside **discourse** and do the same behavior of the original one except we replace any redirection with a json response contains needed data to set the cookies in the client side or any error message.

```
      if user = sso.lookup_or_create_user
        if SiteSetting.must_approve_users? && !user.approved?
          render text: I18n.t("sso.account_not_approved"), status: 403
        else
          log_on_user user
        end

        render :json => user , :status => '200'
      else
        render text: I18n.t("sso.not_found"), status: 500
      end
```
you can find this code [here](https://github.com/MustafaZain/elcinema-sso/blob/master/plugin.rb#L43) also the original `sso_login` API in the original discourse repository [here](https://github.com/discoursehosting/discourse/blob/master/app/controllers/session_controller.rb#L93)

_Notice: the original code can be changed Any time so we need to update or plugin to match the original code._


***

Now we have the user details and the cookies too in [that response](https://github.com/damlag/elcinema-core/blob/master/app/controllers/api/users_controller.rb#L60)

```
response = Faraday.get(sso.to_url("#{ENV["FORUM_API_URL"]}session/elcinema_sso_login"))
```

So the server side part is finished here and we just return the cookies that should be set in the browser in the API 'forum_sso' API response

```
success({cookies: response.headers['set-cookie']})
```

***

Please note that we set the user external_id which is the user id in the forum so we can use this in any future `POST` request to the forum, and this is done in the following line:

```
user.update({external_id: JSON.parse(response.body)['user']['id']}) if JSON.parse(response.body)['user'].present?
```

Also `forum_sso` API now is called from the web inside the `application_controller` during setting the session in the normal login inside `set_session_discourse` method and set the cookies as the following:

```
    payload = CORE_get('users', data['id'], 'forumsso')
    response_cookie = payload['cookies'].present? ? CGI::Cookie::parse(payload['cookies']) : {}
    cookies['_t'] = { value: response_cookie['_t'], domain: ENV['FORUM_COOKIE_DOMAIN'], expires: 6.months.from_now }
```