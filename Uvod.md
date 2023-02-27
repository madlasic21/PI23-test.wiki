# Naslov najviše razine
Opis cjeline što se radi
## Naslov druge razine
Opis druge cjeline
### Naslov treće razine
Opis treće cjeline
#### Naslov četvrte razine
OPIS:)
##### Naslov pete razine
Ovo je čak zanimljivo haha
###### Naslov najniže razine
Ne možeš manje od tog(:

## Isprobavanje opcija:
* Prva opcija
* Druga opcija
* Treća opcija

## Isprobavanje prebrojavanja: 
1. Analizirati zahtjeve korisnika
2. Dizajnirai programsko rješenje
3. Implementirati programsko rješenje
    - Slijedi testiranje...


## Uređivanje teksta
Ovo je **podebljani** tekst, ovo je _ukoseni_ tekst, a ovo je `programski kod`

Ovo je moj programski kod iz seminarskog rada za kolegij SPA
```
#include <iostream>
#include <cstring>
#include <algorithm>

using namespace std;

const int MAXN = 100;
int zlato[MAXN][MAXN], dinamicko_programiranje[MAXN][MAXN];
int n, m, desno, desno_gore, desno_dole, gore, dole;

int Pronadi() {
 for (int i = n-1; i >= 0; i--) {
   for (int j = m-1; j >= 0; j--) {
     if (j == m-1) {
         desno = 0;
     } else {
       desno = dinamicko_programiranje[i][j+1];
     }
     if(j == m-1 || i == 0){
       desno_gore = 0;
     } else{
       desno_gore = dinamicko_programiranje[i+1][j-1];
     }
     if(j == m-1 || i == n-1){
     desno_dole = 0;
     } else {
       desno_dole = dinamicko_programiranje[i-1][j-1];
     }
     if(i == 0){
        gore = 0;
     } else{
        gore = dinamicko_programiranje[i+1][j];
     }
     if(i == n-1){
        dole = 0;
     } else {
        dole = dinamicko_programiranje[i-1][j];
     }
     dinamicko_programiranje[i][j] = zlato[i][j] + max(desno, max(desno_gore, max(desno_dole,max(gore, dole))));
    }
 }

 int broj = 0;

 for (int i = 0; i < n; i++){
      broj = max(broj, dinamicko_programiranje[i][0]);
      return broj;
 }


int main() {
 cout << "Upisite broj za red i za stupac matrice: " << endl;
 cin >> n >> m;
 cout << "Popunite matricu: " << endl;
 for (int i = 0; i < n; i++){
     for (int j = 0; j < m; j++){
          cin >> zlato[i][j];
          memset(dinamicko_programiranje, 0, sizeof(dinamicko_programiranje));
 }}
 cout << "Najveća vrijednost zlata: " << Pronadi() << endl;
 return 0;
}
```

## Izrada tablica
Ime i prezime | Kolegij | Fakultet
-| -| -
Matea Adlašić| Programsko inženjerstvo | FOI
Ivo Ivić | Hidrogradnja | Sveučilište sjever

## Dodavanje slike
![image](https://user-images.githubusercontent.com/126493304/221702306-13ad08fe-2c57-4cab-a81e-c7b8e32c3abe.png)
