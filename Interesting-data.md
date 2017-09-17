The Man Sing Times
```sparql
SELECT ?subject ?title ?sourceUrl
WHERE {
  	?subject <tag:oceania.digital,2017:digitalnz#creator> "裁\u200B縫\u200B告\u200B白\u200B".
	?subject <tag:oceania.digital,2017:digitalnz#title> ?title.
  	?subject <tag:oceania.digital,2017:digitalnz#source-url> ?sourceUrl
}
LIMIT 5000
```