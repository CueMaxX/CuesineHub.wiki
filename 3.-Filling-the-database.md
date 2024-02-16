## Data formatting

|              | Data format                      | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|--------------|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id           | INT(100) NOT NULL AUTO_INCREMENT | Will be autofilled by database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| title        | VARCHAR(100) NOT NULL            | Up to 100 characters (limit check required)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| steps        | TEXT NOT NULL                    | Should be formatted in html and later embedded into website as raw html code. We should provide an html WYSIWYG editor for this field on the "add.php" and "edit.php" site.                                                                                                                                                                                                                                                                                                                                                                                                    |
| ingredients  | VARCHAR(2048) NOT NULL           | Amount is always separated from the rest of the string (unit + description) via tabstop ('\t') and ingredients are seperated from each other with a newline-character \n to divide it from each other with something like string.split(). Afterwards, the amount can be cast to int and divided by the portions to recalculate other serving sizes. When adding or editing a recipe, there should be some kind of list/table which will provide the user with one input field for the amount, one input selector for unit and one input field for ingredient name/description. |
| difficulty   | Int(1) NOT NULL                  | Ranges from 1 to 3 and would be represented with e.g. switch "easy, medium, hard"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| picture      | VARCHAR(100)                     | Now upload function is provided so far and probably won't be. User shall insert valid link to an external resource.                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| notes        | TEXT                             | Can be anything and would be displayed at the top or bottom of detail page.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| time_minutes | Int(2) NOT NULL                  | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| portions     | Int(2) NOT NULL                  | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| tags         | VARCHAR(1024)                    | Tags are separated from each other with newline-character ('\n')                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

