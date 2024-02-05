BankID works by first creating an `order`, getting some secrets back, and then polling that order via `collect` to check if it's been signed. Once it has, you can consume its response once-and-only-once. This creates a few issues.

First, we have to store the secrets for the duration of the signing. In earlier versions of the gem, that was left as an exercise for the reader but starting with version 3, the secrets have been moved to `Rails.cache` with a short expiry time. The reasoning for this is that it can't live in memory (since that quickly breaks multi-process servers) and the database is ill-suited for the task—the data returned from BankID is fairly radioactive, as far as PII is concerned.

Secondly, we'll have to be careful with how and where we get our answer back. Mobile devices have to flip away from the web page in order to sign or authenticate and if we can only read the response once, we don't want it to happen in an inactive web page. More on that later, when we talk JavaScript.

## Logging in

The controller itself can be fairly short:

```ruby
class LoginsController < ApplicationController
  def destroy
    result = Bankid.cancel(params[:id])
    redirect_to root_path, notice: "Login cancelled."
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

  def new
    order_ref = Bankid.generate_authentication(ip: request.remote_ip, visible_data: "Please login!")
    redirect_to login_path(order_ref)
  end

  private

  def create_login!(user, device)
    Login.create!(name: user.name, uid: user.personal_number, device: device.to_json)
  end
end
```