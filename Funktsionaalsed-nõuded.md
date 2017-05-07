Rakendusel peab olema kasutaja loomise, sisselogimise ja väljalogimise funktsionaalsus.  
Kasutajal peab olema võimalik muuta oma e-maili, parooli jms. seadeid.

Kasutajal peab olema võimalik lisada ja muuta oma kaalu, pikkust, vanust.  
Kasutajal peab olema võimalik näha oma päevast kaloraaži, mis arvutatakse välja kaalu, pikkuse ja vanuse järgi.  
Kasutajal peab olema võimalik lisada ja muuta oma soovitud kaalueesmärki.

Kasutajal peab olema võimalik näha/otsida ja lisada toiduaineid.  
Kasutajal peab olema võimalik koostada toiduainetest retsepte.

Toitumispäevikus peab olema võimalik igale päevale lisada hommiku-, lõuna- ja õhtusöögi retsepte ning neid hiljem vaadata/muuta.  
Toitumispäevikusse lisatud retseptid/toiduained peavad arvestama kasutaja päevast kaloraaži.

andmemudel:

user (user_id, ..)  

meal (user_id, recipe_id, meal_type, meal_date) /* meal type [1 - breakfast, 2 - lunch, 3 - dinner] */  

recipe (recipe_id, recipe_name, instructions, ...)  

ingredient (ingredient_id, ingredient_name, carbohydrates, protein, ...)  

recipe_ingredient (recipe_id, ingredient_id, energy)
  


## Minimaalsed funktsionaalsed nõuded testimisel kasutamiseks:  

Rakendusel peab olema kasutaja loomise, sisselogimise ja väljalogimise funktsionaalsus.  
Kasutajal peab olema võimalik muuta oma e-maili, parooli jms. seadeid.  

Kasutajal peab olema võimalik lisada ja muuta oma kaalu, pikkust, vanust.  
Kasutajal peab olema võimalik näha oma päevast kaloraaži, mis arvutatakse välja kaalu, pikkuse ja vanuse järgi.  
Kasutajal peab olema võimalik lisada ja muuta oma soovitud kaalueesmärki.  

Kasutajal peab olema võimalik näha/otsida ja lisada toiduaineid.  

Toitumispäevikus peab olema võimalik igale päevale lisada toiduaineid ning neid hiljem vaadata/muuta.  
//Toitumispäevikusse lisatud toiduained peavad arvestama kasutaja päevast kaloraaži.