BankID works by first creating an `order`, getting some secrets back, and then polling that order via `collect` to check if it's been signed. Once it has, you can consume its response once-and-only-once. This creates a few issues.

First, we have to store the secrets for the duration of the signing. In earlier versions of the gem, that was left as an exercise for the reader but starting with version 3, the secrets have been moved to `Rails.cache` with a short expiry time. The reasoning for this is that it can't live in memory (since that quickly breaks multi-process servers) and the database is ill-suited for the task—the data returned from BankID is fairly radioactive, as far as PII is concerned.

Secondly, we'll have to be careful with how and where we get our answer back. Mobile devices have to flip away from the web page in order to sign or authenticate and if we can only read the response once, we don't want it to happen in an inactive web page. More on that later, when we talk JavaScript.

## Logging in

The controller itself can be fairly short:

```ruby
class LoginsController < ApplicationController
  def new
    order_ref = Bankid.generate_authentication(ip: request.remote_ip, visible_data: "Please login!")
    redirect_to login_path(order_ref)
  end

  def show
    @bankid_secret, result = Bankid.collect(params[:id])
    return render "signatures/show" if result.pending?

    if result.success?
      create_login!(result.user, result.device)
      redirect_to root_path, notice: "Login successful!"
    else
      redirect_to root_path, notice: Bankid.translated_hint_code(result.hint_code)
    end
  end

  def destroy
    result = Bankid.cancel(params[:id])
    redirect_to root_path, notice: "Login cancelled."
  end

  private

  def create_login!(user, device)
    Login.create!(name: user.name, uid: user.personal_number, device: device.to_json)
  end
end
```

You start the process by going to `new_login_path`. The BankID API always requires the IP address of your user, and the `visible_data` property is what the user sees before signing. It can be omitted, and will then show the default message and the name of your company, as stored in your certificate. The `generate_authentication` method used here will store the [secrets](https://www.bankid.com/en/utvecklare/guider/teknisk-integrationsguide/graenssnittsbeskrivning/auth) in your Rails cache and return an order reference that you then use during the login lifecycle. Your first order of business is to redirect to the polling endpoint, which is `logins#show` here.

The show endpoint calls the `collect` method using the order reference we received earlier. You'll get two objects back: a `Secret` object you can use to show a QR code for the user to scan, and a `Result` object that you can check for success or failure, and hints to the user.

## Results

If your `Result` object is still `pending?` that means the user hasn't signed it yet. The BankID documentation says to check every two seconds, which is reasonable. You'll probably want to do this with a JavaScript controller and `setInterval`, but you can absolutely use a meta refresh if you're hardcore.

If the result is a `failure?` then you have to show the user why. There's a convenience function called `Bankid.translated_hint_code(result.hint_code)` that you can use. It contains the Swedish and English translations lifted from the [official documentation](https://www.bankid.com/en/utvecklare/guider/teknisk-integrationsguide/rp-anvaendarfall) and will respect the controller's `I18n.locale` setting. In the controller above, you see it used to present a flash message to the user after redirecting them away from the login flow.

If the result is a `success?` you'll have your data in `result.user` and `result.device` respectively. The user contains `personal_number`, `name`, `given_name`, and `surname`. That's probably what you want. The `device` object contains the IP of the signing device, along with the BankID issue date, signature, and ocsp response. Could be important for verifying later.

## Cancelling

When displaying the QR code to your user, there should be a prominent button to `cancel`. That's the `destroy` action you see in the controller above. Call that, and your order will disappear.