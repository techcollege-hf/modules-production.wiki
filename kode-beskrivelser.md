## showAllUsers(userData,displayElement,buttonIf)
    userData: en array med data objekter.
    displayElement: string med ID
    buttonIf: boolean true or false.
    buttonText: string til button .

error checking på datatyper.
loope gennem userdata, og vis fornavn og efternavn i dom element med ID displayElement, check om der er buttonIf, hvis true lave en knap for bruger. der returnerer bruger id.

## showUser(myUser,displayElement,returnButton)
    myUser: dataobject med user data
    displayElement: string med ID
    returnButton:boolean true eller false

loop der kan finde alle keys i vores data object.
key og value lægges i HTML

byg return button hvis returnButton er true callback til en funktion der marker færdig

 vis alle key-value pairs i displayElement
