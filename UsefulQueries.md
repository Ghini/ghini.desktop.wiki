# this is a list of possibly useful queries

please contribute following the same structure as the first few examples provided.

some of them, you will definitely want to put in your stored queries.

### list all species in families starting with an A

`species where genus.family.family like 'A%'`

### list all families
`fam like %`

this might take some time

### list species in unidentified genera

`species where genus.genus like 'Zzz%'`

a listing of species unidentified genus but to get all you have to add something with sp too...