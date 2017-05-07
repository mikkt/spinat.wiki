Protseduurid  

insertIngredient protseduur toiduaine sisestamiseks andmebaasi  
`DELIMITER //  
CREATE PROCEDURE insertIngredient(ingredient_name VARCHAR(50), carbohydrates INT(11), protein INT(11), fat INT(11), ingredient_energy INT(11)) BEGIN INSERT INTO ingredient (ingredient_name, carbohydrates, protein, fat, ingredient_energy) VALUES (ingredient_name, carbohydrates, protein, fat, ingredient_energy);  
END//  
DELIMITER ;`

insertUser protseduur uue kasutaja sisestamiseks andmebaasi  
`DELIMITER //
CREATE PROCEDURE insertUser(i_username VARCHAR(30), i_password VARCHAR(150), i_email VARCHAR(50))
BEGIN
    INSERT INTO User (username, password, email) VALUES (i_username, i_password, i_email);
END//
DELIMITER ;`  

countIngredients protseduur toiduainete arvu saamiseks  
`DELIMITER //
CREATE PROCEDURE countIngredients()
BEGIN
	SELECT COUNT(*) AS ingredientCount FROM Ingredient;
END//
DELIMITER ;`  

createMeal protseduur uue söögikorra loomiseks  
`DELIMITER $$
CREATE PROCEDURE createMeal(user_id INT(20), meal_type INT(1), meal_date DATE)
BEGIN
	INSERT INTO Meal (user_id, meal_type, meal_date) VALUES (user_id, meal_type, meal_date);
END$$
DELIMITER ;`  

addIngredientToMeal protseduur toiduaine toidukorda lisamiseks  
`DELIMITER $$
CREATE PROCEDURE addIngredientToMeal (meal_id INT(20), ingredient_id INT(20), amount FLOAT)
BEGIN
	INSERT INTO Meal_ingredient (meal_id, ingredient_id, amount) VALUES (meal_id, ingredient_id, amount);
END$$
DELIMITER ;`  

countIngredients protseduur toiduainete arvu saamiseks  
`CREATE PROCEDURE countIngredients()
BEGIN
	SELECT COUNT(*) AS ingredientCount FROM Ingredient;
END`  

increaseAmount protseduur toiduaine koguse suurendamiseks  
`DELIMITER $$
CREATE PROCEDURE  increaseAmount (meal_id_in INT(20), ingredient_id_in INT(20), amount_in FLOAT)
BEGIN
	UPDATE meal_ingredient SET amount = amount + amount_in WHERE meal_id = meal_id_in AND ingredient_id = ingredient_id_in;
END$$
DELIMITER ;`  

removeIngredient protseduur toiduaine eemaldamiseks toidukorrast  
`DELIMITER $$
CREATE PROCEDURE removeIngredient (meal_id_in INT(20), ingredient_id_in INT(20))
BEGIN
	DELETE FROM meal_ingredient WHERE meal_id = meal_id_in AND ingredient_id = ingredient_id_in;
END$$
DELIMITER ;`  

changeEmail protseduur e-maili vahetamiseks  
`DELIMITER $$
CREATE PROCEDURE changeEmail(IN user_id_in VARCHAR(30), IN newEmail VARCHAR(50))
BEGIN 
	UPDATE user SET email = newEmail WHERE user_id = user_id_in;
END$$
DELIMITER ;`  

changePassword protseduur parooli vahetamiseks  
`DELIMITER $$
CREATE PROCEDURE changePassword (user_id_in INT(11), newPassword VARCHAR(150))
BEGIN
	UPDATE user SET User.password = newPassword WHERE user_id = user_id_in;
END$$
DELIMITER ;`  

changeAge protseduur vanuse vahetamiseks  
`DELIMITER $$
CREATE PROCEDURE changeAge (user_id_in INT(11), age_in INT(2))
BEGIN
	UPDATE user SET age = age_in WHERE user_id = user_id_in;
END$$
DELIMITER ;`  

changeHeight protseduur pikkuse vahetamiseks  
`DELIMITER $$
CREATE PROCEDURE changeHeight (user_id_in INT(11), height_in FLOAT)
BEGIN
	UPDATE user SET height = height_in WHERE user_id = user_id_in;
END$$
DELIMITER ;`  

changeWeight protseduur kaalu vahetamiseks  
`DELIMITER $$
CREATE PROCEDURE changeWeight (user_id_in INT(11), weight_in FLOAT)
BEGIN 
	UPDATE user SET weight = weight_in WHERE user_id = user_id_in;
END$$
DELIMITER ;`  

changeWeightGoal protseduur kaalueesmärgi muutmiseks  
`DELIMITER $$
CREATE PROCEDURE changeWeightGoal (user_id_in INT(11), new_goal FLOAT)
BEGIN
	UPDATE user SET weight_goal = new_goal WHERE user_id = user_id_in;
END$$
DELIMITER ;`  


Views

ingredients_view toiduainete tabeli view  
`CREATE VIEW ingredients_view AS SELECT ingredient_name, carbohydrates, protein, fat, ingredient_energy FROM Ingredient;`  

user_login_view kasutajate tabeli view  
`CREATE VIEW user_login_view AS SELECT user_id, username, password FROM user;`    

meal_ingredients_view toidukorda kuuluvate toiduainete view  
`CREATE VIEW meal_ingredients_view AS SELECT Meal_ingredient.meal_id, Meal_ingredient.amount, Ingredient.ingredient_name, Ingredient.carbohydrates, Ingredient.protein, Ingredient.fat, Ingredient.ingredient_energy
FROM Meal_ingredient
INNER JOIN Ingredient ON Meal_ingredient.ingredient_id=Ingredient.ingredient_id;`  

meal_view toidukordade tabeli view  
`CREATE VIEW meal_view AS SELECT user_id, meal_id, meal_type, meal_date FROM Meal;`  

email_view view kasutaja id ja emailiga emaili vahetamise protseduuri jaoks  
`CREATE VIEW email_view AS SELECT user_id, email FROM User;`  

user_data_view kasutaja vanuse, kaalu, pikkuse ja kaalueesmärgi jaoks  
`CREATE VIEW user_data_view AS SELECT user_id, age, height, weight, weight_goal FROM user;`  

meal_sum_view toidukorra kogu energia ja koguse kuvamiseks  
`CREATE VIEW meal_sum_view AS select meal_id, sum(meal_ingredients_view.amount) AS sum_amount,round(sum(meal_ingredients_view.ingredient_energy * meal_ingredients_view.amount / 100), 1) AS sum_ingredient_energy,round(sum(meal_ingredients_view.carbohydrates * meal_ingredients_view.amount / 100), 1) AS sum_carbohydrates, round(sum(meal_ingredients_view.protein * meal_ingredients_view.amount / 100), 1) AS sum_protein,round(sum(meal_ingredients_view.fat * meal_ingredients_view.amount / 100), 1) AS sum_fat from meal_ingredients_view group by meal_ingredients_view.meal_id;
`