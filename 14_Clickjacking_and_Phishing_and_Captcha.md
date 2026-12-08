\clearpage
# Clickjacking

## Attack:

- This is how attacker achieves victim to visit their url.
- These attacks fool the victim into clicking on an attacker supplied input.
- The idea is to steal the click from user, to load something controlled by the attacker.
- Eg. Download buttons. Some websites (with ads) have many downloads buttons visible. But not all of them are legitimate.
- Clicking on other buttons will lead to paid advertising sites or some stored XSS by the attacker.
- Examples:

    - Attacker can modify the HTML so that a payment of $5 might get sent out (in the form) as $500.
    - Attacker can draw a fake cursor, and user will assume that to be their cursor and click on something while their real cursor might click a malicious link.
    - Transparent elements can be displayed over the real download links and clicking on them will lead us to attacker controlled link.

## Defenses:

- Idea is to force the user to make sure they know what they are clicking on, and it was intended.
- Confirmation Pop ups: after a click give a popup which tells to which url they are going to. amd confirm if that was the intended action. But if too many confirmations, then users might get annoyed and click allow every time without reading the popup.
- UI randomization: Form submit buttons are placed at the bottom. But on each load, move it in the x direction.. so the submit button will be at the bottom but it can be anywhere along the line. This allows the page to look different at each load. But such random UI might have UX problems.
- Direct user's attention to click: Freeze rest of the screen besides the area near user's cursor. Makes user less likely to get fooled by fake cursor. Invalidate the click if it is outside of a relevant portion of the screen.

# Phishing

- Attacker tricks the victim to send personal information to the attacker.
- Here the inability of victim to distinguish between legitimate site and a fake site is exploited.
- Attackers set up fake website, mimicking the real one but the login etc. credentials go to the webserver controlled by the attacker.
- Attackers might get a valid certificate (So the lock https will be ok)
- Attackers might make a homograph of the url, get the malicious url, closely resembling the original one.
- Browser-in-Browser: attackers can simulate browser within the browser using JS. User does everything inside the attacker controlled browser.

# CAPTCHAs

## Using them

- Primarily a mechanism to disallow bots, or reduce the possibility of DoS attacks.
- CAPTCHAs should be those tasks, which a robot finds difficult to solve but a human will solve it easily. 
- Hence they were traditionally based on machine vision tasks. As computers took time to solve them, and captcha would have expired by then.

## Issues:

- There is a arms race, as solving algorithms get better and better, our defenses deteriorates.
- Now, captchas are getting difficult for humans too, because we need to fend off robots who are good at these tasks.
- To prevent that, recaptcha has an option of audio as captcha and human is required to transcribe it.
- But now ML is being applied on the audio too to transcribe it. (New attack vector) 
- Captcha solving services solve captcha for 10 cents. They employ real humans working in third world countries.