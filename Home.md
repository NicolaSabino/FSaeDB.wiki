## 1 Download
1. Scarica dal web mariaDB ed installalo https://mariadb.org/
2. Scarica il lo zip file di questo progetto https://github.com/NicolaSabino/FSaeDB

## 2 Start
1. Avvia mariaDB e carica il file polimarchert3.0.sql

es. source /home/Nicola/Scrivania/polimarchert3.0.sql [Linux-MacOSX]
    source C:\Users\Nicols\Desktop\polimarchert3.0    [Microsoft Windows]

## 3 Enjoy

Usa come preferisci il programma !

ti forniamo lo schema logico per aiutarti ad orientare all'interno del DB
![Schema Logico](https://raw.githubusercontent.com/NicolaSabino/FSaeDB/polimarchert3.0/SchemaLogico_polimarchert3.0.jpg)

##Lista delle operazioni
qui sotto riportiamo le query per eseguire le operazioni principali

**INSERIMENTO NUOVO UTENTE** 
```sql
insert into datianagrafici (matricola, nome, cognome, telefono, mail) values ();
```

dopo la creazione della controparte dell’utente in dati lavorativi si può settare il ruolo e la password

```sql
update datilavorativi set ruolo=’RUOLO’,pwd=’NUOVAPASSWORD’ 
    where matricola=’MATRICOLA’;
```

**INSERIMENTO DI UN PROGETTO**
```sql
insert into progetto (nome, deadline) values ();
```

**INSERIMENTO DI UNA SEQUENZA**
```sql
insert into sequenza (nome,fine, percentuale, nomeprogetto)
values ();
```

**INSERIMENTO DI UNA ATTIVITA’**
```sql
insert into attività(Id,nomesequenza,precedenza,descrizione,
datainizio,datafineprevista,datafine,costo)
values ();
```

**INSERIMENTO INCONTRO**
```sql
insert into incontro (tipo, data, luogo, verbale) values ();
```

**MODIFICA DI UN PROGETTO**
```sql
update progetto
    set nome= (), deadline=()
    where nome=’NOME PROGETTO’ ;
```


**MODIFICA DI UNA SEQUENZA**
```sql
update sequenza
    set nome=(), fine=(), percentuale=()
    where nome=’NOME SEQUENZA’;
```

**MODIFICA DELLA DATA FINE DI UN'ATTIVITA’**
```sql
update attività
    set datafine=( )
    where id=’ID’;
```


**MODIFICA DATAFINEPREVISTA DI UN ATTIVITA’**
```sql
update attività
    set datafineprevista=( )
    where id=’ID’;
```


**MODIFICA DATAINIZIO DI UN ATTIVITA’**
```sql
update attività
    set datainizio=( )
    where id=’ID’;
```

**MODIFICA COSTO DI UN ATTIVITA’**
```sql
update attivita
	set costo=( )
	where id=’ID’;
```

**MODIFICA DELLA PRECEDENZA DI UN ATTIVITA’**
```sql
update attività 
	set precedenza=( )
	where id=’ID’;
```


**MODIFICA INCONTRO **
```sql
update incontro 
	set tipo=( ), data=( ), luogo=( )
	where tipo=’TIPO’ and data=’DATA’;
```

**MODIFICA UTENTE**
```sql
update datilavorativi
	set matricola=( ), ruolo=( ), pwd=( )
	where matricola=’MATRICOLA’;
```

**VISUALIZZARE TUTTE LE ATTIVITÀ COLLEGATE AD UNA SEQUENZA**
```sql
select * from attività where nomesequenza=’SEQUENZA’;
```

**VISUALIZZARE TUTTE LE SEQUENZE COLLEGATE AD UN PROGETTO**
```sql
select * from sequenza where nomeprogetto=’PROGETTO’;
```

**VISUALIZZARE TUTTE LE ATTIVITà COLLEGATE AD UN PROGETTO**
```sql
select attività.id,attività.descrizione,sequenza.nome,sequenza.nomeprogetto 
    from attività join sequenza join progetto 
    on attività.nomesequenza=sequenza.nome and sequenza.nomeprogetto=progetto.nome 
    where nomeprogetto='P2';
```
**VISUALIZZARE TUTTI GLI UTENTI COLLEGATI AD UNA SEQUENZA CON I RELATIVI RUOLI **

```sql
select a.matricola,a.nome,l.ruolo,i.id 
    from datilavorativi l join datianagrafici a join incarichi i 
    on l.matricola=a.matricola and l.matricola=i.matricola;
```

**VISUALIZZARE TUTTI GLI UTENTI COLLEGATI AD UN ATTIVITA’ CON I RELATIVI RUOLI**
```sql
select a.matricola,a.nome,l.ruolo,i.id,b.descrizione,b.datainizio as inizio,b.datafineprevista as fine_prevista 
    from datilavorativi l join datianagrafici a join incarichi i join attività b 
    on b.id=i.id and l.matricola=a.matricola and l.matricola=i.matricola;
```

**VISUALIZZARE TUTTI GLI UTENTI NON COLLEGATI AD UN ATTIVITÀ**
```sql
select a.matricola,a.nome 
    from datianagrafici a left join incarichi i 
    on a.matricola=i.matricola 
    where i.id is NULL;
```


**VISUALIZZARE TUTTE LE ATTIVITÀ COMPLETATE**
```sql
select * from attività where datafine= is NOT NULL;
```

**VISUALIZZARE IL COSTO ATTUALE DI UNA ATTIVITÀ**
```sql
select costo from attività where id=( );
```

**VISUALIZZARE IL COSTO ATTUALE  DI UNA DETERMINATA SEQUENZA**
```sql
select costo from sequenza where nome=();
```


**VISUALIZZARE IL COSTO ATTUALE DEL PROGETTO**
```sql
select sum (costo) from sequenza where nomeprogetto=();
 ```
**VISUALIZZARE LA PERCENTUALE DI COMPLETAMENTO DEL PROGETTO**
```sql
select percentuale_Progetto( ‘NOME PROGETTO’ );
```
**VISUALIZZARE LA PERCENTUALE DI COMPLETAMENTO DI UNA SEQUENZA**
```sql
select percentuale_Sequenza( ‘NOME SEQUENZA’);
```


