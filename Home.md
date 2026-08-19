# Installing WiiBrowser
### 1. Preparation
To use WiiBrowser, you need a modded Wii. Please follow [this guide](https://wii.hacks.guide/) if you haven't done so already.
### 2. Installation
Simply download the latest release [here](https://github.com/bastiro03/WiiBrowser-Lite/releases) and extract the files to the ‘apps’ folder on your SD/USB device. A new WiiBrowser entry will appear in the Homebrew Channel and you can launch the app through there.

# FAQ
1. How to import/export bookmarks with WiiBrowser?

To do this you have to export bookmarks as html from your browser and copy the resulting "bookmarks.html" file into the /apps/wiibrowser/appdata/ folder on your SD card.

2.  How can I see downloads progress?

Click on the arrowed button on the bottom app bar when in the start page, the Download Manager will show up.

# Settings
## Basic settings
| | |
| --- | --- |
| Homepage | The page that appears in the address bar when clicking on the "Homepage" button. |
| Download Folder | The default folder shown in the file browser when saving files. |
| Show Tooltips | Whether a small pop-up message with the destination URL should appear when you move the cursor over a link.|
| Show Thumbnails | Whether to show site previews in the Top Sites page. |
| Autoupdate | Whether the app should check for updates on startup. |
| Language | The language of the GUI. |
| Restore Session | Whether to keep browsing history and cookies between sessions. |
| Unzip Files | Whether WiiBrowser should automatically extract downloaded archive files for you. |
| Click Sound | Whether the WiiMote's speaker and/or vibration should be active. |
| User Agent | Change how WiiBrowser reports itself. Options include Firefox, Internet Explorer, and Android. |

## Advanced settings
| | |
| --- | --- |
| Render IFrames | Whether to render <iframe> tags.
| Execute LUA scripts | Activates the execution of Lua scripts. [Read this for more information](https://github.com/bastiro03/WiiBrowser-Lite/wiki/Lua). |
| Document.write | Whether to enable experimental javascript support. Highly untested, may lead to crashes. |
| Proxy | Proxy server to use when connecting: must be in the format "url:port" (e.g. "127.0.0.1:8580"). |
| Report bug | Obsolete form to submit bugs and suggestions to the old project site. Originally found [here](https://web.archive.org/web/20130804032901/http://wiibrowser.altervista.org/mainsite/tracker.php). |

# Default key assignment
## Controls
* IR: Move pointer
* A Button: Click
* B Button (Hold): Scroll
* D-Pad: Navigation
* (+) Button: Open app bar
* (-) Button: Close app bar
* 1 Button: Screenshot
* 2 Button: Restore default view
* Home Button: Exit app

## Shortcuts
* B & D-Pad Up: Refresh page
* B & D-Pad Down: Save page
* B & D-Pad Left: Homepage
* B & D-Pad Right: Enter URL
* B & (-): Back
* B & (+): Forward

# Lua
## NOTE: This text includes some technical details. If you don't know or care about programming, you can skip it. 

WiiBrowser doesn't do a good job of showing web content on your screen. It doesn't support JavaScript, which is a big problem. Sometimes, JavaScript is necessary for a website to work correctly. For example, it can be used on Coolrom.com or Box.com. However, Lua scripts can be a solution for this issue. Take a look at a ROM download page from [coolrom.com](http://coolrom.com/dlpop.php?id=8268). The link to the download is created by a JavaScript function ("innerHTML").

`document.getElementById("dl").innerHTML='<font size="3">Please click below to download...<form method="POST" action="http://dl.coolrom.com/dl/8268/kY-LR7NosxBZbli78I4JkQ/1374009612/">...</form>';
`

However, WiiBrowser cannot reliably execute JavaScript, so it will not be displayed and you won't be able to download anything. Lua can help with that. The secret to solving this issue and downloading ROMs is to add a special program called "main.lua" to the "/scripts/" directory in the app. This program will run before the page is parsed, which should help you resolve the issue. This means you can use a "corrected" version of HTML to feed WiiBrowser. For example, you can replace the above string with something like this: 
`<form method="POST" action="http://dl.coolrom.com/dl/8268/kY-LR7NosxBZbli78I4JkQ/1374009612/">...</form>`
This is done in 13 lines of code.
```lua
function coolrom(url, html)

    -- check if we are at coolrom.com --
    if string.find(url, "http://coolrom.com/dlpop.php") ~= nil then
		substr_b, nul = string.find(html, "<font size=\"3\">")
		
        if substr_b == nil then
            return
	end

        -- find the end of the string and extract it --
        nul, substr_e = string.find(html, "</form>")
        span = string.sub(html, substr_b, substr_e)

        -- insert the substring at the right place --
        nul, pos = string.find(html, "id=\"dl\">")
        result = string.insert(html, span, pos+1)
    end
	
    return result
end

function main(url, html)
	return coolrom(url, html)
end
```
If this sounds interesting but the explanation didn't explain anything, or if you have developed Lua scripts for a website and you'd like to share them, feel free to let us now.