## Examples for manual entry
Make sure to go into the MariaDB CLI by executing:<br>
`sudo mariadb`<br>
Also, make sure to not mix up the apostrophes:<br>
* (ASCII 96): \` would be used for strings describing in which column name of the table you want to insert data
* (ASCII 39): \' would be used for strings that are meant to actually go into a cell of a table <br>

On e.g. German keyboards, both of those characters are typed in with the same keystroke and most text editors just decide based on the context which one they place. Some even change the character later when you place other characters near them. Also make sure every "opening" apostrophe has a closing equivalent.

**MariaDB is _very_ picky about those apostrophes and you cannot mix them up.**
### General format
INSERT INTO recipe.all (\`title\`,\`steps\`,\`ingredients\`,\`difficulty\`,\`picture\`,\`notes\`,\`time_minutes\`,\`portions\`,\`tags\`) VALUES (
\'{title}\', 
\'{step1}\n{step2}\', 
\'{amount}\t{unit}{ingredient}\n{amount}\t{unit}{ingredient}', 
{difficulty}, 
\'{picture}', 
\'{notes}', 
{time_minutes}, 
{portions}, 
\'{tag1}\n{tag2}\');
### Ice Cream
INSERT INTO recipe.all (\`title\`,\`steps\`,\`ingredients\`,\`difficulty\`,\`picture\`,\`notes\`,\`time_minutes\`,\`portions\`,\`tags\`) VALUES (\'New York Ice Cream\', \'Pour 1 cup of the cream into a saucepan and add the sugar + salt. Scrape the seeds of the vanilla bean into the pot and then add the vanilla pod to the pot. Warm the mixture over medium heat just until the sugar dissolves. Remove from the heat and add the remaining cream + milk and vanilla extract (if using extract). Stir to combine and chill in the refrigerator.\nWhen ready to churn remove the vanilla pod, whisk mixture again and pour into ice cream maker. Churn according to the manufacturers instructions. Transfer the finished ice cream to an airtight container and place in the freezer until ready to serve. Enjoy!\', \'1.75\tcups heavy cream\n1.25\tcup whole milk\n0.75\tcup sugar\n0.125\tteaspoon fine sea salt\n1\ttablespoon vanilla extract\n2\tcups of add-ins – soft brownies or cookies and blondies work great (Optional)\', 1, \'https://barefeetinthekitchen.com/wp-content/uploads/2018/05/Easiest-Ice-Cream-1-1-of-1-346x346.jpg\', \'Rich and creamy homemade vanilla ice cream recipe that only requires five ingredients! From https://barefeetinthekitchen.com/homemade-ice-cream-recipe/\', 10, 6, \'vegetarian\nice\nnew york\nsummer\ndessert\');
### Ranch Dressing
INSERT INTO recipe.all (\`title\`,\`steps\`,\`ingredients\`,\`difficulty\`,\`picture\`,\`notes\`,\`time_minutes\`,\`portions\`,\`tags\`) VALUES (
\'Ranch salad dressing\', 
\'In a small bowl or jar, whisk together mayonnaise, sour cream and milk until smooth.\nAdd the dill, parsley, chives, onion powder, garlic powder, salt, and pepper. Whisk to combine.\n Add the lemon and whisk again. Pour into a jar and chill in the refrigerator until ready to serve.\', 
\'0.5\tcup mayonnaise\n0.5\tcup sour cream\n0.5\tcup buttermilk or regular milk\n1\tteaspoon dried dill weed\n0.5\tteaspoon dried parsley\n0.5\tteaspoon dried chives\n0.25\tteaspoon onion powder\n0.5\tteaspoon garlic powder\n0.25\tteaspoon fine sea salt\n0.125\tteaspoon finely cracked pepper\n2\tfreshly squeezed lemon juice\', 
1, 
\'https://barefeetinthekitchen.com/wp-content/uploads/2016/05/ranchsaladdressing-346x346.jpg\', 
\'The Best Homemade Ranch Salad Dressing tastes better than anything store-bought and only takes a few minutes to make. Ranch dressing is delicious on salads and as a dip for fresh vegetables. From https://barefeetinthekitchen.com/homemade-ranch-salad-dressing/\', 
10, 
10, 
\'ranch\ndressing\nsalad\ncondiments\');
### Pina Colada Smoothie
INSERT INTO recipe.all (\`title\`,\`steps\`,\`ingredients\`,\`difficulty\`,\`picture\`,\`notes\`,\`time_minutes\`,\`portions\`,\`tags\`) VALUES (
\'Pina Colada Smoothie\', 
\'Place all ingredients in the blender and puree until smooth and creamy. If making smoothies, pour into glasses and serve immediately.\nTo make ice cream, pour the contents of the blender into an ice cream machine and process according to the manufacturer’s directions. Scoop into bowls and serve immediately after freezing.\', 
\'13.5\tounce of Thai coconut milk\n1.5\tcup pineapple chunks frozen\n1\tmedium banana broken into chunks and frozen\n2\ttablespoon honey\n2\tteaspoon fresh lime juice\n0.125\tteaspoon fine sea salt\', 
1, 
\'https://shorturl.at/bdmZ0\', 
\'Bursting with the sweet, juicy flavors of pineapple and coconut, this Pina Colada Smoothie brings a bit of sunshine, no matter the weather outside. From https://barefeetinthekitchen.com/pina-colada-smoothie-soft-serve-ice-cream-recipe/\', 
4, 
3, 
\'smoothie\nsummer\npina colada\ndrinks\');
### Steakhouse Burger
INSERT INTO recipe.all (\`title\`,\`steps\`,\`ingredients\`,\`difficulty\`,\`picture\`,\`notes\`,\`time_minutes\`,\`portions\`,\`tags\`) VALUES (
\'Steakhouse Burger\', 
\'Preheat the grill to high heat.\nIn a large bowl, mash the bread and milk together with a fork until it forms a chunky paste. Add the salt, pepper, garlic, Worcestershire sauce and ketchup and mix well.\nAdd the ground beef and scallions and break the meat up with your hands. Mix everything together until evenly combined. Divide the mixture into 8 equal portions and form compact balls. Flatten the balls into ¾-inch patties about 4½ inches across. Form a slight depression in the center of each patty to prevent the burgers from puffing up on the grill.\nOil the grilling grates. Grill the burgers, covered, until nicely browned on the first side, 2 to 4 minutes. Flip burgers and continue cooking for a few minutes more until desired doneness is reached. Before serving, toast the buns on the cooler side of the grill if desired.\nThe uncooked burgers can be frozen for up to three months. (Freeze the burgers on a baking sheet or plate so their shape sets, then transfer them to a sealable plastic bag for easy storage.) Defrost the burgers overnight in the refrigerator prior to serving and then cook as directed.\', 
‘2\tpiece white sandwich bread, crusts removed and cut into ¼-inch pieces\n0.33\tcup milk\n2.5\tteaspoon salt\n1\tteaspoon freshly ground black pepper\n3\tgarlic cloves, minced\n1.5\ttablespoon Worcestershire sauce\n2\ttablespoons ketchup\n3\tpound 80 to 85% lean ground beef\n3\tscallions, white and green parts, very finely sliced (optional)\n8\thamburger buns\', 
2, 
\'https://www.onceuponachef.com/images/2010/08/hamburgers-575x754.jpg\', 
\'Replicate your favorite steakhouse burgers at home — these are packed with flavor and reliably juicy, even when cooked to well-done. From https://www.onceuponachef.com/recipes/steakhouse-burgers.html\', 
25, 
8, 
\'burger\nsteakhouse\nhearty\nmain dish\');
### Easy Pound Cake
INSERT INTO recipe.all (\`title\`,\`steps\`,\`ingredients\`,\`difficulty\`,\`picture\`,\`notes\`,\`time_minutes\`,\`portions\`,\`tags\`) VALUES (
\'Easy Pound Cake\', 
\'Pre-heat oven to 180C/160C fan/gas 4 and line a 900g loaf tin with parchment paper (mine was 19cm x 9cm x 6cm). Put all of the ingredients except those for the icing into a large bowl and beat together, either using an electric hand whisk or a wooden spoon until smooth and combined. Pour the mix into the loaf tin and spread evenly with the back of spoon. Bake for 40 – 45 mins.\nOnce out of the oven, leave to cool and make the icing. Combine the icing sugar and vanilla paste with three tbsp of water – you may need more but add it gradually to get a thick icing. Spread it over the top of the cake; it’s fine if it drips down the edges. Allow to set and then slice.\', 
\'200\tg unsalted butter, softened\n200\tg caster sugar\n3\teggs, beaten\n200\tg self-raising flour\n1\ttsp baking powder\n3\ttbsp whole milk\n1\ttbsp vanilla paste\n125\tg icing sugar\n1\ttbsp vanilla paste\', 
2, 
\'https://shorturl.at/nGQUV\', 
\'Bring a smile to your friends and family with a slice of our vanilla pound cake. It’s the perfect partner to a cuppa for elevenses or afternoon tea. https://www.bbcgoodfood.com/recipes/easy-vanilla-pound-cake\', 
55, 
8, 
\'cake\npound\ndessert\nsweet\');