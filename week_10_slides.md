## week 10 infosec

## install... 

* https://www.torproject.org/

* orbot & orfox for android

* https://www.mailvelope.com/en

## pervasive surveillance

is it a problem and if so, why?

## 

* accountability
* proportionality
* doesn't work for stated purpose
* vulnerable to hacking
* chilling effect / conformity

## ms. robot

[ms robot vid] https://www.youtube.com/watch?v=En8MlBKxojw



## what do we know?

![snowden](http://news.bbcimg.co.uk/media/images/68070000/jpg/_68070698_68070697.jpg)

* https://www.eff.org/nsa-spying/nsadocs

## prism

internet firms & social media 

* https://www.aclu.org/files/natsec/nsa/20130816/PRISM%20Overview%20Powerpoint%20Slides.pdf
* Squeaky Dolphin http://www.bbc.co.uk/news/technology-25927844

## tempora

submarine cables; GCHQ

http://submarine-cable-map-2014.telegeography.com/

* https://www.aclu.org/files/natsec/nsa/20130816/UPSTREAM%20Powerpoint%20Slide.pdf
* http://www.thewire.com/national/2013/06/uk-tempora-program/66490/
* http://cryptome.org/2013-info/06/gchq-bude/gchq-bude.htm
* mastering the internet http://www.theguardian.com/uk/2013/jun/21/gchq-cables-secret-world-communications-nsa


## real time keyword targetting

* XKeyscore https://www.aclu.org/files/natsec/nsa/20130816/NSA%20XKeyscore%20Powerpoint.pdf

## muscular

the cloud

http://www.internetexchangemap.com/

* http://www.zdnet.com/meet-muscular-nsa-accused-of-tapping-links-between-yahoo-google-datacenters-7000022624/
* http://cdn-static.zdnet.com/i/r/story/70/00/022624/google-cloud-exploitation1383148810-620x466.jpg?hash=MGZ1MGLmMG&upscale=1



## ip act

what do you know about it?

How the UK passed the most invasive surveillance law in democratic history https://theconversation.com/how-the-uk-passed-the-most-invasive-surveillance-law-in-democratic-history-69247

## in a nutshell...

* everyone's browsing history
* also telecomms data
* Bulk Personal Datasets
* hacking, called "equipment interference" (possibly mass hacking)
* thematic warrants
* forcing companies to decrypt user data

http://www.theverge.com/2016/11/23/13718768/uk-surveillance-laws-explained-investigatory-powers-bill

## 

![](http://www.thecanary.co/wp-content/uploads/2016/04/cyb39m6xaaagt6s.jpg)




## everything is being tracked

* lightbeam https://addons.mozilla.org/en-US/firefox/addon/lightbeam/

![](http://ad-exchange.fr/wp-content/uploads/2012/03/wsj-ecosystem100730.png)

## 

* browser fingerprinting:

* panopticlick https://panopticlick.eff.org/tracker

* smartphone apps that connect to user tracking and ad sites:

* http://arxiv.org/abs/1504.06093

*  Corporate surveillance, digital tracking, big data & privacy
How thousands of companies are profiling, categorizing, rating and affecting the lives of billions 
https://media.ccc.de/v/33c3-8414-corporate_surveillance_digital_tracking_big_data_privacy

## break

![](https://cdn.arstechnica.net/wp-content/uploads/2017/03/sysmonicon.jpg)

## threat modelling

* https://www.slideshare.net/evacide/threat-modeling-nihilists-v-vegans
* https://onlinejournalismblog.com/2014/07/17/three-examples-of-different-threat-models/
* https://onlinejournalismblog.com/2014/07/16/why-every-journalist-should-have-a-threat-model-with-cats/
* https://privacyforjournalists.org.au/threat-modeling-for-journalists

## paranoia

 Don’t get paranoid, if you can help it

“Power, not paranoia,” goes one CryptoParty catchphrase

“If you Google how to protect yourself online, it can be like looking up symptoms on WebMD—you’re going to get nightmare scenarios,” Williams says. Alternatively, attending a CryptoParty is like visiting a doctor who offers individualized advice—and tells you not to freak out.
https://qz.com/873922/easy-encryption-methods-how-to-improve-your-online-security-with-encryption-tips-from-a-cryptoparty/

## cryptoparty

* There is No Party Like a CryptoParty http://www.huffingtonpost.co.uk/eva-blumdumontet/cryptoparty-london-encryption-_b_1953705.html
* cryptofestival https://www.cryptoparty.in/london_cryptofestival http://www.youtube.com/watch?v=SOj1d1pUBoA
* https://www.cryptoparty.in/




## practical infosec

* there's no such thing as absolute security
* you want to be able to raise the cost of surveillance & tracking 
* "the aim isn't absolute security but sustainability"

## basics

* https everywhere
* anti-tracking: privacy badger
* xkcd password cartoon. also https://theintercept.com/2015/03/26/passphrases-can-memorize-attackers-cant-guess/
* encrypt disk & phones https://theintercept.com/2015/04/27/encrypting-laptop-like-mean/
* VPN (esp. public wifi)

## tor

"tor stinks!"

https://www.torproject.org/about/overview.html.en

https://www.youtube.com/watch?v=LAcGiLL4OZU

BUT... both college nd JANET restrict Tor. what about academic freedom!!?

##  

* download and install tor https://www.torproject.org/download/download.html.en
* as tor start, choose 'open settings > configure'
* answer 'yes' to 'does your isp block or censor?'
* on the next page choose 'obfs4'

##  

* go to http://www.whatsmyip.org/more-info-about-you/ and check your location
* from the onion icon (top left) check 'Tor circuit for this site' 
* choose 'new Tor Circuit for this Site'
* reload the wahtsmyip page
* check your new location and your new tor circuit

## onion: tor hidden services

* https://www.torproject.org/docs/hidden-services.html.en
* nothing is perfect! https://arstechnica.com/security/2015/07/new-attack-on-tor-can-deanonymize-hidden-services-with-surprising-accuracy/


## not all dark web is dark

e.g. sci-hub


* issue = paywall of publicly funded research
* background: http://blogs.lse.ac.uk/impactofsocialsciences/2016/09/26/the-current-system-of-knowledge-dissemination-isnt-working-and-sci-hub-is-merely-a-symptom-of-the-problem/, http://www.sciencealert.com/this-woman-has-illegally-uploaded-millions-of-journal-articles-in-an-attempt-to-open-up-science
* letter of solidarity http://custodians.online/
* tor hidden service scihub22266oqcxt.onion

## tor blocking

* https://turkeyblocks.org/2016/12/18/tor-blocked-in-turkey-vpn-ban/

## orbot & orfox

* orbot https://www.torproject.org/docs/android.html
* orfox https://play.google.com/store/apps/details?id=info.guardianproject.orfox
* why use orfox  http://download.cnet.com/guides/best-secure-android-browser/
* Want Tor to really work? ("the list of warnings about ways you can screw up your anonymity") https://www.torproject.org/download/download.html.en#Warning

## 

visit https://torguard.net/whats-my-ip.php  with and without orbot (+orfox)

## why signal?

* https://medium.freecodecamp.com/why-i-asked-my-friends-to-stop-using-whatsapp-and-telegram-e93346b3c1f0
* https://medium.com/@mshelton/signal-for-beginners-c6b44f76a1f0#.m9cyvldoz

## public key encryption

## 

With a symmetric key system, Alice first puts the secret message in a box, and locks the box using a padlock to which she has a key. She then sends the box to Bob through regular mail. When Bob receives the box, he uses an identical copy of Alice's key (which he has somehow obtained previously, maybe by a face-to-face meeting) to open the box, and reads the message. Bob can then use the same padlock to send his secret reply.

## 

![](http://cs110.wellesley.edu/reading/cryptography-files/terms.gif)

For thousands of years, this was the essential paradox of encryption: you had to have a secure way of communicating in order to have a secure way of communicating - a real-life chicken-and-egg problem


## 

In an asymmetric key system, Bob and Alice have separate padlocks. First, Alice asks Bob to send his open padlock to her through regular mail, keeping his key to himself. When Alice receives it she uses it to lock a box containing her message, and sends the locked box to Bob. Bob can then unlock the box with his key and read the message from Alice. To reply, Bob must similarly get Alice's open padlock to lock the box before sending it back to her.

## 

![](http://cs110.wellesley.edu/reading/cryptography-files/public.jpg)

## 

The critical advantage in an asymmetric key system is that Bob and Alice never need to send a copy of their keys to each other. This prevents a third party – perhaps, in this example, a corrupt postal worker who opens unlocked boxes – from copying a key while it is in transit, allowing the third party to spy on all future messages sent between Alice and Bob. So, in the public key scenario, Alice and Bob need not trust the postal service as much. 





## mailvelope

https://www.mailvelope.com/en/help

* install chrome extension or firefox add-on
* exercise: exchanging encrypted emails with a partner

## generate keys

note: if you have an existing pgp key you can import that instead of generating one

* click on mailvelope (padlock) icon
* go to options > generate key: fill in the form
* untick 'upload key to mailvelope servers'

## share your public key with your partner

* in options > display keys, click on the key you just generated
* export 
* copy all of the contents of the box in to an email
* paste that in an email to your partner

## import your partner's public key

* open the email from your partner: it should show a key icon
* click on the key to import

## send an encrypted message

* compose a message
* click on the 'notepad' icon that appears
* click on encrypt
* send the message

## read an encrypted message

* open the encrypted message from your partner
* an envelope with a padlock should appear over the message
* click on that icon
* enter your key password
* voila - the unencrypted message appears!

## handbooks & further reading


* The Twitter Activist Security Guidelines for safer resistance https://medium.com/@thegrugq/twitter-activist-security-7c806bae9cb0
* Surveillance Self-Defense Checklist https://medium.com/the-intercept/surveillance-self-defense-for-journalists-ce627e332db6
* Don’t panic! Download “A First Look at Digital Security” https://www.accessnow.org/a-first-look-at-digital-security/
* The Twitter Activist Security Guidelines for safer resistance https://medium.com/@thegrugq/twitter-activist-security-7c806bae9cb0

## 

* teen VOGUE(!) How to Keep Messages Secure http://www.teenvogue.com/story/how-to-keep-messages-secure
* journalist security guide - from the committee to protect journalists
http://cpj.org/reports/2012/04/information-security.php
* Information Security for Journalists - handbook from The Centre for Investigative Journalism
http://www.tcij.org/resources/handbooks/infosec

## 

* SaferJourno - open source guide from Internews
http://saferjourno.internews.org/
* Digital First Aid Kit  https://www.digitaldefenders.org/digitalfirstaid/  EFF, Global Voices, Hivos & the Digital Defenders Partnership, Front Line Defenders, Internews, Freedom House, Access etc
* Umbrella 'The all-in-one app for learning about, mitigating and staying up-to-date with the latest digital and physical security risks' https://play.google.com/store/apps/details?id=org.secfirst.umbrella



## gendering infosec

* https://genderingsurveillance.internetdemocracy.in/ surveillance->control <-> women's experiences, normativity
* https://gendersec.tacticaltech.org/wiki/index.php/Complete_manual feminist & trans activism
* https://hackblossom.org/cybersecurity/ A DIY Guide to Feminist Cybersecurity

## more advanced security

* virtual machines https://theintercept.com/2015/09/16/getting-hacked-doesnt-bad/
* TAILS https://tails.boum.org/
* Qubes https://www.qubes-os.org/
* Vault 7: CIA Hacking Tools Revealed https://wikileaks.org/ciav7p1/

## week 10 close

That really _is_ all folks. 

Please fill out the module evaluation before leaving. 

