**Source:** https://realpython.com/flask-google-login/#creating-a-google-client

The first step to enable a _Google Login_ option is to register your application as a client to Google. Let’s walk through the steps to do that.

First, note that you will need a Google Account. You already have one if you use Gmail.

Next, go to the [Google developers credentials page](https://console.developers.google.com/apis/credentials).

Once in, you may be prompted to agree to their terms of service. Should you agree to those, press the _Create credentials_ button on the next page. Select the option for **OAuth client ID**:


<img width="1194" height="580" alt="image" src="https://github.com/user-attachments/assets/14e0136b-b91b-4904-a1ca-012ec3ade829" />


Select the Web application option at the top. You can provide a name for the client in the Name field as well. The name you provide will be displayed to users when they are consenting to your application acting on their behalf.

You’ll be running your web application locally for now, so you can set the Authorized JavaScript origins to https://localhost:7007 and Authorized redirect URIs to https://localhost:7007/googlelogin/callback (see image below). This will allow your local Flask application to communicate with Google. Finally, hit Create and take note of the `client ID` and `client secret`. You’ll need both later.

<img width="612" height="831" alt="image" src="https://github.com/user-attachments/assets/ef6c91cd-e91e-4c05-8dd0-ec7d14cd3816" />