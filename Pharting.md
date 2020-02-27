# What is Pharting?

Pharting is a form of social engineering/confidence trick criminals use to trick people into believing a fraudulent website is a legitimate website by using the person's email address as a trusted element on the fraudulent website.

# Attack Vectors

People usually arrive at a pharting website by clicking on a link in an email, instant message or message forum. The link discreetly embeds the person's email address which is known prior by scouring the Internet or from mailing lists. A mail merge program is used to send the personalized link to each individual email address or to the instant messaging client which is registered to that email address.

The website when accessed will be able to know the visitors email address because it was embedded in the link that was used to access that website.

# Gaining Trust

The website will use information from that email address to make it look legitimate through a number of techniques:

* The website may show "_Welcome back, alice_@_microsoft.com_".
* The website may show an icon from the authority that issued that email address, by using the favicon of the website which can be accessed from a universal location (http://_microsoft.com_/favicon.ico).
* The website may use public WHOIS records to look up the company name of the company that the domain is issued to and display the company name on the website.
* The website may pull your public profile from Gravatar (if you have a Gravatar account) associated with your email address which can contain your publicized telephone number, name, avatar image, IM accounts, etc.

# Example Screenshot

This screenshot of a phart attack website with email address can fool users into believing that they have visited this website before. Notice how the address bar reveals that the user is not really on the Yahoo website:

![Pharting Screenshot](https://addons.cdn.mozilla.net/user-media/previews/full/230/230165.png?modified=1577786418)

# Anti-Pharting Tools

Most anti-pharting tools rely on detecting email addresses embedded in links and using heuristics to determine whether the link is a pharting attempt or a legitimate link.

Some company administrators may lock down external links and prevent users from navigating to them.

People can detect pharting attacks on their own by exercising caution and checking the URL of the website to see if it legitimate.

# Comparison with Spear Phishing

Pharting and Spear Phishing share the common theme of gaining trust through the parading of shared secrets.

Spear Phishing has a much higher chance of fooling people because it involves personal details that the person would not believe a regular criminal would be able to obtain.

However the fact that Spear Phishing requires personal details to work means it can only target a much smaller audience that the criminal already knows.

Pharting only uses the person's email address, which is already known, therefore there is no restriction on who it can target. However pharting is not as sophisticated, therefore it will have a lower success rate than spear phishing.