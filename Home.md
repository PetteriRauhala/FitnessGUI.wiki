# Alkutoimet
Sovelluksen käyttöliittymä tehdään Qt6-työkaluilla. Niiden asennusta varten tehdään Python-virtuaaliympäristö.
Sen pitää käyttää Python versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjastoa käytettäessä.

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käytettäessä.
Ne annetaan Powershell-ikkunassa, joka on avattava järjestelmänvalvojana. 

Oikeudet annetaan seuraavasti 
``Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`` (komennon tarvitsee antaa vain kerran.)

Virtuaaliympäristö luodaan VSCoden Powershell Terminaali-ikkunassa komennolla:

`python -m venv venv` joka luo projektin hakemistoon alihakemiston `venv`, jonne tarvittavat ulkoiset kirjastot ladataan.

Virtuaaliympäristö aktivoidaan luonnin jälkeen `venv\Scripts`-hakemistotsta löytyvän `Activate.ps1`-skriptin avulla.
Terminaalissa voi antaa Skipts-kansiossa komennon `.\Activate`, jolloin virtuaaliympäristö on aktiivinen. Tämän lisäksi kannattaa tarkistaa, mitä Python-tulkkia VS Code käyttää.

![image](https://user-images.githubusercontent.com/122267930/227456823-67059276-9182-448a-97da-050242890ff6.png)

## PyQt6- kirjastojen asennus

PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyodyntää Qt Designer -ohjelmalla piirrettyjä käyttöliittymiä.

Varsinainen kirjasto asennetaan komennolla `pip install PyQt6` ja työkalut `pip install pyqt6-tools`

** Qt Designer ** -ohjelma, jolla käyttöliittymät luodaan löytyy virtuaaliympäristön hakemistosta `\venv\Lib\site-packages\qt6_applications\Qt\bin`