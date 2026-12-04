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

---

# Avdokat za Claude

Avdokat daje Claudeu propise Bosne i Hercegovine član po član, onakve kakvi su važili na određeni
dan: tekst na snazi na taj dan, službeno glasilo iz kojeg potiče, historiju izmjena svakog člana,
provjeru citata i obrasce. Napravljen je za advokate.

Ovaj plugin sadrži:

- Avdokat konektor (`.mcp.json`): `https://avdokat.com/mcp`, pet alata koji samo čitaju
  (`search_law`, `read_article`, `article_history`, `check_citations`, `find_template`);
- vještinu `pravna-pretraga-bih`: pretraga bosanskim pravnim izrazima, jasna nadležnost i datum,
  citiranje samo onoga što je alat vratio, provjera citata prije odgovora, pošteno „nema propisa“,
  nikad pravo BiH iz sjećanja, i na kraju „Ovo nije pravni savjet.“

Povezujete se svojim Avdokat računom: prijavite se i dozvolite pristup („Dozvolite“).

- Kako se povezati, šta čuvamo, kako prekinuti vezu: https://avdokat.com/ai
- Privatnost: https://avdokat.com/privatnost
- Uslovi korištenja: https://avdokat.com/uslovi
- Podrška: info@avdokat.com

Izdavač: Qafana d.o.o. Ovo nije pravni savjet.
