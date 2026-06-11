# CSS POSITION
Position property:
1. postion:static; It is the default position
2. position:fixed; It keeps the position fixed of a container.
3. position:absolute;  In this elements are placed on the page unlike the first two in which elements are placed on the browser window. 
# basically elements in the position:absolute will move when we scroll , also they'll appear on the position:fixed elements and elements in the position:fixed will not move as we scroll.
Most imp feature is it helps in putting elements in corner of the container.
4. position:relative is used outside position:absolute element so it places the element relative to the container not to the page.



# Position has 4 special properties:
1. top:0px;  It specifies how far is our element from the top of our browser.
2. left:0px;
3. right:0px;
4. bottom:0px;

NOTE: The special thing about it is , if set properties of opposite direction it , the container will stretch.
for eg. left:0px;right:30px;
 the container will stretch to have 0px distance from left and strect , so that it will have a 30px distance from right.


 # NEW CSS PROPERTY:
 1. z-index :0; the element with higher z-index value will appear above .