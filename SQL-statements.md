insertIngredient protseduur toiduaine sisestamiseks andmebaasi  
`DELMITER$$  
CREATE PROCEDURE insertIngredient(ingredient_name VARCHAR(50), carbohydrates INT(11), protein INT(11), fat INT(11), ingredient_energy INT(11)) BEGIN INSERT INTO ingredient (ingredient_name, carbohydrates, protein, fat, ingredient_energy) VALUES (ingredient_name, carbohydrates, protein, fat, ingredient_energy);  
END$$  
DELIMITER ;`