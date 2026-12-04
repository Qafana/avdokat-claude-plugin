# Avdokat for Claude

Avdokat gives Claude the law of Bosnia and Herzegovina as it stood on a given date, article by
article: the text in force on the date, the official gazette it comes from, each article's version
history, a citation check and the document templates. It is made for licensed lawyers (advokati).

This plugin bundles:

- the Avdokat connector (`.mcp.json`): `https://avdokat.com/mcp`, five read-only tools
  (`search_law`, `read_article`, `article_history`, `check_citations`, `find_template`);
- the skill `pravna-pretraga-bih`: search in Bosnian legal words, fix the jurisdiction and the date,
  cite only what a tool returned, check the citations before answering, say „nema propisa“ honestly,
  never state BiH law from memory, end with „Ovo nije pravni savjet.“

You connect with your Avdokat account: sign in and allow access („Dozvolite“).

- How to connect, what we keep, how to disconnect: https://avdokat.com/ai
- Privacy: https://avdokat.com/privatnost
- Terms: https://avdokat.com/uslovi
- Support: info@avdokat.com

Publisher: Qafana d.o.o. Ovo nije pravni savjet: this is not legal advice.
