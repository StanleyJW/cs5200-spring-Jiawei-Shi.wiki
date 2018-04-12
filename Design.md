# Class Diagram
![](http://wx3.sinaimg.cn/mw690/e84d81d2gy1fosgcispd5j20xn0xgwfx.jpg)
 
If the class diagram doesn't show up, please enter the URL to check. https://www.processon.com/view/link/5a917ea9e4b0874437cf00ee
## Description
### User Goals
As a chef, he can sign in as a chef account. He can view the order that customers confirmed and decide whether accept that order or not. Most importantly, he can update the recipe and ingredient in that recipe to follow the need of customers. As a customer, he can view the recipe and make decision whether ordering. He can make payment after he has ordered. He can vote for the specific recipe. And also, he can choose the cuisine style as his favorite. As a admin, he can update/delete/insert/view the customers and chef's account and do the same thing to every tables and relations.
### User to user
chef can send messages to customers and he can decide whether to accept the specific order that customer made. customer can send message to chef and vote for the chef.
### User to domain object
chef add ingredient. Chef add recipes. Customer make payment, view the recipes and make order and select specific cuisine style as his favorite.

### Domain object to domain object
Recipe includes ingredient. Recipe is a kind of cuisine style. Ingredient is a kind of recipe and is in cuisine style. Cuisine style includes kinds of recipes and lots of ingredient.