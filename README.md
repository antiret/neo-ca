# Neo

(Will be completed later)
![i like pizza](https://bucket.inqi.dev/-NOPROD/i%20like_%20pizza.svg)
> [!WARNING]
> Neo's Certificate Authority is for local development, and your OS and browser **WILL NOT** recognise it! You will be required to trust it yourself. Only trust a root you generated yourself, and never share your `data/` folder. Read https://inqi.dev/neo-ca/docs/trust-my-browser.html for more information.

# Installation
Installing Neo and getting your website ready is easy! (Scroll down for the section <b>Neo verification</b> to know how to verify and create your domain.)
> [!NOTE]  
> You need Python to use Neo. 


# Neo verification
**You can make custom, local TLDs** using your Windows installation's "hosts" file.
<br>
*How?*
<br>
Add this to C:\Windows\System32\drivers\etc\hosts. NOT hosts.ics!
<br>
Add this entry to the hosts file:
<br>
````hosts
# Neo Local Certificate Authority
127.0.0.1       example.com
````
<br>
You <b>will</b> lose access to existing domains if you put a existing domain into your entry. <i>Instead, maybe lean towards adding your own TLD?</i>
<br>
Flush your DNS with <code>ipconfig /flushdns</code>. Ping your domain with <code>ping {domain}</code> after. (Note that you WILL need an administrator-elevated CMD!)
