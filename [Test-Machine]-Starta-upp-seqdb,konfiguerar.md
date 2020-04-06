# version 3.37 Snapshot (docker Image = Version 3.37-SNAPSHOT)

# Skapa

## Användare (Administration -> People && Account)

1. skapa ny admin användare.
2. skapa 'user', skapa 'Account' (länka till 'user')
3. ta bort/disable 'admin'-användaren

## Group (Account -> 'View Groups')

1. Create Group : 'NRM-CGI'
2. read, write, delete, create

## Specimen Collection
1.  Choose : 'Group Option' = 'NRM-CGI'
2.  Create : 'Collection Code' = 'NRM-CGI'

## Storage

### Container , 'Storage Container Types'
1. Group Name = 'NRM-CGI'
2. Container Type Name = 'Micronic96-CGI'
3. Container Type ='Micronic-plate-CGI'
4. Number of Columns = '12'
5. Number of Rows = '8'
6. is : '96' Total Number of wells

### Storage Container.
1. Add New Container
2. [test file](https://github.com/CGI-NRM/SeqDB-documentation/blob/master/sample-files/cgi/nrm-importer-example.xlsx)
3. Group Options = 'NRM-CGI'
4. with container name = '3000142742' ( the file has date ='2015-09-23')
5. Select a Storage Type -> 'Micronic96-CGI'

```
Position	Tube	Container Name	NRMID	IndividID	Species	Sex	date	Latitude (WGS84)	Longitude (WGS84)	Municipal	County	MU09 - 1	MU09 - 2	MU10 - 1	MU10 - 2	MU05 - 1	MU05 - 2	MU23 - 1	MU23 - 2	MU51 - 1	MU51 - 2	MU59 - 1	MU59 - 2	G10L - 1	G10L- 2	MU50 - 1	MU50 - 2
A01	4025809934	3000142742	NRM-CGI-002610	BI000030	Ursus arctos	Hona	2015-09-23	7144350	473722	Strömsund (S)	Jämtlands län (S)	104	116	151	151	127	127	173	176	142	150	246	248	172	182	130	136

```

## Import file

1. Importer: 'NRM Genotype'
2. Group: 'NRM-CGI'
