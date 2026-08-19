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