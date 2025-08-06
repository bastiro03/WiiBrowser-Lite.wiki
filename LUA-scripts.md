NOTE: this is fairly technical stuff, if you don't know/don't care about (c/c++/html) programming you can ignore all of this.

About LUA scripts
-----------------

Quoting lua's project site:

> Lua is a powerful, fast, lightweight, embeddable scripting language.

WiiBrowser has the ability to change the way a web page is displayed by the means of [LUA scripts](https://web.archive.org/web/20180911165832/http://www.lua.org/about.html) that modify its html source.

What \*\*\*\* are you talking about?
------------------------------------

WiiBrowser is far from an optimal rendering of web content and one of the most significant missing features is the support to Javascript. Many times Javascript is needed for a web site to work properly (e.g. coolrom.com, box.com) but LUA scripts can be a workaround for this.

Look at a rom download page from [coolrom.com](javascript:void(window.open('https://web.archive.org/web/20180911165832/http://www.coolrom.com/dlpop.php?id=8268',%20'filedownload',%20'height=560,width=700,status=no,scrollbars=no,toolbar=no,menubar=no,location=no,resizable=no'));): the link to the download is created by a Javascript function ("innerHTML"):

> `document.getElementById("dl").innerHTML='<font size="3">Please click below to download...<form method="POST" action="http://dl.coolrom.com/dl/8268/kY- LR7NosxBZbli78I4JkQ/1374009612/">...</form>';`

Since WiiBrowser currently cannot execute Javascript the <form> will not be displayed and you won't be able to download anything. That's when all the lua magic happens.

The magic
---------

To resolve this, and happily download roms, you can put in the app **"/scripts/"** directory a lua script called **"main.lua"**, it will be executed before the page is parsed.  
This means you can feed WiiBrowser with a 'corrected' html, i.e. you can replace the above string with something like this:

> `<form method="POST" action="http://dl.coolrom.com/dl/8268/kY-LR7NosxBZbli78I4JkQ/1374009612/">...</form>`

This is done in 13 lines of code as follows:

```lua
function coolrom(url, html)

    \-- check if we are at coolrom.com --
    if string.find(url, "http://coolrom.com/dlpop.php") ~= nil then
		substr\_b, nul \= string.find(html, "<font size=\\"3\\"\>")
		
        if substr\_b \== nil then
            return
	end

        -- find the end of the string and extract it --
        nul, substr\_e \= string.find(html, "</form>")
        span \= string.sub(html, substr\_b, substr\_e)

        -- insert the substring at the right place --
        nul, pos \= string.find(html, "id=\\"dl\\"\>")
        result \= string.insert(html, span, pos+1)
    end
	
    return result
end

function main(url, html)
	return coolrom(url, html)
end
```

If this sounds interesting but the explanation didn't explain anything or if you developed lua scripts for some site and you'd like to share them, please contact [me](https://web.archive.org/web/20180911165832/mailto:wiibrowser@altervista.org).