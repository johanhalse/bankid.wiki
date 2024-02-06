Bankid has slowly but surely moved to using QR codes for signing and authentication. This gem uses the excellent [RQRCode](https://github.com/whomwah/rqrcode) for displaying them so you can pick format, size, color, etc.

Displaying it is a fairly simple affair once you've written your [controller](https://github.com/johanhalse/bankid/wiki/Writing-a-login-controller): there's a method available on the @bankid_secret object you received from your `collect` call.

```erb
<%# logins/show.html.erb %>
<div>
  <%=
    @bankid_secret.qr_code.as_svg(
      color: "000",
      shape_rendering: "crispEdges",
      module_size: 11,
      standalone: true,
      use_path: true,
      viewbox: "svg.viewBox"
    ).html_safe
  %>
</div>
```

That will give you a nice svg that scales within its container. For more options, check out the RQRCode documentation: there are tons of options for displaying as png, transparency, compression, you name it.

## Refreshing

That first QR code will work for a moment, but after five seconds or so the user's client application will give you an error message saying the QR code is invalid. The official docs say to refresh it once every two seconds. Here's a Stimulus controller for doing that:
```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  connect() {
    this.interval = setInterval(this.refresh.bind(this), 2000);
  }

  disconnect() {
    clearInterval(this.interval)
  }

  refresh() {
    if(document.hasFocus()) {
      this.element.requestSubmit();
    }
  }
}
```

This controller, when attached to a form, submits every two seconds. Why a form? Because forms, when using Turbo, allow you to quickly and easily replace content on the page using [Turbo streams](https://turbo.hotwired.dev/handbook/streams). Set the `data-turbo-stream="true"` attribute on your form and it will fetch the view as a turbo stream, letting you update the QR code without touching the rest of the page.

Why only submit when focused? If your user is on a mobile device like a phone or a tablet, you have to supply them with an autostart link in addition to the QR code. The autostart link will open the BankID application on the same device, putting your web page in the background while the user authenticates. Some devices will happily fire intervals in the background, and BankID only lets you read a completed order once: any subsequent reads will return "No such order." That's not good, especially since most devices will trigger a page refresh upon returning to the page. You'll want to save the final `collect` call for that refresh.

## Autostart link

There's a convenience function available for the autostart link:

```erb
<% link_to "Sign in on this device", @bankid_secret.autostart_link(request.url) %>
```

`request.url` in the example above tells the autostart link to return the user to that url when signing is complete. Using `request.url` is probably a good idea: if the return url is different than the one the user was originally on, the BankID application will open a new browser tab over it and confuse everyone. But your use case might be different, so it's configurable.