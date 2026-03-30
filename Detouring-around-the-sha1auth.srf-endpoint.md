# Intro

The _/ppsercure/sha1auth.srf_ endpoint is called by WLM to make sure the url you want to access is authorized by Microsoft.

It takes as body an encoded string with multiple fields like token=blablablabla&ru=http://redirect-url&etc...

If it's authorized, the server is gonna answer with a Location header and a 302 Found status code, this will cause a redirection to the desired URL.

All of these explorations have been done through the [Tachyon-Detours reposistory](https://github.com/aeoncl/Tachyon-Detours)

# Pre-requisites

The documentation about **msicrl40.dll** and the loading of **ppcrlconfig.dll** can be useful: [see here](https://github.com/aeoncl/Tachyon/wiki/WLM-2009-(14.0)-Login-SSO-URL-retrieving-flow)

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

Since the URLs are not really patched but the syscalls that make http requests on behalf of WLM are detoured, when WLM opens an URL externally through Internet Explorer, it's using the default **passportsha1auth** from **ppcrlconfig.dll**. (**login.live.com**)

So that makes all the secured URLs from the GUI dead links basically. which is sad :( press F

# Anatomy of the passportsha1auth URL

The **passportsha1auth** URL is constructed in the following way and it's fully handled in the **msidcrl40.dll**: 

 1. When a passport first log-ins through WLM, if we ticked the checkbox to remember the profile, the sha1 domain and port will be stored in the passport user's **extendedProperties**: 

**HKEY_CURRENT_USER\Software\Microsoft\IdentityCRL\UserExtendedProperties\email_addr**

![image](https://github.com/aeoncl/Tachyon/assets/48886723/d1895ca1-facc-4de6-80a9-9e16398a6262)

  if not, the URL is just fetched from the **ppcrlconfig.dll**

 2. When you click on a GUI element that opens a link like that, msnmsgr.exe calls the method **GetWebAuthUrlEx** from msidcrl40.dll. This method will construct the URL and the body of _/ppsercure/sha1auth.srf_ 

 3. We can see the whole inner workings of this function in the IDCRL logs:

```logs
//msotracelight logs.txt

+IDCRL::GetWebAuthUrlEx(hExternalIdentity=0x2f180b8, dwFlags=0x0, szTargetServiceUrl=(null), szServicePolicy='?id=73625',szAdditionalPostParams=id=73625&ru=http%3A%2F%2F127.0.0.1%3A8080%2Fcircle%2Fcid-0009000000000001%2F&js=yes)@ppcrl.cpp_897

GetIdentityFromExternalHandle mapped external identity 0x2f180b8 to 0x2f180b8.@identitystore.cpp_289
ResetExtendedError@singleidentity.cpp_3832

   +CSingleIdentity::GetOneTimeCredential(dwFlags=0x0, wcszTarget=(null), wcszPolicy=?id=73625, wcszAdditionalParams=id=73625&ru=http%3A%2F%2F127.0.0.1%3A8080%2Fcircle%2Fcid-0009000000000001%2F&js=yes)@singleidentity.cpp_2249

       +CSingleIdentity::GetServiceToken(ServiceURI='http://Passport.NET/tb')@singleidentity.cpp_1593
       -CSingleIdentity::GetServiceToken=0x0

  //Trying to get the SSL port for this service through an old Passport/OneBox registry key.

       +GetOneBoxSSLPort(wstrHost=login.live.com)@clientconfig.cpp_3989
           Could not open passport registry key. 0x80070002@clientconfig.cpp_4008
       -GetOneBoxSSLPort=0x0

  //Replacing domain from ppcrlconfig to domain from user ExtendedProperties

       Changed Host Name from login.live.com to: 127.0.0.1:8080.@singleidentity.cpp_2571
       Final Web Auth URL is: https://127.0.0.1:8080/ppsecure/SHA1Auth.srf.@singleidentity.cpp_2604
       One Time Credential: token=[redacted]&ru=[redacted]

   -CSingleIdentity::GetOneTimeCredential=0x0

    Web Auth URL: https://127.0.0.1:8080/ppsecure/sha1auth.srf?lc=2060@ppcrl.cpp_995
    Web Auth post data: token=[redacted]&ru=[redacted]

    CExternalMemoryManager: Allocated 3264 bytes at 0x7ab44e8.@memorymanager.cpp_57
    CExternalMemoryManager: Allocated 106 bytes at 0x2f19a48.@memorymanager.cpp_57

-IDCRL::GetWebAuthUrlEx=0x0
```

# How to override this URL

We have multiple options to achieve this: 

## Option 1: Serving our own config

The easiest way to achieve this is to serve our own ppcrlconfig.bin with the correct **passportsha1auth** and bypass it's security checks.
This can be done with a [static patch](https://github.com/aeoncl/Tachyon/wiki/WLM-2009-(14.0)-Login-SSO-URL-retrieving-flow) or via Detouring.

The two things we need to detour are: 

- WinVerifyTrustEx, for the signature checks
- RegQueryValueExW, for patching the ppcrlconfig.bin URL stored in **HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\IdentityCRL\Environment\Production**

```c++

long WINAPI hook_WinVerifyTrustEx(HWND hwnd, GUID* pgActionID, WINTRUST_DATA* pWinTrustData) {

    LOGGER->Log(L"WinVerifyTrustEx - pcwszFilePath: %s", pWinTrustData->pFile->pcwszFilePath);

    if (wcsstr(pWinTrustData->pFile->pcwszFilePath, L"ppcrlconfig.dll") != nullptr || wcsstr(pWinTrustData->pFile->pcwszFilePath, L"msnmsgr.exe") != nullptr) {
        LOGGER->Log("WinVerifyTrustEx - Bypass");
        return ERROR_SUCCESS;
    }

    return og_WinVerifyTrustEx(hwnd, pgActionID, pWinTrustData);
};

LSTATUS WINAPI hook_RegQueryValueExW(HKEY hkey, LPCWSTR lpValueName, LPDWORD lpReserved, LPDWORD lpType, LPBYTE lpData, LPDWORD lpcbData)
{
  LSTATUS result = og_RegQueryValueExW(hkey, lpValueName, lpReserved, lpType, lpData, lpcbData);

    if (wcscmp(lpValueName, L"RemoteFile") == 0) {
      if (lpData == nullptr && lpcbData != nullptr) {
        //Return the length of data;
        *lpcbData = ((wcslen(L"http://127.0.0.1:8080/PPCRLconfig.srf") + 1) * sizeof(wchar_t)) + 20;
        LOGGER->Log("Override reg string length: %d", *lpcbData);
        return ERROR_SUCCESS;
       }
       else if (lpData != nullptr && lpcbData != nullptr) {
         //return data;
         wcscpy_s((wchar_t*)lpData, *lpcbData, L"http://127.0.0.1:8080/PPCRLconfig.srf");
         *lpcbData = ((wcslen(L"http://127.0.0.1:8080/PPCRLconfig.srf") + 1) * sizeof(wchar_t));
         LOGGER->Log(L"Override reg string data: %s", (wchar_t*)lpData);
         return ERROR_SUCCESS;
      }
    }

    return result;
}
```

Patch your ppcrlconfig.bin

![image](https://github.com/aeoncl/Tachyon/assets/48886723/ca2e5b27-c6c0-49c1-9f7a-ada945229d4b)
At the end of the strings you patch, finish with 0d0a and by 20s until the XML closing tag

Note: **With this approach, all users will need to cleanup their %AppData%\Microsoft\IdentityCRL\Production and %ProgramData%\Microsoft\IdentityCRL\production folders.**

## Option 2: Detouring GetWebAuthUrlEx from msidcrl40.dll (The best imo)

If we override this function, we can create our own sha1 URL.

There are some drawbacks here, if we create an output string that points outside of msidcrl40's memory range, we get a beautiful crash. 

We are limited by the size of the default URL that's in **ppcrlconfig.dll**, created by the original call to **GetWebAuthUrlEx**

Default url: _https://login.live.com/ppsecure/sha1auth.srf?lc=2060_

```c++
HRESULT __stdcall hook_GetWebAuthUrlEx(VOID* hExternalIdentity, IDCRL_WEBAUTHOPTION dwFlags, LPCWSTR szTargetServiceUrl, LPCWSTR wszServicePolicy, LPCWSTR wszAdditionalPostParams, LPCWSTR* pszSHA1UrlOut, LPCWSTR* pszSHA1PostDataOut)
{
	LOGGER->Log(L"GetWebAuthUrlEx: szTargetServiceUrl: %s wszServicePolicy: %s wszAdditionalPostParams: %s", szTargetServiceUrl, wszServicePolicy, wszAdditionalPostParams);
	HRESULT result = og_GetWebAuthUrlEx(hExternalIdentity, dwFlags, szTargetServiceUrl, wszServicePolicy, wszAdditionalPostParams, pszSHA1UrlOut, pszSHA1PostDataOut);
	if (result != 0) {
		return result;
	}

	std::wstring proxyUrlFilled(*pszSHA1UrlOut);
	size_t startPathIndex = proxyUrlFilled.find('/', 8);

	std::wstring newUrl(L"http://");
	newUrl.append(L"127.0.0.1");
	newUrl.append(L":");
	newUrl.append(L"8080");

	if (startPathIndex > 0) {
		newUrl.append(proxyUrlFilled.substr(startPathIndex, -1));
	}

	wcscpy((wchar_t*)*pszSHA1UrlOut, newUrl.c_str());

	LOGGER->Log(L"GetWebAuthUrlEx: url: %s postData: %s", *pszSHA1UrlOut, *pszSHA1PostDataOut);
	return ERROR_SUCCESS;
}

```

The advantages of this approach is that you have no client side modifications to do other than updating your detouring dll.

## Option 3: Detour the registry calls to the ExtendedProperties

This will only work if the ExtendedProperties for this Passport User exist in the registry (or if we detour the various registry functions to pretend it exists)

HKEY_CURRENT_USER\Software\Microsoft\IdentityCRL\UserExtendedProperties\emailaddr\ppstshost

This gets rid of the length drawback of the last method, but introduces new problems. You cannot override the url scheme this way (http/https) so a mix of both approaches would be possible for that.








