In its days, MSN allowed users to purchase content (winks, emoticons…) through third party sites 
(Kiwee, …) from the client itself in various places.

![image](https://user-images.githubusercontent.com/48886723/218307364-deaa30bd-1fbe-46f1-9548-32042fbcc98a.png)

# Implementation of winks install (WLM 2009)

## MsgrConfig.xml file
Theses purchase menus are configured in the msgrconfig xml file

    . . .
    <LocalizedConfig>
        <DynamicContent>
            <mixed>
                <winks2>
                    <providersiteid>60971</providersiteid>
                    <providerurl>http://127.0.0.1:8080/winks/index.html</providerurl>
                    <slots>
                        <URL id="1">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                        <URL id="2">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                        <URL id="3">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                        <URL id="4">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                        <URL id="5">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                        <URL id="6">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                        <URL id="7">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                        <URL id="8">http://127.0.0.1:8080/winks/menuitem.xml</URL>
                    </slots>
                </winks2>
            </mixed>
        </DynamicContent>
    </LocalizedConfig>
    . . .

The hostname of the content provider must be in the TrustedDomains section of the file or the 
content won’t install.

    <TrustedDomains>
        <domain name="127.0.0.1" />
    </TrustedDomains>

## MenuItem
Each « Featured Wink » has its own menuitem.xml :

    <?xml version="1.0" encoding="UTF-8"?>
    <msnmenuitem version="1.0">
        <thumburl>http://127.0.0.1:8080/winks/thumbnail.png</thumburl>
        <displaytext>Super ugly wink</displaytext>
        <clickurl>http://127.0.0.1:8080/winks/index.html</clickurl>
        <clicktrackurl>http://127.0.0.1:8080/winks/index.html</clicktrackurl>
        <siteid>60971</siteid>
    </msnmenuitem>

Note that the site id is identical from the providersiteid from the winks2 section in msgrconfig
When you click on one of those purchased buttons, a sha1auth request is sent to ask for a redirect to 
the clickurl

## winks/index.html
The installation of MSN Content is achieved by calling a COM object (**MessengerContentInstaller**),
From my testing it’s only available in the context of a web page opened from MSN

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
    <html>
    
    <head>
        <title>Super Content Installer 3000</title>
        <meta charset="UTF-8">
    </head>
    
    <body>
        <object id="MessengerContentInstaller" height="0" width="0" classid="clsid:F06608C7-1874-4EEA-B3B2-DF99EBB144B8"
            codetype="application/x-oleobject" VIEWASTEXT> </object>
        <h1>Super Content Installer 3000</h1>
        <button onclick="InstallContent('http\:\/\/127.0.0.1:8080\/winks\/wink.mco')">INSTALL< /button>
                <script language="jscript">
                    function InstallContent(strURL) {
                        MessengerContentInstaller.InstallContent(strURL);
                    }
                </script>
    </body>
    
    </html>

The **MessengerContentInstaller** COM is referenced through the Object element. It has a method
InstallContent that takes as parameter a string url pointing to a .mco file (i only tested with .mcos
but maybe other file formats are supported)

![image](https://user-images.githubusercontent.com/48886723/218307476-d161c106-0a6d-404e-980b-944be55b1cad.png)

When we click on the INSTALL button, if everything goes well with the .mco file, the wink is now 
present in the available winks of the user.

![image](https://user-images.githubusercontent.com/48886723/218307483-e4d1554b-dc72-471a-9db1-93f31b40845d.png)

## Sources

The main source for this has been this patent from Microsoft:
https://patents.google.com/patent/US8341531B2/en
It contains detailed implementation of the content installing feature & menu items format.
It also describes the .xml descriptors of MCO files for Dynamic Display Pictures, Themes, Backgrounds 
& emoticons.
With some tinkering, it would be possible to make our own packs, or DDPs :D
We should definitely consider Microsoft patents has a possible source of information when 
researching a topic
