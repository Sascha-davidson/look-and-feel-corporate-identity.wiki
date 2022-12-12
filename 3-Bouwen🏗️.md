Voor het maken van deze stijl heb ik een div met position absolute geplaatste met bottom 0px zodat het aan de onderkant van mijn hero plakt (mijn hero heeft positon reletive). Daarna heb ik 2 div's toegevoegd met voor blocken. Bij de eerste is een gradient toegevoegd die van 100% naar 0 gaat en bij de tweede div een gradiënt die van 1 kleur 100% naar een andere kleur verloopt van 100%. 

![image](https://user-images.githubusercontent.com/112861160/207015914-6ea83d0e-eafd-44b0-8f65-873a5f66e82e.png)

Bij het toevoegen van de image moeten er veel aanpassingen bij komen. Ik wilde de image ook aan de onderkant vast zetten maar, hij bewoog onder de onderkant door. Om dit probleem op te lossen heb ik gebruik gemaakt van calc om te berekenen hoeveel ruimte er verwijderd moet worden van de hoogte van de foto. Ik heb de folgende calc gebruikt   height: calc(100vh - 70px - 11rem);   de hoogte is de totale voormaat die er is - 70px nav bar en - 11 rem voor de onderkant van de box 8rem voor de grote en 3rem voor de kleine. Hierdoor zou mijn image niet achter de gradient van de kleine box moeten staan maar, ik heb boven 3 rem padding gegeven zodat het niet tegen de nav bar items staat hierdoor werd dit uitgebalanceerd.

![image](https://user-images.githubusercontent.com/112861160/207017219-a0c9db29-4b02-4ef9-815d-a19b9bf22df8.png)
