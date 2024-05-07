# Intro

The _/ppsercure/sha1auth.srf_ endpoint is called by WLM to make sure the url you want to access is authorized by Microsoft.

It takes as body an encoded string with multiple fields like token=blablablabla&ru=http://redirect-url&etc...

If it's authorized, the server is gonna answer with a Location header and a 302 Found status code, this will cause a redirection to the desired URL.

# GUI & URLs

WLM's GUI has a lot of button that open up web page. For example: to manage your Circles, to change your profile and such.

Those URLs come from the **MsgrConfig.xml** config file and they have two properties, the **URLs** themselves and a **site-id**: 

![image](https://github.com/aeoncl/Tachyon/assets/48886723/422ad154-932e-40cd-b8e6-50b590578fe4)

```xml
<!-- MsgrConfig.xml  -->
<CirclesWeb 
    General="http://127.0.0.1:8080/circle/cid-$CIRCLECID$/" General-SiteId="73625" 
    Files="http://127.0.0.1:8080/circle/cid-$CIRCLECID$/files" Files-SiteId="250206" 
    Photos="http://127.0.0.1:8080/circle/cid-$CIRCLECID$/photos" 
    Photos-SiteId="250206" Disc="http://127.0.0.1:8080/circle/cid-$CIRCLECID$/discussions" 
    Disc-SiteId="73625" Management="http://127.0.0.1:8080/circle/cid-$CIRCLECID$/options" 
    Management-SiteId="73625" 
    Membership="http://127.0.0.1:8080/circle/cid-$CIRCLECID$/membership" 
    Membership-SiteId="73625" 
    Leave="http://127.0.0.1:8080/circle/cid-$CIRCLECID$/leavegroup" Leave-SiteId="73625" />
```

When you click in the GUI, before letting you access that URL, it will force you to go through the _/ppsercure/sha1auth.srf_ endpoint. 

Since the urls are not really patched, but the syscalls that make http request on behalf of WLM are detoured. When WLM opens an URL externally through Internet Explorer, it's using the default **passportsha1auth** from **ppcrlconfig.dll**. (**login.live.com**)

So that makes all the secured URLs from the GUI dead links basically. which is sad :( press F

# Anatomy of the passportsha1auth URL

The **passportsha1auth** URL is constructed in the following way and it's fully handled in the **msidcrl40.dll**: 

 1. When a passport first log-ins through WLM, if we ticked the checkbox to remember the profile, the sha1 domain and port will be stored in the passport user's **extendedProperties**: 

**HKEY_CURRENT_USER\Software\Microsoft\IdentityCRL\UserExtendedProperties\email_addr**

![image](https://github.com/aeoncl/Tachyon/assets/48886723/d1895ca1-facc-4de6-80a9-9e16398a6262)

  if not, the URL is just fetched from the **ppcrlconfig.dll**

