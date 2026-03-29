MSN Alerts and later Windows Live Alerts was a service that allowed you to subscribe to notifications and get alerts. [see Wikipedia](https://en.wikipedia.org/wiki/Windows_Live_Alerts)

MSN & WLM were compatible with those alerts and showed them as toast notifications.

## Alerts we know about

There are multiple type of notifications the various MSN clients can display that we know about: 
- MSN Alerts
- Calendar Alerts
- MSN Mobile

They look like this: 

```xml
<NOTIFICATION ver="2" id="1342902633" siteid="199999999" siteurl="http://alerts.msn.com">\r\n
  <TO pid="0x0006BFFD:0x8582C0FB" name="example@passport.com"/>\r\n
  <MSG pri="1" id="1342902633">\r\n
    <SUBSCR url="http://g.msn.com/3ALMSNTRACKING/199999999ToastChange?http://alerts.msn.com/Alerts/MyAlerts.aspx?strela=1"/>\r\n
    <ACTION url="http://g.msn.com/3ALMSNTRACKING/199999999ToastAction?http://alerts.msn.com/Alerts/MyAlerts.aspx?strela=1"/>\r\n
    <BODY lang="3076" icon="">\r\n
      <TEXT>utf8-encoded text</TEXT></BODY></MSG>\r\n
</NOTIFICATION>\r\n
```
Source: _http://www.hypothetic.org/docs/msn/client/notification.php_

But there is one more:

# Branded Alerts

The most recent clients are able to display rich alerts containing multiple images, texts and links.
They use an extension of the Notification payload that was yet to be documented i believe. If it was already, well i've just lost a weekend xD 

This is what those notifications look like: 
```xml
<NOTIFICATION ver="2" id="1" siteid="45705" siteurl="http://contacts.msn.com">
  <TO pid="0x2fb7c1d181e228ab:0x925ac3a5d54528af" name="aeonshl@shlasouf.local">
    <VIA agent="messenger" />
  </TO>
  <MSG id="1" siteurl="http://127.0.0.1:8080/ads">
    <SUBSCR url="http://contacts.msn.com/s.htm" />
    <ACTION url="http://contacts.msn.com/a.htm" />
    <WINDOW minimizeByDefault="false" />
    <BODY icon="blahblahblah">
      <TEXT>DEVELOPERS</TEXT>
<TEXTXML>
  <TP ID="104" >
     <E1 B="CFff03ff"></E1>
     <I1 I="http://127.0.0.1:8080/ads/alert-background.png" ></I1>
     <L1 L="http://127.0.0.1:8080/tachyon" F="FFFFFFFF"></L1>
     <I2 I="http://127.0.0.1:8080/ads/spongebob-icon.png" ></I2>
     <I3 I="http://127.0.0.1:8080/ads/spongebob-icon.png" ></I3>
     <T1 T="DEVELOPPERS DEVELOPPERS DEVELOPPERS" F="CFff03ff"></T1>
  </TP>
</TEXTXML>
    </BODY>
  </MSG>
</NOTIFICATION>
```
Which will look like this:

<img width="251" height="182" alt="image" src="https://github.com/user-attachments/assets/56e8cbbb-135d-4ebf-9e78-46daaa5d296d" />

## TEXTXML node
The TextXML node contains a single child node: **TP** with an **ID** attribute which can only be a number between **101** and **109**.

This is due to the fact that the code tries to instantiate a DirectUI container by concatenating **ID** with the string `idTemplate`.
The Alert UI containers are contained in a resource (952) in **msgsres.dll**. Those resources are in a binary format called **UIB** or [Microsoft Iris](https://github.com/ZuneDev/MicrosoftIris/tree/master/UIX/Microsoft/Iris). It's a bit weird because we know WLM uses the DirectUI library, but the file are not encoded in the DUID format. The **UIB** format used here (v5) is an older version than the one used in the Zune.

This UIB resource file contains the 9 layouts that we can use in our notifications.

## idTemplate Layouts
*This section has been AI generated*

### idTemplate101 (389 bytes)
**Unique strings:** layout, background, E1, I1, L1, Padding, layoutpos, I2, padding, I3, Layout, T1, YScrollable, Active

A scrollable panel with background image, padded inner content, and layout management.

```xml
<UI Name="idTemplate101">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Image   Name="I1" />
    <Layout  Name="L1" />
    <Inset   Name="I2" />
    <Inset   Name="I3" />
    <Text    Name="T1" />
  </Locals>
  <Content>
    <Panel Layout="[Layout]" Padding="[Padding]">
      <Children>
        <Graphic Name="I1" Content="[background]"
                 LayoutPos="[layoutpos]" />
        <Panel Name="E1" Padding="[padding]" Layout="[L1]">
          <Children>
            <Scroller Name="T1"
                      YScrollable="[YScrollable]"
                      Active="[Active]" />
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate102 (576 bytes)
**Unique strings:** E2, T2, content, foreground, L2, I4, Blendmode

A content panel with foreground color, blending mode, and additional layout layer.

```xml
<UI Name="idTemplate102">
  <Properties>
    <content    Type="Object" />
    <foreground Type="Color"  />
  </Properties>
  <Locals>
    <Element Name="E2" />
    <Text    Name="T2" />
    <Layout  Name="L2" />
    <Inset   Name="I4" />
  </Locals>
  <Content>
    <Panel Layout="[L2]" Padding="[I4]">
      <Children>
        <Panel Name="E2" Blendmode="[Blendmode]">
          <Children>
            <Text Name="T2" Content="[content]"
                  Color="[foreground]"
                  Background="[background]" />
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate103 (620 bytes)
**Unique strings:** T3

Largest non-109 template. Combines elements from templates 101 and 102 — a full scrollable 
content panel with background, foreground, blend mode, and additional text element.

```xml
<UI Name="idTemplate103">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
    <content    Type="Object"      />
    <foreground Type="Color"       />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Element Name="E2" />
    <Text    Name="T1" />
    <Text    Name="T2" />
    <Text    Name="T3" />
    <Layout  Name="L1" />
    <Layout  Name="L2" />
    <Inset   Name="I1" />
    <Inset   Name="I2" />
    <Inset   Name="I3" />
    <Inset   Name="I4" />
  </Locals>
  <Content>
    <Panel Layout="[layout]" Padding="[Padding]">
      <Children>
        <Graphic Content="[background]" LayoutPos="[layoutpos]" />
        <Panel Name="E1" Padding="[padding]" Layout="[L1]">
          <Children>
            <Panel Name="E2" Layout="[L2]" Blendmode="[Blendmode]">
              <Children>
                <Text Name="T1" Content="[content]" Color="[foreground]" />
                <Text Name="T2" />
                <Text Name="T3" />
              </Children>
            </Panel>
            <Scroller YScrollable="[YScrollable]" Active="[Active]" />
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate104 (330 bytes)
Compact template. No unique strings — reuses layout/background/content from shared pool.

```xml
<UI Name="idTemplate104">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
    <content    Type="Object"      />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Layout  Name="L1" />
    <Inset   Name="I1" />
  </Locals>
  <Content>
    <Panel Layout="[layout]" Padding="[Padding]">
      <Children>
        <Graphic Content="[background]" LayoutPos="[layoutpos]" />
        <Panel Name="E1" Padding="[padding]" Layout="[L1]">
          <Children>
            <Text Content="[content]" />
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate105 (517 bytes)
Mid-size template with foreground and scrolling.

```xml
<UI Name="idTemplate105">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
    <content    Type="Object"      />
    <foreground Type="Color"       />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Element Name="E2" />
    <Text    Name="T1" />
    <Layout  Name="L1" />
    <Layout  Name="L2" />
    <Inset   Name="I1" />
    <Inset   Name="I2" />
  </Locals>
  <Content>
    <Panel Layout="[layout]" Padding="[Padding]">
      <Children>
        <Graphic Content="[background]" LayoutPos="[layoutpos]" />
        <Panel Name="E1" Layout="[L1]" Padding="[padding]">
          <Children>
            <Panel Name="E2" Layout="[L2]" Blendmode="[Blendmode]">
              <Children>
                <Text Name="T1" Content="[content]" Color="[foreground]" />
              </Children>
            </Panel>
            <Scroller YScrollable="[YScrollable]" Active="[Active]" />
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate106 (561 bytes)
Rich panel — like 105 but with additional text elements.

```xml
<UI Name="idTemplate106">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
    <content    Type="Object"      />
    <foreground Type="Color"       />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Element Name="E2" />
    <Text    Name="T1" />
    <Text    Name="T2" />
    <Layout  Name="L1" />
    <Layout  Name="L2" />
    <Inset   Name="I1" />
    <Inset   Name="I2" />
    <Inset   Name="I3" />
  </Locals>
  <Content>
    <Panel Layout="[layout]" Padding="[Padding]">
      <Children>
        <Graphic Content="[background]" LayoutPos="[layoutpos]" />
        <Panel Name="E1" Padding="[padding]" Layout="[L1]">
          <Children>
            <Panel Name="E2" Layout="[L2]" Blendmode="[Blendmode]">
              <Children>
                <Text Name="T1" Content="[content]" Color="[foreground]" />
                <Text Name="T2" />
              </Children>
            </Panel>
            <Scroller YScrollable="[YScrollable]" Active="[Active]" />
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate107 (294 bytes)
Smallest template — minimal panel with just background and layout, no text or scroll.

```xml
<UI Name="idTemplate107">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Layout  Name="L1" />
    <Inset   Name="I1" />
  </Locals>
  <Content>
    <Panel Layout="[layout]" Padding="[Padding]">
      <Children>
        <Graphic Content="[background]" LayoutPos="[layoutpos]" />
        <Panel Name="E1" Padding="[padding]" Layout="[L1]" />
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate108 (481 bytes)
Medium-complexity panel with content and blending.

```xml
<UI Name="idTemplate108">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
    <content    Type="Object"      />
    <foreground Type="Color"       />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Element Name="E2" />
    <Text    Name="T1" />
    <Layout  Name="L1" />
    <Inset   Name="I1" />
    <Inset   Name="I2" />
    <Inset   Name="I3" />
  </Locals>
  <Content>
    <Panel Layout="[layout]" Padding="[Padding]">
      <Children>
        <Graphic Content="[background]" LayoutPos="[layoutpos]" />
        <Panel Name="E1" Padding="[padding]" Layout="[L1]">
          <Children>
            <Text Name="T1" Content="[content]" Color="[foreground]" />
            <Panel Name="E2" Blendmode="[Blendmode]" />
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

---

### idTemplate109
Largest template — full composite with all elements, scrolling, and multiple text blocks.

```xml
<UI Name="idTemplate109">
  <Properties>
    <layout     Type="LayoutInput" />
    <background Type="Image"       />
    <content    Type="Object"      />
    <foreground Type="Color"       />
  </Properties>
  <Locals>
    <Element Name="E1" />
    <Element Name="E2" />
    <Text    Name="T1" />
    <Text    Name="T2" />
    <Text    Name="T3" />
    <Layout  Name="L1" />
    <Layout  Name="L2" />
    <Inset   Name="I1" />
    <Inset   Name="I2" />
    <Inset   Name="I3" />
    <Inset   Name="I4" />
  </Locals>
  <Content>
    <Panel Layout="[layout]" Padding="[Padding]">
      <Children>
        <Graphic Content="[background]" LayoutPos="[layoutpos]" />
        <Panel Name="E1" Padding="[padding]" Layout="[L1]">
          <Children>
            <Panel Name="E2" Layout="[L2]" Blendmode="[Blendmode]">
              <Children>
                <Text Name="T1" Content="[content]" Color="[foreground]" />
                <Text Name="T2" />
                <Text Name="T3" />
              </Children>
            </Panel>
            <Scroller YScrollable="[YScrollable]" Active="[Active]">
              <Children>
                <!-- Extensive nested content -->
                <!-- This template likely contains conditional layouts, -->
                <!-- data bindings, and multiple nested element groups -->
              </Children>
            </Scroller>
          </Children>
        </Panel>
      </Children>
    </Panel>
  </Content>
</UI>
```

## Notification XML nodes
Here are the Tags available to fill the layouts:

### Element - E
The E node represents a container.
It has two attributes:
| Attribute | Description        | Value    |
| --------- | ------------------ | -------- | 
|     F     |  Foreground Color  | AABBGGRR |
|     B     |  Background Color  | AABBGGRR |

### Image - I
The I node renders an image from an URL.
It has two attributes:
| Attribute | Description        | Value    |
| --------- | ------------------ | -------- | 
|     I     |  Image Source      | URL      |
|     L     |  Link              | URL*     |

\**note: This URL goes through a validation to see if it starts with http or https in WLM 14*

### Link - L
The L node renders a clickable text field.
It has four attributes:
| Attribute | Description        | Value    |
| --------- | ------------------ | -------- | 
|     T     |  Text              | String   |
|     L     |  Link              | URL      |
|     F     |  Foreground Color  | AABBGGRR |
|     B     |  Background Color  | AABBGGRR |

### Text - T
The T node renders a text field.
It has three attributes:
| Attribute | Description        | Value    |
| --------- | ------------------ | -------- | 
|     T     |  Text              | String   |
|     F     |  Foreground Color  | AABBGGRR |
|     B     |  Background Color  | AABBGGRR |


## Remarks

- ACTION & SUBSCR are still used with the Branded Alerts, both in the buttons below the alert and in the Alert list.
- TEXTXML and it's content can be escaped (like the AdressBook payloads)

### klfjdklfj icon attribute
- If the icon attribute is missing, no images will be downloaded. This is a bug of the client i believe. You can put an empty string or any value and then they'll render (yup, i totally lost hours because of that :))))) )
- If the icon attribute ends with _32x32.png, the client will replace that with _48x32.png
- If the icon attribute is not an url, it will concatenate the domain from the siteurl/icon. Only the domain, not the path parameters :DDDDD
 * For example: if you have a siteid: `http://pingu/nootnoot` and an icon `icon.png`, it will try to load `http://pingu/icon.png`
- If the icon attribute is more than 48x48px, it will get replaced by a bell icon




