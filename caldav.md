# Quirks

Yes, caldav has its own quirks. Who would have guessed? I'm going to write down the things that gave me troubles or weren't clear when I was reading up on it

## I'm a teapot

Nice error message. I'm not entirely sure as to *why* it appears or *what exactly* I'm doing wrong, I think it had something to do with how I constructed my request header. removing the header for `prefer: return-minimal` seems to fix it though.

## getctag

Stupid thing was hard to figure out. You need to define the `xmlns:cs="http://calendarserver.org/ns/"`. Otherwise it won't know what you are looking for. I *think* that the URL isn't really meant as a rule but rather defines what kind of standard is used in interpreting. calenderserver.org seems to be the Apple standard. Not defining it this way results in the server not knowing what getctag is.

Another funny thing about this is that the ctag in the reply can contain an URL. In my case I got the reply `<cs:getctag>http://sabre.io/ns/sync/223</cs:getctag>`. The URL is **not** actually meant to be an URL (it leads nowhere), but apparently getctag requires to be an URL and the developers just used one they knew would work. The ctag is just used as an identifier, so it doesn't matter what the URL is. I read about it [here](https://github.com/sabre-io/dav/issues/706#issuecomment-134245709)

## Long lines

Every entry in a caldav is basically in its own line. But what happens, if that line gets too long? Well, it simply makes a new line. However, this messes up any *easy* way to parse the information. You can read about it [here](https://tools.ietf.org/html/rfc5545#section-3.1). Basically you have to remove a certain set of characters before processing it line by line.

Luckily you can just remove any occurence of `"\n "`, because that combination is not saved when sent to the caldav server.
> Any sequence of CRLF followed immediately by a single linear white-space character is ignored (i.e., removed) when processing the content type.

This makes it very easy to unfold the lines