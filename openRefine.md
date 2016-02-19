#### Script 
* https://github.com/OpenRefine/OpenRefine/wiki/StrippingHTML
* forEach(value.parseHtml().select("table"), n, n.htmlText("table")).join("|")
* value.parseHtml().select("tr")[0].select("td")[0].select("strong")[0].htmlText()
* forEach(value.parseHtml().select("td[class~=code-nbr]"), n, n.htmlText()).join("|")
* forEach(value.parseHtml().select("td[class~=code-desc]"), n, n.htmlText()).join("|")
* forEach(value.parseHtml().select("div[class~=content chap10-para]"), n, n.htmlText()).join("|")
* forEach(value.parseHtml().select("tr")[2].select("td"), n, n.htmlText()).join("|")