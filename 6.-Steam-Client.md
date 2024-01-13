# Technical knowledge required before attempting this
### Special thanks to Xzandro, Naga, "DOT", gaaasstly and Sprockette

The main reason that this is not ideal is because it does require a paid additional app called [proxifier](https://www.proxifier.com/download/). 
While this app has a 31 day trial, afterwards you would have to pay. Do with that what you will. I will now explain to you what is needed exactly. Keep in mind, that Xandro/SWEX/SWOP are not affiliated with Proxifier in any shape or form.

## Steps
* Install the experimental release [SWEX 0.0.56](https://xzandro.fra1.cdn.digitaloceanspaces.com/swex/Summoners%20War%20Exporter-Setup-0.0.56-win.exe) and [proxifier](https://www.proxifier.com/download/)
  * You might have to start them as an Administrator
* In Proxifier you now need to configure it to proxy Summoners War requests to SWEX, luckily this is quite easily done via the prebuilt profile provided by @Naga
  * Proxifier -> File -> Import Profile -> [Select this profile](https://xzandro.fra1.cdn.digitaloceanspaces.com/swex/SWEXSteam.ppx)
  * This profile will work automatically if your SWEX is running on the default 8080 port
* Install SWEX's root certificate to your windows root certificate store
  * [This link](https://asu.my.salesforce-sites.com/kb/articles/FAQ/How-Do-I-Add-Certificates-to-the-Trusted-Root-Certification-Authorities-Store-for-a-Local-Computer) pretty much sums it up
  * You might be able to skip to step 7 when you just hit the Windows key and start searching for certificate and then go to "Manage User Certificates"
* After you installed the cert you are pretty much ready do go so leave Proxifier and SWEX running and start the Steam version of Summoners War.
* Most of these steps, you only need to do once. Your usual progress is: start Proxifier, start SWEX and done.

As you can see it is a bit elaborate, although most of these steps are one time only. Ideally, we do not need Proxifier at all, but the normal Windows Proxy does not forward Summoners War requests sadly and we did not find a free alternative to Proxifier that works.

Maybe it can be figured out how to replace Proxifier eventually or integrate something into SWEX directly. Until then, this should give you a way to get your stuff via Steam and without any Emulators.