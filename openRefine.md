
== Script ==
* forEach(value.parseHtml().select("table"), n, n.htmlText("table")).join("|")
* value.parseHtml().select("tr")[0].select("td")[0].select("strong")[0].htmlText()